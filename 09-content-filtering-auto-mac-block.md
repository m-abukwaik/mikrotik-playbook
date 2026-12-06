# 09 · Content Filtering with Automatic MAC Block on MikroTik

Block adult websites, games and VPN apps. Devices that keep trying to bypass the rules are blocked by MAC address automatically.

## How it works
| Part | Method |
|---|---|
| Adult websites | All DNS forced through a family-safe DNS service |
| DNS bypass | Outside DNS and DNS-over-HTTPS blocked |
| Games | Game domains blocked by address list |
| VPN apps | Common VPN ports and protocols blocked |
| Repeat offenders | 3 strikes → device MAC blocked for 24 hours |

Devices in `FILTER-EXEMPT` (managers, work VPN, servers) are never filtered.

## Example used in this guide
| Item | Value |
|---|---|
| LAN interfaces | interface list `LAN` |
| WAN interfaces | interface list `WAN` |
| Family DNS | Cloudflare for Families: `1.1.1.3`, `1.0.0.3` |

Tested on: RouterOS v7 (CCR series).

---

## ⚠️ Before you start
- Take a backup first (see [01 · Backup and Restore](01-backup-and-restore.md)).
- Make sure the `LAN` and `WAN` interface lists exist:
```
/interface list print
```
- Some phones use a **random MAC** per Wi-Fi network. MAC blocking works per network, so a user could still reconnect with a new random MAC.
- Commands are **case sensitive**, so use lowercase.

---

## Part 1: Exempt list
```
/ip firewall address-list add list=FILTER-EXEMPT address=10.10.50.20 comment="Manager PC"
```

---

## Part 2: Block adult websites (DNS filtering)

### 2.1 Use family-safe DNS on the router
```
/ip dns set servers=1.1.1.3,1.0.0.3 allow-remote-requests=yes
/ip dns cache flush
```

### 2.2 Force every device to use the router's DNS
```
/ip firewall nat add chain=dstnat in-interface-list=LAN src-address-list=!FILTER-EXEMPT protocol=udp dst-port=53 action=redirect to-ports=53 comment="Force DNS (udp)"
/ip firewall nat add chain=dstnat in-interface-list=LAN src-address-list=!FILTER-EXEMPT protocol=tcp dst-port=53 action=redirect to-ports=53 comment="Force DNS (tcp)"
```

### 2.3 Protect the router's DNS from the internet
```
/ip firewall filter add chain=input in-interface-list=WAN protocol=udp dst-port=53 action=drop comment="Block DNS from WAN (udp)"
/ip firewall filter add chain=input in-interface-list=WAN protocol=tcp dst-port=53 action=drop comment="Block DNS from WAN (tcp)"
```

### 2.4 Block DNS-over-HTTPS bypass
```
/ip firewall address-list add list=DOH-SERVERS address=dns.google
/ip firewall address-list add list=DOH-SERVERS address=cloudflare-dns.com
/ip firewall address-list add list=DOH-SERVERS address=8.8.8.8
/ip firewall address-list add list=DOH-SERVERS address=8.8.4.4
/ip firewall address-list add list=DOH-SERVERS address=1.1.1.1
/ip firewall address-list add list=DOH-SERVERS address=1.0.0.1
/ip firewall filter add chain=forward in-interface-list=LAN src-address-list=!FILTER-EXEMPT dst-address-list=DOH-SERVERS protocol=tcp dst-port=443 action=drop comment="Block DNS-over-HTTPS"
```

---

## Part 3: Block games
RouterOS v7 resolves domain names in address lists automatically. Add one line per game service:
```
/ip firewall address-list add list=BLOCK-GAMES address=steampowered.com
/ip firewall address-list add list=BLOCK-GAMES address=epicgames.com
/ip firewall address-list add list=BLOCK-GAMES address=ea.com
/ip firewall address-list add list=BLOCK-GAMES address=pubgmobile.com
/ip firewall filter add chain=forward in-interface-list=LAN src-address-list=!FILTER-EXEMPT dst-address-list=BLOCK-GAMES action=drop comment="Block games"
```
> Games use many servers. Watch your traffic and add more domains when needed.

---

## Part 4: Block VPN apps (and record attempts)
Each blocked VPN attempt adds the device to `VPN-ATTEMPT`, then gets dropped.
```
/ip firewall filter
add chain=forward in-interface-list=LAN src-address-list=!FILTER-EXEMPT protocol=udp dst-port=1194,51820,500,4500 action=add-src-to-address-list address-list=VPN-ATTEMPT address-list-timeout=10m comment="VPN attempt: record (udp)"
add chain=forward in-interface-list=LAN src-address-list=!FILTER-EXEMPT protocol=udp dst-port=1194,51820,500,4500 action=drop comment="VPN attempt: drop (udp)"
add chain=forward in-interface-list=LAN src-address-list=!FILTER-EXEMPT protocol=tcp dst-port=1194,1723 action=add-src-to-address-list address-list=VPN-ATTEMPT address-list-timeout=10m comment="VPN attempt: record (tcp)"
add chain=forward in-interface-list=LAN src-address-list=!FILTER-EXEMPT protocol=tcp dst-port=1194,1723 action=drop comment="VPN attempt: drop (tcp)"
add chain=forward in-interface-list=LAN src-address-list=!FILTER-EXEMPT protocol=gre action=drop comment="VPN attempt: drop GRE (PPTP)"
```
| Port / protocol | VPN type |
|---|---|
| UDP/TCP 1194 | OpenVPN |
| UDP 51820 | WireGuard |
| UDP 500, 4500 | IPsec / IKEv2 |
| TCP 1723 + GRE | PPTP |

> Some VPN apps use TCP 443 and look like normal web traffic. Port blocking stops most of them, not all.

---

## Part 5: Auto-block repeat offenders by MAC
A script runs every 10 minutes. A device caught trying **3 checks in a row** (about 30 minutes of attempts) gets its MAC blocked for 24 hours.

### 5.1 Create the script
```
/system script add name=filter-strikes policy=read,write,test source={
:foreach i in=[/ip firewall address-list find where list="VPN-ATTEMPT"] do={
  :local ip [/ip firewall address-list get $i address]
  :if ([:len [/ip firewall address-list find where list="STRIKE-2" address=$ip]] > 0) do={
    :if ([:len [/ip arp find where address=$ip]] > 0) do={
      :local mac [/ip arp get [:pick [/ip arp find where address=$ip] 0] mac-address]
      :if ([:len [/ip firewall filter find where src-mac-address=$mac]] = 0) do={
        /ip firewall filter add chain=forward src-mac-address=$mac action=drop comment=("MAC-BLOCK " . $ip) place-before=0
        /ip firewall address-list add list=MAC-BLOCKED address=$ip timeout=24h comment=$mac
        :log warning ("MAC blocked: " . $mac . " (" . $ip . ")")
      }
    }
  } else={
    :if ([:len [/ip firewall address-list find where list="STRIKE-1" address=$ip]] > 0) do={
      /ip firewall address-list add list=STRIKE-2 address=$ip timeout=24h
    } else={
      /ip firewall address-list add list=STRIKE-1 address=$ip timeout=24h
    }
  }
}
}
```

### 5.2 Run it every 10 minutes
```
/system scheduler add name=filter-strikes interval=10m on-event=filter-strikes policy=read,write,test
```

### 5.3 Auto-unblock after 24 hours
```
/system script add name=mac-unblock policy=read,write,test source={
:foreach r in=[/ip firewall filter find where comment~"^MAC-BLOCK "] do={
  :local ip [:pick [/ip firewall filter get $r comment] 10 50]
  :if ([:len [/ip firewall address-list find where list="MAC-BLOCKED" address=$ip]] = 0) do={
    /ip firewall filter remove $r
    :log info ("MAC unblocked: " . $ip)
  }
}
}
/system scheduler add name=mac-unblock interval=1h on-event=mac-unblock policy=read,write,test
```

---

## Test
1. **Adult site:** open a known adult site. It should be blocked by the family DNS.
2. **DNS bypass:** set a PC's DNS to `8.8.8.8`. Filtering should still work.
3. **Games:** open a game launcher. It shouldn't connect.
4. **VPN:** start a VPN app. It shouldn't connect, and the device appears in:
```
/ip firewall address-list print where list=VPN-ATTEMPT
```
5. **MAC block:** keep the VPN app retrying for 30+ minutes. The log shows `MAC blocked`, and the device loses internet.

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Adult sites still open | Device uses DoH or a cached DNS answer | Part 2.4, then `/ip dns cache flush` and restart the browser |
| Work VPN calls blocked | Device not exempt | Add it to `FILTER-EXEMPT` |
| Game still works | New game domain | Add the domain to `BLOCK-GAMES` |
| Wrong device blocked | Stale ARP entry | Check `/ip arp print` and remove the rule manually |
| Blocked user came back | Phone changed to a new random MAC | Turn off "Private Wi-Fi address" on the device, or use 802.1X |

To unblock a device manually:
```
/ip firewall filter remove [find where comment~"MAC-BLOCK 10.10.50.30"]
/ip firewall address-list remove [find address=10.10.50.30]
```

---

## ✅ Result
- Adult websites blocked, even if users change their DNS
- Games and VPN apps blocked
- Devices that keep trying are blocked by MAC automatically
- Exempt devices are never affected

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)

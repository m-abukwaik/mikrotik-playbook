# 05 · Torrent Throttling with Automatic Block on MikroTik

Stop one user's torrents from slowing down the whole network. Abusers are throttled first, then blocked if the abuse continues, and everything is released automatically.

## How it works
| Stage | Trigger | Action | Duration |
|---|---|---|---|
| 1. Detect | Too many connections, or BitTorrent traffic seen | Add user to `TORRENT-SUSPECT` | 30 min |
| 2. Throttle | User is in `TORRENT-SUSPECT` | Speed limited to < 1 Mbps | while listed |
| 3. Block | Still heavy 30+ min later | Only web and DNS allowed | 2 hours |
| 4. Release | Timers expire | Back to normal | automatic |

Devices in `TORRENT-EXEMPT` (exam PCs, VPN/call devices, servers) are never touched.

## Example used in this guide
| Item | Value |
|---|---|
| LAN interfaces | grouped in interface list `LAN` |
| Connection threshold | 150 new connections per user |
| Throttle speed | 768 kbps per user |

Tune the values for your network.

Tested on: RouterOS v7 (CCR series).

---

## ⚠️ Before you start
- Take a backup first (see [01 · Backup and Restore](01-backup-and-restore.md)).
- FastTrack must be **disabled**, or the throttle queues won't see the traffic:
```
/ip firewall filter disable [find action=fasttrack-connection]
```
- Commands are **case sensitive**, so use lowercase.

---

## Steps

### 1. Prepare the lists
LAN interfaces (skip if the `LAN` list already exists):
```
/interface list add name=LAN
/interface list member add list=LAN interface=LINE-A
```
Repeat the second line for each LAN interface.

Local networks (skip if `LOCAL-NETS` already exists):
```
/ip firewall address-list add list=LOCAL-NETS address=10.0.0.0/8
/ip firewall address-list add list=LOCAL-NETS address=172.16.0.0/12
/ip firewall address-list add list=LOCAL-NETS address=192.168.0.0/16
```

Exempt devices (add one line per device):
```
/ip firewall address-list add list=TORRENT-EXEMPT address=10.10.50.20 comment="Exam PC"
```

### 2. Detect: too many connections
```
/ip firewall mangle add chain=prerouting in-interface-list=LAN src-address-list=!TORRENT-EXEMPT dst-address-list=!LOCAL-NETS connection-state=new connection-limit=150,32 action=add-src-to-address-list address-list=TORRENT-SUSPECT address-list-timeout=30m comment="Detect: too many connections"
```
> Normal browsing rarely goes above 150 connections. Torrent clients often open hundreds.

### 3. Detect: BitTorrent signature (Layer 7)
```
/ip firewall layer7-protocol add name=bittorrent regexp="^(\\x13bittorrent protocol|d1:ad2:id20:)"
/ip firewall mangle add chain=prerouting in-interface-list=LAN src-address-list=!TORRENT-EXEMPT connection-bytes=0-2048 layer7-protocol=bittorrent action=add-src-to-address-list address-list=TORRENT-SUSPECT address-list-timeout=30m comment="Detect: BitTorrent signature"
```
> Layer 7 only checks the first 2 KB of each connection, to keep CPU usage low. Encrypted torrents may not match, so step 2 catches those.

### 4. Throttle: mark suspect traffic
```
/ip firewall mangle add chain=forward dst-address-list=TORRENT-SUSPECT src-address-list=!LOCAL-NETS action=mark-packet new-packet-mark=throttle-down passthrough=no comment="Throttle download"
/ip firewall mangle add chain=forward src-address-list=TORRENT-SUSPECT dst-address-list=!LOCAL-NETS action=mark-packet new-packet-mark=throttle-up passthrough=no comment="Throttle upload"
```
> If you already use packet marks (e.g. guide 04), move these two rules **above** the other `mark-packet` rules.

### 5. Throttle: limit each suspect to < 1 Mbps
```
/queue type add name=pcq-throttle-down kind=pcq pcq-classifier=dst-address pcq-rate=768k
/queue type add name=pcq-throttle-up kind=pcq pcq-classifier=src-address pcq-rate=768k
/queue tree add name=THROTTLE-DOWN parent=global packet-mark=throttle-down queue=pcq-throttle-down comment="Torrent throttle download"
/queue tree add name=THROTTLE-UP parent=global packet-mark=throttle-up queue=pcq-throttle-up comment="Torrent throttle upload"
```

### 6. Escalate: block users who keep going
This script runs every 30 minutes. A suspect who is **still** heavy on two checks in a row gets blocked for 2 hours.
```
/system script add name=torrent-escalate policy=read,write,test source={
:foreach i in=[/ip firewall address-list find where list="TORRENT-SUSPECT"] do={
  :local ip [/ip firewall address-list get $i address]
  :local n [:len [/ip firewall connection find where src-address~("^" . $ip . ":")]]
  :if ($n > 150) do={
    :if ([:len [/ip firewall address-list find where list="TORRENT-WATCH" address=$ip]] > 0) do={
      :if ([:len [/ip firewall address-list find where list="TORRENT-BLOCK" address=$ip]] = 0) do={
        /ip firewall address-list add list=TORRENT-BLOCK address=$ip timeout=2h comment="Sustained torrent"
        :log warning ("Torrent block: " . $ip)
      }
    } else={
      /ip firewall address-list add list=TORRENT-WATCH address=$ip timeout=70m
    }
  }
}
}
```
```
/system scheduler add name=torrent-escalate interval=30m on-event=torrent-escalate policy=read,write,test
```

### 7. Block: allow only web and DNS for blocked users
```
/ip firewall filter add chain=forward src-address-list=TORRENT-BLOCK protocol=udp dst-port=53 action=accept comment="Blocked user: allow DNS"
/ip firewall filter add chain=forward src-address-list=TORRENT-BLOCK protocol=tcp dst-port=80,443 action=accept comment="Blocked user: allow web"
/ip firewall filter add chain=forward src-address-list=TORRENT-BLOCK dst-address-list=!LOCAL-NETS action=drop comment="Blocked user: drop the rest"
/ip firewall filter add chain=forward dst-address-list=TORRENT-BLOCK connection-state=new action=drop comment="Blocked user: no incoming peers"
```
> In WinBox → IP → Firewall → Filter Rules, **drag these four rules to the top**, in this order.

---

## Test
1. Start a torrent on a test PC (one that's not exempt).
2. Within a minute, the PC appears in the list:
```
/ip firewall address-list print where list=TORRENT-SUSPECT
```
3. Its speed drops below 1 Mbps. Check:
```
/queue tree print stats
```
4. Keep the torrent running for over 30 minutes. The PC moves to `TORRENT-BLOCK`, and the log shows `Torrent block`.
5. Stop the torrent. Everything is released automatically when the timers expire.

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| User detected but not slowed | FastTrack enabled, or another mark rule runs first | See "Before you start"; move the throttle marks up |
| Normal users get throttled | Threshold too low | Raise `connection-limit` (e.g. 200–300) |
| Exam PC / VPN affected | Not in exempt list | Add to `TORRENT-EXEMPT` |
| Block never happens | Scheduler not running | `/system scheduler print`, then run the script manually to test |
| High CPU | Layer 7 rule | Keep `connection-bytes=0-2048`, or disable step 3 |

To release a user manually:
```
/ip firewall address-list remove [find address=10.10.50.30]
```

---

## ✅ Result
- Torrent users can't slow down the whole network
- Light abuse is throttled, sustained abuse is blocked
- Exam and VPN devices are protected
- Fully automatic, with no daily admin work

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)

# 00 · First-Time Internet Setup on MikroTik

From a brand-new (or reset) MikroTik to working internet on every device: switches, access points, PCs and phones.

## The plan
```
ISP ──► ether1 (WAN) ──► MikroTik ──► ether2–5 (LAN bridge) ──► Switch ──► Access Point / PCs
```

## Example used in this guide
| Item | Value |
|---|---|
| Internet port | `ether1` → `WAN` |
| LAN ports | `ether2`–`ether5` → `bridge-LAN` |
| Router LAN IP | `10.10.50.1/24` |
| DHCP range | `10.10.50.10` – `10.10.50.254` |
| ISP (static example) | IP `203.0.113.10/24`, gateway `203.0.113.1` |

Replace the values with your own.

Tested on: RouterOS v7 (CCR series).

---

## ⚠️ Before you start
- Get your ISP details: **connection type** (static / DHCP / PPPoE), plus the IP, gateway and DNS, or the PPPoE username and password.
- Download **WinBox** from mikrotik.com.
- Commands are **case sensitive**, so use lowercase.

---

## Step 1: Connect and log in
1. Connect your PC to **ether2** (not ether1).
2. Open WinBox → **Neighbors** tab → click the router's **MAC address**.
3. Log in as `admin`. Newer models print the password on the **sticker**; older models have no password.

## Step 2: Start clean (recommended)
This removes the factory default config, so you know exactly what's on the router.
```
/system reset-configuration no-defaults=yes skip-backup=yes
```
> The router reboots. Reconnect with WinBox using the **MAC address** (there's no IP yet).

## Step 3: Basic settings
```
/system identity set name=MAIN-ROUTER
/user set admin password=YourStrongPassword
/system clock set time-zone-name=Asia/Riyadh
```

## Step 4: Name the ports and create the LAN bridge
```
/interface ethernet set [find default-name=ether1] name=WAN
/interface bridge add name=bridge-LAN
/interface bridge port add bridge=bridge-LAN interface=ether2
/interface bridge port add bridge=bridge-LAN interface=ether3
/interface bridge port add bridge=bridge-LAN interface=ether4
/interface bridge port add bridge=bridge-LAN interface=ether5
```
Interface lists (used by NAT and firewall):
```
/interface list add name=WAN
/interface list add name=LAN
/interface list member add list=WAN interface=WAN
/interface list member add list=LAN interface=bridge-LAN
```

---

## Step 5: Connect the internet
Plug the ISP cable into **ether1 (WAN)**, then pick **one** option.

### Option A: Static IP (fixed IP from the ISP)
```
/ip address add address=203.0.113.10/24 interface=WAN comment="ISP"
/ip route add dst-address=0.0.0.0/0 gateway=203.0.113.1 comment="Default route"
/ip dns set servers=8.8.8.8,1.1.1.1 allow-remote-requests=yes
```

### Option B: DHCP (the ISP gives the IP automatically)
```
/ip dhcp-client add interface=WAN disabled=no comment="ISP"
/ip dns set allow-remote-requests=yes
```

### Option C: PPPoE (username and password from the ISP)
```
/interface pppoe-client add name=pppoe-ISP interface=WAN user=YourUser password=YourPass add-default-route=yes use-peer-dns=yes disabled=no
/interface list member add list=WAN interface=pppoe-ISP
/ip dns set allow-remote-requests=yes
```

### Test from the router
```
/ping 8.8.8.8 count=4
/ping google.com count=4
```
- Both work → internet is up ✅
- The first works, the second fails → DNS problem
- Both fail → check the cable, the ISP details and `/ip route print`

---

## Step 6: LAN IP and DHCP for all devices
```
/ip address add address=10.10.50.1/24 interface=bridge-LAN comment="LAN"
/ip pool add name=pool-LAN ranges=10.10.50.10-10.10.50.254
/ip dhcp-server network add address=10.10.50.0/24 gateway=10.10.50.1 dns-server=10.10.50.1 comment="LAN"
/ip dhcp-server add name=dhcp-LAN interface=bridge-LAN address-pool=pool-LAN lease-time=4h disabled=no
```

## Step 7: NAT (share the internet with the LAN)
```
/ip firewall nat add chain=srcnat out-interface-list=WAN action=masquerade comment="Internet for LAN"
```

## Step 8: Basic firewall (protect the router)
```
/ip firewall filter
add chain=input connection-state=established,related action=accept comment="Input: allow established"
add chain=input connection-state=invalid action=drop comment="Input: drop invalid"
add chain=input protocol=icmp action=accept comment="Input: allow ping"
add chain=input in-interface-list=LAN action=accept comment="Input: allow LAN"
add chain=input action=drop comment="Input: drop everything else"
add chain=forward connection-state=established,related action=accept comment="Forward: allow established"
add chain=forward connection-state=invalid action=drop comment="Forward: drop invalid"
add chain=forward in-interface-list=LAN action=accept comment="Forward: allow LAN out"
add chain=forward connection-nat-state=dstnat action=accept comment="Forward: allow port forwards"
add chain=forward action=drop comment="Forward: drop everything else"
```
> This blocks all access to the router from the internet, including DNS and WinBox. For remote access, see [07 · Secure Remote WinBox Access](07-secure-remote-winbox-access.md).

---

## Step 9: Test every layer
Go in order. If a step fails, fix it before moving on.

| # | Test | How | Expected |
|---|---|---|---|
| 1 | Router → internet | `/ping google.com count=4` | Replies |
| 2 | PC on the router | Connect a PC to ether2 → `ipconfig` | IP `10.10.50.x`, gateway `10.10.50.1` |
| 3 | PC → internet | Browse any website | Loads |
| 4 | Switch | Connect the switch to ether3 → check leases (below) | Switch gets an IP, or ping its static IP |
| 5 | PC behind the switch | Connect a PC to the switch → `ipconfig`, then browse | IP + internet |
| 6 | Access point | Connect the AP to the switch → check leases | AP gets an IP |
| 7 | Wi-Fi device | Connect a phone to the Wi-Fi → browse | Internet works |

See which devices got an IP:
```
/ip dhcp-server lease print
```
Ping a device from the router:
```
/ping 10.10.50.20 count=4
```
> Switches and APs with a **static IP** must use an IP in `10.10.50.x` (outside the DHCP range is best) with gateway `10.10.50.1`.

---

## Step 10: Back up the working setup
See [01 · Backup and Restore](01-backup-and-restore.md).
```
/system backup save name=first-setup password=YourStrongPassword
```

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Router can't ping 8.8.8.8 | Wrong ISP details, or no default route | Check Step 5 and `/ip route print` |
| Router pings 8.8.8.8, not google.com | No DNS | `/ip dns print`; set DNS servers |
| PC gets `169.254.x.x` | DHCP not reaching the PC | Check Step 6 and that the port is in `bridge-LAN` |
| PC has an IP, no internet | Missing NAT | Step 7 |
| Switch/AP not in the leases | Static IP, or the cable | Ping its static IP, check the link light |
| Wi-Fi devices get no IP | AP is in router mode | Set the AP to **bridge / access point mode** |

---

## ✅ Result
- Internet working on the router
- Every device gets an IP automatically
- Switches, access points and Wi-Fi devices all online
- Router protected from the internet
- Working setup backed up

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)

# 08 · Port Forwarding to Internal Devices on MikroTik

Reach internal devices (switches, cameras, NVRs, servers) from outside through the router's public IP, each on its own port, and only from trusted IPs.

## How it works
One public IP, a different public port per device:

| From outside | Goes to | Device |
|---|---|---|
| `203.0.113.10:8081` | `10.10.10.11:80` | Switch Line A |
| `203.0.113.10:8082` | `10.10.10.12:80` | Switch Line B |
| `203.0.113.10:8083` | `10.10.10.13:80` | Switch Line C |
| `203.0.113.10:8084` | `10.10.10.14:80` | Switch Line D |

Replace the values with your own.

Tested on: RouterOS v7 (CCR series).

---

## ⚠️ Before you start
- Take a backup first (see [01 · Backup and Restore](01-backup-and-restore.md)).
- Each device must have:
  - a **fixed IP**
  - its **default gateway set to the router** (e.g. `10.10.10.1`). Without this, the page won't load from outside.
- If the device supports **HTTPS (443)**, forward to 443 instead of 80. Plain HTTP sends passwords unencrypted.
- Commands are **case sensitive**, so use lowercase.

---

## Steps

### 1. Group the WAN interface(s)
Skip if the `WAN` list exists.
```
/interface list add name=WAN
/interface list member add list=WAN interface=ISP-A
```

### 2. List the trusted IPs
Only these IPs can use the forwarded ports.
```
/ip firewall address-list add list=MGMT-ALLOWED address=203.0.113.50 comment="Head office"
```

### 3. Create the port forwards (dst-nat)
```
/ip firewall nat
add chain=dstnat in-interface-list=WAN protocol=tcp dst-port=8081 src-address-list=MGMT-ALLOWED action=dst-nat to-addresses=10.10.10.11 to-ports=80 comment="Switch Line A"
add chain=dstnat in-interface-list=WAN protocol=tcp dst-port=8082 src-address-list=MGMT-ALLOWED action=dst-nat to-addresses=10.10.10.12 to-ports=80 comment="Switch Line B"
add chain=dstnat in-interface-list=WAN protocol=tcp dst-port=8083 src-address-list=MGMT-ALLOWED action=dst-nat to-addresses=10.10.10.13 to-ports=80 comment="Switch Line C"
add chain=dstnat in-interface-list=WAN protocol=tcp dst-port=8084 src-address-list=MGMT-ALLOWED action=dst-nat to-addresses=10.10.10.14 to-ports=80 comment="Switch Line D"
```

### 4. Allow forwarded traffic in the firewall
If your firewall drops forwarded traffic from WAN by default, allow port-forwarded connections:
```
/ip firewall filter add chain=forward in-interface-list=WAN connection-nat-state=dstnat action=accept comment="Allow port forwards"
```
> In WinBox → IP → Firewall → Filter Rules, drag it **above** any "drop from WAN" rule.

---

## Test
1. From a trusted IP, open in a browser:
```
http://203.0.113.10:8081
```
The Switch Line A login page should load. Repeat for 8082–8084.

2. From an untrusted connection (e.g. mobile data), the page should **not** load.

3. Check that the rules are being used:
```
/ip firewall nat print stats where comment~"Switch"
```

---

## Using two internet lines?
If you use dual WAN (see [03 · Dual WAN](03-dual-wan-load-balancing-failover.md)), replies must leave through the same line they came in on. The "Inbound on ISP-A / ISP-B" mangle rules in guide 03 handle this.

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Page doesn't load from outside | Device gateway isn't the router | Set the device gateway to the router IP |
| NAT counter stays 0 | Wrong public IP / port, or source IP not trusted | Check `MGMT-ALLOWED` and the URL |
| NAT counter rises, page still fails | Firewall drops the traffic | Step 4, and check the rule order |
| Works on ISP-A, fails on ISP-B | Reply leaves the wrong line | See "Using two internet lines" |
| Works from outside, not from inside the LAN | Hairpin NAT is needed | Use the device's local IP when inside the LAN |

---

## ✅ Result
- Every internal device reachable from outside on its own port
- Access limited to trusted IPs only
- Clear, commented rules that are easy to add to

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)

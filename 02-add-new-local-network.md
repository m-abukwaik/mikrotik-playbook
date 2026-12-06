# 02 · Add a New Local Network on MikroTik

Add a new LAN on a free physical port, with its own IP range and automatic IPs (DHCP), from zero to working.

## Example used in this guide
| Item | Value |
|---|---|
| Free port | `ether8` → renamed `LAN-NEW` |
| Network | `10.10.50.0/23` (510 addresses) |
| Router IP (gateway) | `10.10.50.1` |
| DHCP range | `10.10.50.10` – `10.10.51.254` |
| Internet port | `WAN` |

Replace these with your own values.

Tested on: RouterOS v7 (CCR series).

---

## ⚠️ Before you start
- Take a backup first (see [01 · Backup and Restore](01-backup-and-restore.md)).
- Make sure the port is **free**: not used and not inside a bridge.
```
/interface print
```
An `S` flag next to the port means it's a bridge member (slave). Pick another port.
- Make sure the new range doesn't overlap any existing network:
```
/ip address print
```
- Commands are **case sensitive**, so use lowercase.

---

## Steps

### 1. Rename the port (clear names save time later)
```
/interface ethernet set [find default-name=ether8] name=LAN-NEW comment="New local network"
```

### 2. Give the router an IP on the new network
```
/ip address add address=10.10.50.1/23 interface=LAN-NEW comment="New local network"
```

### 3. Create the IP pool
Use the **full** range of the subnet so no addresses are wasted.
```
/ip pool add name=pool-new ranges=10.10.50.10-10.10.51.254
```

### 4. Tell DHCP the gateway and DNS
```
/ip dhcp-server network add address=10.10.50.0/23 gateway=10.10.50.1 dns-server=8.8.8.8,1.1.1.1 comment="New local network"
```

### 5. Create the DHCP server
```
/ip dhcp-server add name=dhcp-new interface=LAN-NEW address-pool=pool-new lease-time=4h disabled=no
```

### 6. Make sure the new network has internet (NAT)
Check for an existing masquerade rule:
```
/ip firewall nat print
```
If there's no `masquerade` rule on `out-interface=WAN`, add one:
```
/ip firewall nat add chain=srcnat out-interface=WAN action=masquerade comment="Internet for LAN"
```

---

## Test
1. Connect a laptop or switch to `LAN-NEW`.
2. On the laptop, run `ipconfig`. It should get an IP like `10.10.50.x` with gateway `10.10.50.1`.
3. On the router, confirm the lease:
```
/ip dhcp-server lease print
```
4. From the laptop: `ping 8.8.8.8`, then open any website.

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| DHCP server shows `I` (invalid) | Port has no link (no `R` flag) | Check the cable and the switch power |
| Laptop gets `169.254.x.x` | DHCP not reaching the port | Check steps 4–5; make sure the port isn't a bridge slave |
| IP OK but no internet | No NAT rule | Step 6 |

---

## ✅ Result
- New network on its own port
- Devices get IPs automatically
- Internet works

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)

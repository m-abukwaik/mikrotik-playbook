# 07 · Secure Remote WinBox Access on MikroTik

Manage your router from outside without exposing it to the whole internet.

## Why
WinBox open to the internet (port `8291`) is constantly scanned by bots, and older RouterOS versions had a WinBox vulnerability that leaked passwords. This guide locks access down to trusted IPs only.

## What you'll set up
- A named admin user (no default `admin`)
- WinBox on a non-default port, allowed only from trusted IPs
- Unused services turned off
- MAC access and discovery limited to the LAN

## Example used in this guide
| Item | Value |
|---|---|
| WAN interface(s) | grouped in interface list `WAN` |
| LAN interface(s) | grouped in interface list `LAN` |
| New WinBox port | `28291` |
| Trusted public IP (head office) | `203.0.113.50` |
| New admin user | `netadmin` |

Replace the values with your own.

Tested on: RouterOS v7 (CCR series).

---

## ⚠️ Before you start
- Take a backup first (see [01 · Backup and Restore](01-backup-and-restore.md)).
- Work from the **LAN side**. Wrong rules can lock you out.
- Turn on **Safe Mode** in WinBox (`Ctrl + X`). If you lose connection, changes roll back automatically.
- Commands are **case sensitive**, so use lowercase.

---

## Steps

### 1. Update RouterOS
Old versions have known WinBox vulnerabilities.
```
/system package update check-for-updates
/system package update install
```

### 2. Create a named admin user
```
/user add name=netadmin group=full password=YourStrongPassword comment="Main admin"
```
Log out, log back in as `netadmin`, then disable the default user:
```
/user disable admin
```

### 3. Turn off services you don't use
```
/ip service disable telnet,ftp,www,api,api-ssl
```
> Keep `ssh` only if you use it, and restrict it like WinBox in step 4.

### 4. Move WinBox to a new port and allow trusted IPs only
```
/ip service set winbox port=28291 address=203.0.113.50/32,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16
```
> The `address` list allows the trusted public IP plus your local networks. Every other IP is refused by the service itself.

### 5. Add firewall protection on the WAN side
Create the interface lists (skip if they exist):
```
/interface list add name=WAN
/interface list member add list=WAN interface=ISP-A
/interface list add name=LAN
/interface list member add list=LAN interface=LAN-NEW
```
Add the trusted IPs:
```
/ip firewall address-list add list=MGMT-ALLOWED address=203.0.113.50 comment="Head office"
```
Allow WinBox from trusted IPs only, and drop the rest:
```
/ip firewall filter add chain=input in-interface-list=WAN protocol=tcp dst-port=28291 src-address-list=MGMT-ALLOWED action=accept comment="WinBox from trusted IPs"
/ip firewall filter add chain=input in-interface-list=WAN protocol=tcp dst-port=28291 action=drop comment="WinBox from others: drop"
```
> In WinBox → IP → Firewall → Filter Rules, drag these two rules **near the top**, below "accept established, related".

### 6. Limit MAC access and discovery to the LAN
```
/tool mac-server set allowed-interface-list=LAN
/tool mac-server mac-winbox set allowed-interface-list=LAN
/ip neighbor discovery-settings set discover-interface-list=LAN
```

---

## Test
1. From the trusted IP: connect with WinBox to `<public-IP>:28291` as `netadmin`. **It should work.**
2. From any other internet connection (e.g. mobile data): **it should fail.**
3. The old port `8291` should not answer from outside.
4. Check the drop counter goes up when untrusted IPs try:
```
/ip firewall filter print stats where comment~"WinBox"
```

---

## Need access from a changing IP?
Don't open WinBox to everyone. Use a **VPN** (e.g. WireGuard) and connect to WinBox through the tunnel. That gets its own guide.

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Locked out | Your IP isn't in the allowed list | Connect from the LAN or via MAC-WinBox, then add your IP |
| Works from LAN, not from outside | Firewall drop rule is above the accept rule | Accept must come first |
| Can't log in as `admin` | It's disabled (step 2) | Use `netadmin` |
| WinBox won't connect on the new port | Port not entered | Use `IP:28291` in WinBox |

---

## ✅ Result
- Remote management still works from trusted locations
- The router is invisible to internet scanners
- Default user, unused services and open discovery are removed

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)

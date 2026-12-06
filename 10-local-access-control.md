# 10 · Local Access Control on MikroTik

Control who can reach what inside your network:
- **Servers:** only allowed devices can open them, even if others know the IP.
- **Router management:** only the admin PC can open WinBox / WebFig / SSH.
- **Lines / networks:** can still reach each other normally.

## Example used in this guide
| Item | Value |
|---|---|
| Protected server | `10.10.60.10` (own network `10.10.60.0/24`) |
| Allowed to reach the server | `10.10.50.30`, `10.10.50.31` |
| Admin PC (router management) | `10.10.50.5` |
| Management ports | WinBox `8291`, SSH `22`, WebFig `80/443` |

Replace the values with your own.

Tested on: RouterOS v7 (CCR series).

---

## ⚠️ Before you start
- Take a backup first (see [01 · Backup and Restore](01-backup-and-restore.md)).
- Do this **from the admin PC**, and turn on **Safe Mode** in WinBox (`Ctrl + X`).
- The server must be on a **different network** than the users. Traffic inside the same network never passes through the router, so the router can't filter it.
- Give the server, allowed devices and admin PC **fixed IPs**.
- Commands are **case sensitive**, so use lowercase.

---

## Part 1: Only allowed devices can reach the server

### 1.1 List the allowed devices
```
/ip firewall address-list add list=SERVER-ALLOWED address=10.10.50.30 comment="Allowed PC 1"
/ip firewall address-list add list=SERVER-ALLOWED address=10.10.50.31 comment="Allowed PC 2"
```

### 1.2 Allow them, block everyone else
```
/ip firewall filter add chain=forward dst-address=10.10.60.10 src-address-list=SERVER-ALLOWED action=accept comment="Server: allowed devices"
/ip firewall filter add chain=forward dst-address=10.10.60.10 connection-state=new action=drop comment="Server: block everyone else"
```
> The server's replies and its own outgoing traffic (updates, backups) still work. Only **new** connections **to** the server are filtered.

---

## Part 2: Only the admin PC can manage the router

### 2.1 List the admin PC
```
/ip firewall address-list add list=ADMIN-PC address=10.10.50.5 comment="Admin laptop"
```

### 2.2 Allow management from the admin PC only
```
/ip firewall filter add chain=input src-address-list=ADMIN-PC protocol=tcp dst-port=8291,22,80,443 action=accept comment="Mgmt: admin PC"
/ip firewall filter add chain=input protocol=tcp dst-port=8291,22,80,443 action=drop comment="Mgmt: block everyone else"
```
> If you moved WinBox to another port (see [07 · Secure Remote WinBox Access](07-secure-remote-winbox-access.md)), use that port instead of `8291`.

### 2.3 Restrict the services themselves (second layer)
```
/ip service set winbox address=10.10.50.5/32
/ip service set ssh address=10.10.50.5/32
/ip service set www address=10.10.50.5/32
/ip service set www-ssl address=10.10.50.5/32
```
> Need remote access too? Add the trusted public IP to each `address`, separated by commas.

### 2.4 Close the MAC-WinBox side door
MAC-WinBox ignores IP rules. Limit it to the admin PC's port, or turn it off:
```
/tool mac-server mac-winbox set allowed-interface-list=none
```
> Keep it on a dedicated admin port if you want an emergency way in.

---

## Part 3: Lines can see each other
No rule is needed. MikroTik routes traffic between its local networks by default. Just make sure no old rule blocks it:
```
/ip firewall filter print where chain=forward action=drop
```

---

## Rule order
In WinBox → IP → Firewall → Filter Rules:
1. Accept established, related
2. **Server: allowed devices**
3. **Server: block everyone else**
4. **Mgmt: admin PC**
5. **Mgmt: block everyone else**
6. Your other rules

Every **accept** must come before its **drop**.

---

## Test
| Test | From | Expected |
|---|---|---|
| Open the server | Allowed PC | ✅ Works |
| Open the server | Any other PC | ❌ Blocked |
| WinBox to the router | Admin PC | ✅ Works |
| WinBox to the router | Any other PC | ❌ Blocked |
| Ping between lines | Line A → Line B | ✅ Works |

Check the counters:
```
/ip firewall filter print stats where comment~"Server|Mgmt"
```

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| Others can still reach the server | Server is on the same network as the users | Move the server to its own network |
| Allowed PC is blocked | Its IP changed, or the drop rule is above the accept | Use a fixed IP; fix the rule order |
| Admin locked out | Wrong admin IP | Safe Mode rolls back; otherwise connect via console or MAC-WinBox on the admin port |
| Users lost internet | DNS/DHCP blocked by mistake | The management rule must only list ports 8291, 22, 80, 443 |

---

## ✅ Result
- Sensitive servers are open only to authorized devices
- The router can be managed only from the admin PC
- Normal traffic between lines is unaffected

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)

# 08 · NAT/PAT, DHCP and NTP

## PAT (NAT overload)

All inside hosts share R1's single public address. The router tells sessions apart by source port.

```
interface GigabitEthernet0/0.10
 ip nat inside
interface GigabitEthernet0/0.20
 ip nat inside
interface GigabitEthernet0/1
 ip nat outside
!
ip access-list standard NAT-INSIDE
 permit 192.168.10.0 0.0.0.255
 permit 192.168.20.0 0.0.0.255
ip nat inside source list NAT-INSIDE interface GigabitEthernet0/1 overload
```

| NAT term | In this lab |
|---|---|
| Inside local | 192.168.10.25 (a PC's real address) |
| Inside global | 203.0.113.2 (what the internet sees) |
| Outside global | The web server's public address |

**Static NAT** (publish a server): `ip nat inside source static tcp 192.168.20.10 443 203.0.113.2 443`

Verify: `show ip nat translations`, `show ip nat statistics`. Clear with `clear ip nat translation *`.

## DHCP server on the router

```
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp pool STAFF
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 1.1.1.1 8.8.8.8
```

- Exclude the gateway and any static addresses **before** clients start asking.
- DHCP Discover is a broadcast, and routers don't forward broadcasts. If the DHCP server is in another subnet, put **`ip helper-address <server>`** on the client-facing interface (SVI or subinterface).

Verify: `show ip dhcp binding`, `show ip dhcp pool`, `show ip dhcp conflict`.

## NTP

```
ntp server 203.0.113.1
clock timezone AST 3
```

Correct time matters for logs, certificates and anything Kerberos-based. Verify with `show ntp status` (look for "Clock is synchronized") and `show ntp associations`.

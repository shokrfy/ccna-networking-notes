# 08 · NAT/PAT, DHCP, NTP and Syslog

## PAT (NAT overload)

All inside hosts, HQ and branch, share R1's single public address. The router tells sessions apart by source port.

```
interface GigabitEthernet0/0
 description WAN to ISP
 ip nat outside
interface GigabitEthernet0/1
 description Routed link to DSW1
 ip nat inside
interface GigabitEthernet0/2
 description WAN to Branch R2
 ip nat inside
!
ip access-list standard NAT-INSIDE
 permit 192.168.0.0 0.0.255.255
 permit 172.16.0.0 0.0.255.255
ip nat inside source list NAT-INSIDE interface GigabitEthernet0/0 overload
```

Branch traffic is translated at R1 too, so G0/2 is also `nat inside`. Miss that and the branch can reach HQ but not the internet.

| NAT term | In this lab |
|---|---|
| Inside local | 192.168.10.21 (a PC's real address) |
| Inside global | 203.0.113.2 (what the internet sees) |
| Outside global | 8.8.8.8, or the public web server |

**Static NAT** (publish a server): `ip nat inside source static tcp 192.168.20.10 80 203.0.113.2 80`

Verify with `show ip nat translations` (entries only exist while traffic is flowing, so ping first) and `show ip nat statistics`. Clear with `clear ip nat translation *`.

## DHCP: central server plus relay

R1 serves the HQ VLANs. The PCs are not in R1's subnets, so the SVIs on DSW1/DSW2 relay their broadcasts to it:

```
! on R1
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp pool STAFF
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.20.10
 domain-name lab.local
!
! on DSW1 and DSW2
interface Vlan10
 ip helper-address 10.0.0.1
```

- `default-router` is the **HSRP virtual IP** (.1), not either switch's real address. That's what lets the gateway fail over without the PCs noticing.
- Exclude the gateway and any static addresses **before** clients start asking.
- DHCP Discover is a broadcast, and routers don't forward broadcasts. `ip helper-address` turns it into a unicast to the server and fills in the `giaddr` field, which is how R1 knows which pool to answer from.
- The branch keeps its own small pool on R2, so a WAN outage doesn't stop branch PCs getting addresses.

R1's binding table shows three staff PCs and the Wi-Fi phone, all through the relay:

![R1 OSPF, routes and DHCP bindings](../images/pt-r1-ospf-routes-dhcp.png)

Verify: `show ip dhcp binding`, `show ip dhcp pool`, `show ip dhcp conflict`.

## End to end

STAFF-PC1 got its address from DHCP, resolves `www.lab.local` through SRV1, reaches 8.8.8.8 through PAT, and reaches the branch over OSPF:

![STAFF-PC1 end-to-end tests](../images/pt-staff-pc-end-to-end.png)

The first ping to a new destination often loses one packet while ARP resolves. That's normal, not a fault.

## NTP and syslog

```
ntp server 192.168.20.20
logging host 192.168.20.20
service timestamps log datetime msec
```

Every router and switch sends its logs to SRV2. Logs are only useful if the timestamps agree, so NTP comes first. With both in place you get one timeline for the whole network, like this OSPF adjacency and the HSRP state changes from both core switches:

![Syslog server collecting from the core](../images/pt-syslog-server.png)

Verify with `show ntp status` (look for "Clock is synchronized") and `show logging` (the remote host and how many messages it has received).

Full config: [R1](../configs/R1.txt) · [DSW1](../configs/DSW1.txt)

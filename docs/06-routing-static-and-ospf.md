# 06 · Static Routing and OSPF

## How a router picks a route

1. **Longest prefix match** wins: a `/27` beats a `/24` beats the default route `/0`.
2. For the same prefix from different sources, the lowest **administrative distance** wins.
3. Within one protocol, the lowest **metric** wins.

| Source | AD |
|---|---|
| Connected | 0 |
| Static | 1 |
| eBGP | 20 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

## Static and default routes

R1 has one static route, the default towards the ISP. Every other router learns it through OSPF.

```
ip route 0.0.0.0 0.0.0.0 203.0.113.1                ! default route to the ISP
ip route 172.16.50.0 255.255.255.0 10.0.12.2        ! static to one network
ip route 172.16.50.0 255.255.255.0 10.0.99.2 150    ! floating static over a backup link, AD 150
```

A **floating static** has a higher AD than the dynamic route, so it only enters the table when the OSPF route disappears.

## OSPFv2, single area, four routers

| Router | Router ID | Runs OSPF on |
|---|---|---|
| R1-EDGE | 1.1.1.1 | Link to DSW1, WAN to R2. Originates the default route |
| R2-BRANCH | 2.2.2.2 | WAN to R1, branch VLANs (passive) |
| DSW1-CORE | 3.3.3.3 | Link to R1, VLAN 99 to DSW2, every HQ VLAN (passive) |
| DSW2-CORE | 4.4.4.4 | VLAN 99 to DSW1, every HQ VLAN (passive) |

R1:

```
router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.12.0 0.0.0.3 area 0
 default-information originate
```

DSW1:

```
router ospf 1
 router-id 3.3.3.3
 passive-interface default
 no passive-interface GigabitEthernet0/1
 no passive-interface Vlan99
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.0.0 0.0.255.255 area 0
```

| Line | Why |
|---|---|
| `router-id` | Set it explicitly. Otherwise it comes from the highest loopback or interface IP and can change after a reload |
| `network … area 0` | Enables OSPF on interfaces matching the wildcard **and** advertises their subnets |
| `passive-interface default` + `no passive-interface …` | On a switch with many SVIs, flip the default. Advertise every VLAN, but only send hellos where a neighbour actually is |
| `default-information originate` | R1 shares its static default with everyone, so nobody else needs one |
| `ip ospf network point-to-point` (optional, on /30 links) | No DR/BDR election on a two-router link, so adjacency forms faster |

### Neighbours only form if these match

Area ID, subnet and mask, hello and dead timers, authentication, MTU (otherwise the adjacency stalls in EXSTART/EXCHANGE), and a compatible network type. Router IDs must be **unique**.

## In the lab

R1 has two FULL neighbours: DSW1 (3.3.3.3) and R2 (2.2.2.2). The routing table shows every HQ VLAN via 10.0.0.2, the branch subnets via 10.0.12.2, and the gateway of last resort pointing at the ISP:

![R1 OSPF neighbours, routes and DHCP bindings](../images/pt-r1-ospf-routes-dhcp.png)

DSW1 learns the branch networks and `O*E2 0.0.0.0/0` from R1. That one default route is all the internet access the core switches need.

## Verify

| Command | Look for |
|---|---|
| `show ip ospf neighbor` | Every expected neighbour in state **FULL** (FULL/DROTHER is also normal on multi-access segments) |
| `show ip route ospf` | `O` routes for remote subnets. `O*E2 0.0.0.0/0` everywhere except R1 |
| `show ip protocols` | Router ID, networks, passive interfaces |
| `show ip ospf interface brief` | Which interfaces run OSPF, their cost and state |

Full configs: [R1](../configs/R1.txt) · [R2](../configs/R2.txt) · [DSW1](../configs/DSW1.txt) · [DSW2](../configs/DSW2.txt)

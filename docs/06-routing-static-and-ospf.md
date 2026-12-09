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

```
ip route 0.0.0.0 0.0.0.0 203.0.113.1            ! default route to the ISP
ip route 172.16.2.0 255.255.255.0 10.0.12.2     ! static to a specific network
ip route 172.16.2.0 255.255.255.0 10.0.99.2 150 ! floating static over a backup link, AD 150
```

A **floating static** has a higher AD than the dynamic route, so it only goes into the table when the OSPF route disappears.

## OSPFv2, single area (R1 ↔ R2)

```
router ospf 1
 router-id 1.1.1.1
 passive-interface GigabitEthernet0/0.10
 network 10.0.12.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 default-information originate
```

| Line | Why |
|---|---|
| `router-id` | Set it explicitly. Otherwise it comes from the highest loopback or interface IP and can change |
| `network … area 0` | Enables OSPF on interfaces matching the wildcard **and** advertises their subnets |
| `passive-interface` | Advertise the LAN, but don't send hellos to the PCs |
| `default-information originate` | Share R1's default route with R2 |
| `ip ospf network point-to-point` (on the link) | No DR/BDR election on a two-router link, so adjacency forms faster |

### Neighbours only form if these match

Area ID, subnet and mask, hello and dead timers, authentication, MTU (it stalls in EXSTART/EXCHANGE otherwise), and the network type has to be compatible. Router IDs must be **unique**.

## Verify

| Command | Look for |
|---|---|
| `show ip ospf neighbor` | R2 (2.2.2.2) in state **FULL** |
| `show ip route ospf` | `O 172.16.2.0/24 [110/2] via 10.0.12.2` on R1. On R2, `O*E2 0.0.0.0/0` |
| `show ip protocols` | Router ID, networks, passive interfaces |
| `show ip ospf interface brief` | Which interfaces run OSPF, their cost and state |

Full configs: [R1](../configs/R1.txt) · [R2](../configs/R2.txt)

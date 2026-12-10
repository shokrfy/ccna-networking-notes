# 03 · Inter-VLAN Routing

Hosts in different VLANs are in different subnets, so something has to route between them. The lab uses both standard methods: a Layer-3 switch at HQ and a router-on-a-stick at the branch.

| Method | How | When |
|---|---|---|
| **Layer-3 switch (SVIs)** | `ip routing` + `interface vlan X` on a multilayer switch | Most campus networks. Routes in hardware at wire speed |
| **Router-on-a-stick** | One trunk to the router, one subinterface per VLAN | Small sites and branches, where one router does everything |

## HQ: SVIs on the distribution switches

```
ip routing
!
interface Vlan10
 ip address 192.168.10.2 255.255.255.0
 ip helper-address 10.0.0.1
interface Vlan20
 ip address 192.168.20.2 255.255.255.0
!
interface GigabitEthernet0/1
 description Routed link to R1
 no switchport
 ip address 10.0.0.2 255.255.255.252
```

- Without `ip routing` the 3560 is just a Layer-2 switch with management addresses. It's the first thing to check when VLANs can't reach each other.
- An SVI only comes up when the VLAN exists **and** at least one port carrying that VLAN (access or trunk) is up and forwarding.
- `no switchport` turns a switch port into a routed port, which is how DSW1 connects to R1 with a /30 instead of another trunk.
- The PCs don't use .2 as their gateway. They use .1, a virtual address shared by DSW1 and DSW2 with HSRP. See [chapter 11](11-hsrp-and-failover.md).

## Branch: router-on-a-stick on R2

```
interface GigabitEthernet0/2
 no ip address
 no shutdown
!
interface GigabitEthernet0/2.50
 encapsulation dot1Q 50
 ip address 172.16.50.1 255.255.255.0
interface GigabitEthernet0/2.99
 encapsulation dot1Q 99
 ip address 172.16.99.1 255.255.255.0
interface GigabitEthernet0/2.999
 encapsulation dot1Q 999 native
```

- The **physical** interface needs `no shutdown`. The subinterfaces inherit it.
- Each subinterface address is the default gateway for its VLAN.
- The switch side (BSW1 G0/1) is a trunk allowing 50 and 99 with native 999.

## In the lab

A traceroute from a branch PC to the HQ web server shows both designs in one path: R2's subinterface (172.16.50.1), the WAN to R1 (10.0.12.1), the routed link into DSW1 (10.0.0.2), then the server.

![Traceroute from the branch to HQ](../images/pt-branch-traceroute.png)

## Troubleshooting order

1. PC: right IP, mask and **gateway**? (`ipconfig`)
2. Switch: port in the right VLAN (`show vlan brief`), and a trunk that allows it (`show interfaces trunk`)?
3. Layer-3 switch: `ip routing` on, SVI `up/up` (`show ip interface brief`)?
4. Router: subinterface up with the right `encapsulation dot1Q` number?
5. `show ip route`: every VLAN listed as **C**onnected on the device doing the routing?

Full configs: [DSW1](../configs/DSW1.txt) · [R2](../configs/R2.txt) · [BSW1](../configs/BSW1.txt)

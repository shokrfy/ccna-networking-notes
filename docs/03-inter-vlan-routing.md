# 03 · Inter-VLAN Routing

Hosts in different VLANs are in different subnets, so something has to route between them.

| Method | How | When |
|---|---|---|
| **Router-on-a-stick** | One trunk to the router, one subinterface per VLAN | Small sites, labs, branch routers |
| **Layer-3 switch (SVIs)** | `ip routing` + `interface vlan X` on a multilayer switch | Anything bigger. Routes at wire speed |

## Router-on-a-stick (what R1 does)

```
interface GigabitEthernet0/0
 no ip address
 no shutdown
!
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
!
interface GigabitEthernet0/0.999
 encapsulation dot1Q 999 native
```

- The **physical** interface needs `no shutdown`. The subinterfaces inherit it.
- Each subinterface address is the **default gateway** for its VLAN.
- The switch side of the link must be a trunk that allows those VLANs.

## The same thing on a Layer-3 switch

```
ip routing
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface Vlan20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
```

An SVI only comes up if the VLAN exists and at least one port in that VLAN (access or trunk) is up.

## Troubleshooting order

1. PC: right IP, mask and **gateway**? (`ipconfig`)
2. Switch: port in the right VLAN (`show vlan brief`), trunk allowing it (`show interfaces trunk`)?
3. Router: subinterface up with the right `encapsulation dot1Q` number (`show ip interface brief`)?
4. Router: `show ip route` lists every VLAN as **C**onnected?

Full config: [R1](../configs/R1.txt)

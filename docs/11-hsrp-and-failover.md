# 11 · First-Hop Redundancy (HSRP) and a Failover Test

Two distribution switches don't help much if every PC has `192.168.10.2` typed in as its gateway and DSW1 dies. A **first-hop redundancy protocol** gives the two switches one shared virtual IP and MAC. One switch answers for it, the other waits, and the PCs never know which one is doing the work.

| Protocol | Standard | Roles | Load sharing | Virtual MAC |
|---|---|---|---|---|
| **HSRP** v1/v2 | Cisco | Active / Standby | Per VLAN (different active per group) | 0000.0c07.acXX (v1) |
| **VRRP** | RFC 5798 | Master / Backup | Per group | 0000.5e00.01XX |
| **GLBP** | Cisco | AVG / AVF | Real load balancing within one group | 0007.b400.XXYY |

## The lab config

DSW1 (active for every VLAN):

```
interface Vlan10
 ip address 192.168.10.2 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 priority 110
 standby 10 preempt
```

DSW2 (standby):

```
interface Vlan10
 ip address 192.168.10.3 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 preempt
```

| Line | Why |
|---|---|
| `standby 10 ip 192.168.10.1` | The virtual gateway. DHCP hands this out as `default-router` |
| `priority 110` | Highest priority wins Active. The default is 100, so DSW1 wins |
| `preempt` | Without it, a recovered DSW1 would stay Standby forever, because HSRP doesn't take the role back by default |

The same pattern repeats for VLANs 20, 30 and 99. DSW1 is also the STP root for those VLANs ([chapter 04](04-spanning-tree.md)), so the active gateway sits on the forwarding path.

## Normal state

DSW2 is Standby for all four groups, with DSW1 (.2) as Active. OSPF is FULL with DSW1 over VLAN 99, and its STP root port is `Po1`:

![DSW2 HSRP standby, OSPF and STP](../images/pt-dsw2-hsrp-standby-ospf.png)

## The test: take DSW1's VLAN 10 gateway away

```
DSW1(config)# interface vlan 10
DSW1(config-if)# shutdown
```

DSW2 logs `Vlan10 Grp 10 state Standby -> Active` and starts answering for 192.168.10.1. The other three groups don't move:

![DSW2 takes over VLAN 10](../images/pt-hsrp-failover-dsw2-active.png)

Meanwhile on STAFF-PC1, which still has 192.168.10.1 as its gateway and was never told anything changed, the internet keeps working. One lost packet while DSW2 took over, then normal replies:

![Ping from STAFF-PC1 during the failover](../images/pt-hsrp-failover-ping.png)

## Recovery and preemption

```
DSW1(config)# interface vlan 10
DSW1(config-if)# no shutdown
```

About two seconds after the SVI comes up, `preempt` puts DSW1 back to Active (`Standby -> Active`), with DSW2 (.3) listed as Standby again:

![DSW1 preempts back to Active](../images/pt-hsrp-preempt-dsw1.png)

## Tuning worth knowing

| Feature | Command | Why |
|---|---|---|
| Faster failover | `standby 10 timers msec 200 msec 750` | Default hello 3 s / hold 10 s. Sub-second timers cut the outage |
| Track the uplink | `standby 10 track 1 decrement 20` + `track 1 interface g0/1 line-protocol` | If DSW1 loses its link to R1, it gives up Active even though its SVI is fine |
| Version 2 | `standby version 2` | Group numbers up to 4095 (match the VLAN ID), IPv6 support |
| Load sharing | Make DSW2 active for VLANs 20 and 30 | Both switches route traffic instead of one sitting idle. Move the STP root to match |

## Verify

| Command | Look for |
|---|---|
| `show standby brief` | `Active` on one switch, `Standby` on the other, both with the same virtual IP. "unknown" in the Standby column means the peer isn't heard |
| `show standby vlan 10` | Hello/hold timers, preemption, virtual MAC, who the active router is |
| `debug standby events` | State changes as they happen (turn it off afterwards) |

Full configs: [DSW1](../configs/DSW1.txt) · [DSW2](../configs/DSW2.txt)

# 04 · Spanning Tree (STP / Rapid PVST+)

Every access switch in the lab has two uplinks, one to each distribution switch. That's a loop, and without STP a single broadcast would circle forever. STP blocks just enough ports to leave a loop-free tree.

## How the tree is built

1. **Elect the root bridge**: the lowest bridge ID (priority, then MAC). Default priority is 32768 + VLAN ID.
2. Each non-root switch picks one **root port**: its lowest-cost path to the root.
3. Each segment gets one **designated port**: the side with the lowest cost to the root.
4. Everything else becomes **alternate** (discarding).

| Link speed | STP cost (short) |
|---|---|
| 10 Mb/s | 100 |
| 100 Mb/s | 19 |
| 1 Gb/s | 4 |
| 10 Gb/s | 2 |

A port-channel gets a lower cost than its members (12 for 2 × 100 Mb/s in the lab), which is one reason the DSW1–DSW2 bundle is preferred over going through an access switch.

## Never leave the root election to chance

By default the switch with the lowest MAC wins, which is often the oldest one in the cupboard. Put the root where the traffic goes. In the lab that's DSW1, which is also the HSRP active gateway:

```
DSW1(config)# spanning-tree mode rapid-pvst
DSW1(config)# spanning-tree vlan 10,20,30,99 root primary
DSW2(config)# spanning-tree vlan 10,20,30,99 root secondary
```

`root primary` sets the priority to 24576 (or lower if needed), and `root secondary` sets 28672. Keeping the STP root and the HSRP active router on the same switch means frames from the PCs take the direct path to their gateway instead of crossing the other switch first.

## In the lab

On DSW1, "This bridge is the root" and every port is designated/forwarding:

![DSW1 EtherChannel and STP](../images/pt-dsw1-etherchannel-stp.png)

On DSW2 the root port is `Po1` (cost 12) towards DSW1. Its downlinks are still designated, so the blocking happens at the access layer. In the topology view the amber link lights are the alternate ports on ASW1 and ASW2 towards DSW2:

![Topology with STP blocking ports](../images/pt-topology.png)

## Edge protection

| Feature | Where | Effect |
|---|---|---|
| `spanning-tree portfast` | Ports facing PCs, servers and the AP | Goes straight to forwarding, so no 30-second wait for DHCP |
| `spanning-tree bpduguard enable` | The same ports | If a BPDU arrives (someone plugged in a switch), the port goes **err-disabled** |
| `spanning-tree guard root` | Downlinks on distribution switches | Stops a downstream switch from becoming root |

Recover an err-disabled port with `shutdown` / `no shutdown` once the cause is removed, or set up `errdisable recovery cause bpduguard`.

## Verify

| Command | Look for |
|---|---|
| `show spanning-tree vlan 10` | "This bridge is the root" on DSW1. Root port `Po1` on DSW2. `Altn BLK` on one uplink of each access switch |
| `show spanning-tree summary` | Mode `rapid-pvst`, PortFast / BPDU Guard defaults |
| `show interfaces status err-disabled` | Ports shut down by BPDU Guard or port security |

Full configs: [DSW1](../configs/DSW1.txt) · [DSW2](../configs/DSW2.txt) · [ASW1](../configs/ASW1.txt)

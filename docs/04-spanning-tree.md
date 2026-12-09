# 04 · Spanning Tree (STP / Rapid PVST+)

Redundant switch links cause broadcast storms without loop prevention. STP blocks just enough ports to leave a loop-free tree.

## How the tree is built

1. **Elect the root bridge**: the lowest bridge ID (priority, then MAC). Default priority is 32768 + VLAN ID.
2. Each non-root switch picks one **root port**: the lowest cost path to the root.
3. Each segment gets one **designated port**: the side with the lowest cost to the root.
4. Everything else becomes **alternate/blocking**.

| Link speed | STP cost (short) |
|---|---|
| 10 Mb/s | 100 |
| 100 Mb/s | 19 |
| 1 Gb/s | 4 |
| 10 Gb/s | 2 |

## Never leave the root election to chance

By default the switch with the lowest MAC wins, which is often the oldest one in the cupboard. In the lab, SW1 is root and SW2 is backup:

```
SW1(config)# spanning-tree mode rapid-pvst
SW1(config)# spanning-tree vlan 10,20,99 root primary
SW2(config)# spanning-tree vlan 10,20,99 root secondary
```

`root primary` sets priority 24576 (or lower if needed), and `root secondary` sets 28672.

## Edge protection

| Feature | Where | Effect |
|---|---|---|
| `spanning-tree portfast` | Ports facing PCs and servers | Goes straight to forwarding, so no 30-second wait for DHCP |
| `spanning-tree bpduguard enable` | The same ports | If a BPDU arrives (someone plugged in a switch), the port goes **err-disabled** |
| `spanning-tree guard root` | Downstream ports on distribution switches | Stops a downstream switch from becoming root |

Recover an err-disabled port with `shutdown` / `no shutdown` once the cause is removed, or set up `errdisable recovery cause bpduguard`.

## Verify

| Command | Look for |
|---|---|
| `show spanning-tree vlan 10` | "This bridge is the root" on SW1. Port roles and states |
| `show spanning-tree summary` | Mode `rapid-pvst`, PortFast / BPDU Guard defaults |
| `show interfaces status err-disabled` | Ports shut down by BPDU Guard or port security |

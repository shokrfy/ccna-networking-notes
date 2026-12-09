# 05 · EtherChannel

Two links between SW1 and SW2 would normally mean STP blocks one. **EtherChannel** bundles them into one logical link (`Port-channel1`), so both carry traffic and losing one cable doesn't trigger an STP change.

## LACP (what the lab uses)

```
interface range GigabitEthernet0/1 - 2
 channel-group 1 mode active
!
interface Port-channel1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99
```

| Protocol | Modes | Forms a channel when |
|---|---|---|
| LACP (802.3ad, open standard) | `active` / `passive` | active–active or active–passive |
| PAgP (Cisco) | `desirable` / `auto` | desirable–desirable or desirable–auto |
| Static | `on` | on–on only, with no negotiation (risky) |

passive–passive or auto–auto never forms a channel. Nobody starts the conversation.

## Member ports must match

Speed, duplex, access VLAN or trunk mode, native and allowed VLANs. Configure settings on the **Port-channel interface** and let them push down to the members. A mismatch puts a member into the **suspended** (`s`) state.

## Verify

| Command | Look for |
|---|---|
| `show etherchannel summary` | `Po1(SU)`: **S** = Layer 2, **U** = in use. Members flagged `(P)` = bundled |
| `show interfaces trunk` | `Po1` listed as the trunk, not Gi0/1 and Gi0/2 |
| `show etherchannel load-balance` | The hash used to spread traffic (src-dst-ip is a good choice) |

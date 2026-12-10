# 05 · EtherChannel

Two links between DSW1 and DSW2 would normally mean STP blocks one of them. **EtherChannel** bundles them into one logical link (`Port-channel1`), so both carry traffic, and losing a cable doesn't trigger an STP recalculation.

## LACP (what the lab uses)

```
interface range FastEthernet0/23 - 24
 channel-group 1 mode active
!
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,99
```

| Protocol | Modes | Forms a channel when |
|---|---|---|
| LACP (802.3ad, open standard) | `active` / `passive` | active–active or active–passive |
| PAgP (Cisco) | `desirable` / `auto` | desirable–desirable or desirable–auto |
| Static | `on` | on–on only, with no negotiation (risky) |

passive–passive or auto–auto never forms a channel, because neither side starts the conversation.

## Member ports must match

Speed, duplex, access VLAN or trunk mode, native and allowed VLANs. Configure settings on the **Port-channel interface** and let them push down to the members. A mismatch puts a member in the **suspended** (`s`) state.

## In the lab

`Po1(SU)` with both members flagged `(P)`:

![EtherChannel summary on DSW1](../images/pt-dsw1-etherchannel-stp.png)

### Something that bit me

After reopening the saved Packet Tracer file, DSW2 showed every HSRP group as `Listen` with the active router "unknown", while DSW1 also thought it was alone. Both switches claimed to be the gateway. `show etherchannel summary` looked fine, but the VLANs weren't forwarding over `Po1` yet (`show interfaces trunk` on DSW2 listed **none** under "forwarding state and not pruned"). A `shutdown` / `no shutdown` on `Port-channel1` brought the bundle back properly. Within seconds HSRP settled into Active/Standby and OSPF over VLAN 99 went FULL.

The lesson works for real hardware too. When two redundant devices both act as primary, check the link between them before you touch the protocol.

## Verify

| Command | Look for |
|---|---|
| `show etherchannel summary` | `Po1(SU)`: **S** = Layer 2, **U** = in use. Members flagged `(P)` = bundled |
| `show interfaces trunk` | `Po1` listed as the trunk (not Fa0/23 and Fa0/24), with VLANs in the forwarding column |
| `show etherchannel load-balance` | The hash used to spread traffic (src-dst-ip is a good choice) |

Full configs: [DSW1](../configs/DSW1.txt) · [DSW2](../configs/DSW2.txt)

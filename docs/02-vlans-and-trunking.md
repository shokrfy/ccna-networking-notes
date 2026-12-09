# 02 · VLANs and Trunking

![Lab topology](../diagrams/lab-topology.svg)

## VLAN plan for the lab

| VLAN | Name | Subnet | Purpose |
|---|---|---|---|
| 10 | STAFF | 192.168.10.0/24 | User PCs, addresses from DHCP |
| 20 | SERVERS | 192.168.20.0/24 | Servers, static addresses |
| 99 | MGMT | 192.168.99.0/24 | Switch SVIs, SSH management only |
| 999 | NATIVE-UNUSED | — | Native VLAN on trunks, carries no users |
| 666 | PARKING | — | Unused access ports, all shut down |

## Access ports

```
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
```

Hard-code `mode access`. Leaving a port in the default dynamic mode lets a device negotiate a trunk with DTP and reach every VLAN.

## Trunks (802.1Q)

```
interface Port-channel1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99
 switchport nonegotiate
```

| Line | Why |
|---|---|
| `mode trunk` | Static trunk, no guessing |
| `native vlan 999` | Untagged traffic lands in a VLAN nobody uses, which defeats VLAN-hopping by double tagging |
| `allowed vlan 10,20,99` | Prune everything else off the trunk |
| `nonegotiate` | Turn DTP off |

The native VLAN must **match on both ends**, or CDP logs a mismatch and untagged frames leak between VLANs.

## Verify

| Command | Look for |
|---|---|
| `show vlan brief` | Each access port listed under the right VLAN |
| `show interfaces trunk` | Mode `on`, the native VLAN, **allowed and active** VLAN lists |
| `show interfaces f0/1 switchport` | Administrative mode, access VLAN, whether trunking is negotiated |

Full configs: [SW1](../configs/SW1.txt) · [SW2](../configs/SW2.txt)

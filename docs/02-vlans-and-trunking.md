# 02 · VLANs and Trunking

![Lab topology](../diagrams/lab-topology.svg)

## VLAN plan for the lab

| VLAN | Name | Subnet | Gateway | Purpose |
|---|---|---|---|---|
| 10 | STAFF | 192.168.10.0/24 | .1 (HSRP) | Staff PCs, DHCP from R1 |
| 20 | SERVERS | 192.168.20.0/24 | .1 (HSRP) | DNS/web and syslog/NTP servers, static |
| 30 | WIFI | 192.168.30.0/24 | .1 (HSRP) | Guest Wi-Fi behind the AP, filtered by an ACL |
| 99 | MGMT | 192.168.99.0/24 | .1 (HSRP) | Switch management SVIs, SSH only |
| 50 | BRANCH-USERS | 172.16.50.0/24 | .1 (R2) | Branch PCs, DHCP from R2 |
| 999 | NATIVE-UNUSED | — | — | Native VLAN on every trunk, carries no users |
| 666 | PARKING | — | — | Unused access ports, all shut down |

The HQ switches all carry the same VLAN list. The branch switch only knows VLANs 50, 99 and 999, so a mistake at the branch can't leak into HQ.

## Access ports

```
interface range FastEthernet0/1 - 2
 description Staff PCs
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
```

Hard-code `mode access`. Leave a port in the default dynamic mode and a device can negotiate a trunk with DTP and reach every VLAN.

## Trunks (802.1Q)

The uplinks from each access switch (ASW1 shown):

```
interface range GigabitEthernet0/1 - 2
 description Uplinks to DSW1 / DSW2
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,99
 switchport nonegotiate
```

| Line | Why |
|---|---|
| `mode trunk` | Static trunk, no guessing |
| `native vlan 999` | Untagged traffic lands in a VLAN nobody uses, which defeats VLAN hopping by double tagging |
| `allowed vlan 10,20,30,99` | Prune everything else off the trunk |
| `nonegotiate` | Turn DTP off |

On the 3560 distribution switches there's one extra line before `switchport mode trunk`: `switchport trunk encapsulation dot1q`. Older multilayer switches also support ISL, so they won't trunk until you pick the encapsulation. The 2960 only does 802.1Q and doesn't have the command.

The native VLAN must **match on both ends**. If it doesn't, CDP logs a mismatch and untagged frames leak between VLANs.

## In the lab

`show vlan brief` on ASW1: two staff ports in VLAN 10, the AP in VLAN 30, and every other port parked in VLAN 666.

![ASW1 VLANs, port security and DHCP snooping](../images/pt-asw1-port-security-snooping.png)

## Verify

| Command | Look for |
|---|---|
| `show vlan brief` | Each access port listed under the right VLAN |
| `show interfaces trunk` | Mode `on`, the native VLAN, **allowed and active** VLAN lists, and which VLANs are forwarding (not pruned or blocked by STP) |
| `show interfaces f0/1 switchport` | Administrative mode, access VLAN, whether trunking is negotiated |

Full configs: [ASW1](../configs/ASW1.txt) · [ASW2](../configs/ASW2.txt) · [BSW1](../configs/BSW1.txt) · [DSW1](../configs/DSW1.txt)

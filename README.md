<p align="center">
  <img src="assets/banner.svg" alt="CCNA networking notes" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cisco-CCNA-1BA0D7?style=flat-square&logo=cisco&logoColor=white" alt="CCNA">
  <img src="https://img.shields.io/badge/IOS-config%20files-1BA0D7?style=flat-square" alt="IOS configs">
  <img src="https://img.shields.io/github/last-commit/shokrfy/ccna-networking-notes?style=flat-square&color=blue" alt="Last commit">
</p>

My CCNA notes rebuilt around **one small network** that every chapter configures a piece of. Instead of isolated snippets, you get a complete design: VLANs, a router-on-a-stick, an LACP bundle, STP tuned on purpose, OSPF to a branch, ACLs, PAT to the ISP, and access-port security. The full config of every device is included.

These are the same building blocks I run in production at work (VLANs, OSPF, DHCP, firewalls), written down cleanly.

---

## The lab

<p align="center">
  <img src="diagrams/lab-topology.svg" alt="Lab topology" width="90%">
</p>

| Device | Role | Config |
|---|---|---|
| R1 | Edge router: router-on-a-stick, DHCP, OSPF, PAT, ACLs | [configs/R1.txt](configs/R1.txt) |
| R2 | Branch router, OSPF neighbour | [configs/R2.txt](configs/R2.txt) |
| SW1 | STP root, trunk to R1, LACP to SW2, port security | [configs/SW1.txt](configs/SW1.txt) |
| SW2 | STP secondary, DHCP snooping | [configs/SW2.txt](configs/SW2.txt) |

The configs are written for Packet Tracer / Catalyst 2960 + ISR syntax. Every password is `CHANGE-ME`.

## Chapters

| # | Topic | In the lab |
|---|---|---|
| 01 | [IPv4 subnetting](docs/01-subnetting.md) | Magic-number method, VLSM, wildcards, checked with `ipcalc` |
| 02 | [VLANs and trunking](docs/02-vlans-and-trunking.md) | VLAN plan, hardened 802.1Q trunks, unused native VLAN |
| 03 | [Inter-VLAN routing](docs/03-inter-vlan-routing.md) | Router-on-a-stick on R1, SVI alternative, troubleshooting order |
| 04 | [Spanning tree](docs/04-spanning-tree.md) | Rapid PVST+, deliberate root placement, PortFast + BPDU Guard |
| 05 | [EtherChannel](docs/05-etherchannel.md) | LACP Po1 between SW1 and SW2 |
| 06 | [Static routing and OSPF](docs/06-routing-static-and-ospf.md) | AD, floating statics, OSPF area 0 to R2, default route origination |
| 07 | [ACLs](docs/07-acls.md) | Extended ACL near the source, VTY `access-class` |
| 08 | [NAT/PAT, DHCP, NTP](docs/08-nat-dhcp-ntp.md) | PAT to the ISP, DHCP pool, helper-address |
| 09 | [Device and port security](docs/09-device-security.md) | SSH only, port security, DHCP snooping, DAI |
| 10 | [Wireless, automation, exam tips](docs/10-wireless-automation-and-exam-tips.md) | WLC/CAPWAP, REST/JSON, Ansible |

Each chapter ends with the **`show` commands to verify it and what a healthy result looks like**.

## Related

- [linux-administration-handbook](https://github.com/shokrfy/linux-administration-handbook): networking from the Linux side (`ip`, `nmcli`, `ss`)
- [aws-solutions-architect-notes](https://github.com/shokrfy/aws-solutions-architect-notes): the same ideas in a VPC, with an on-prem ↔ AWS comparison table

---

<sub>By <a href="https://github.com/shokrfy">Ahmed Hossam Al-Shokrfy</a> · CCNA · Network &amp; Systems Administrator. Found an error in a config? Open an issue.</sub>

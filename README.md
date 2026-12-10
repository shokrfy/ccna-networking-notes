<p align="center">
  <img src="assets/banner.svg" alt="CCNA networking notes" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cisco-CCNA-1BA0D7?style=flat-square&logo=cisco&logoColor=white" alt="CCNA">
  <img src="https://img.shields.io/badge/IOS-config%20files-1BA0D7?style=flat-square" alt="IOS configs">
  <img src="https://img.shields.io/github/last-commit/shokrfy/ccna-networking-notes?style=flat-square&color=blue" alt="Last commit">
</p>

My CCNA notes rebuilt around **one enterprise-style network** that every chapter configures a piece of. Instead of isolated snippets you get a complete, tested design: a redundant Layer-3 core with HSRP, LACP and tuned spanning tree, OSPF to a branch office, PAT to the ISP, central DHCP with relay, a guest Wi-Fi locked down by an ACL, port security, and central syslog/NTP. The full config of every device is included.

It's built and tested in Packet Tracer 9.0, and every result in the chapters is a screenshot from that run. These are the same building blocks I run in production at work (VLANs, OSPF, DHCP, firewalls), written down cleanly.

---

## The lab

<p align="center">
  <img src="diagrams/lab-topology.svg" alt="Lab topology" width="95%">
</p>

<p align="center">
  <img src="images/pt-topology.png" alt="The lab running in Packet Tracer" width="95%">
</p>

| Device | Role | Config |
|---|---|---|
| R1-EDGE | Edge router: PAT, DHCP server for HQ, OSPF default-route origin, SSH-only | [configs/R1.txt](configs/R1.txt) |
| R2-BRANCH | Branch router: router-on-a-stick, local DHCP, OSPF | [configs/R2.txt](configs/R2.txt) |
| DSW1-CORE | 3560 Layer-3 core: SVIs, HSRP active, STP root, LACP, DHCP relay, Wi-Fi ACL | [configs/DSW1.txt](configs/DSW1.txt) |
| DSW2-CORE | 3560 Layer-3 core: HSRP standby, STP secondary | [configs/DSW2.txt](configs/DSW2.txt) |
| ASW1 / ASW2 | 2960 access: staff PCs, servers, AP. Port security, DHCP snooping | [ASW1](configs/ASW1.txt) · [ASW2](configs/ASW2.txt) |
| BSW1 | 2960 branch access | [configs/BSW1.txt](configs/BSW1.txt) |
| ISP | Stand-in provider with 8.8.8.8 and a public web server | [configs/ISP.txt](configs/ISP.txt) |

Every password in the configs is `CHANGE-ME`.

**Open the lab yourself:** download [lab/ccna-enterprise-lab.pkt](lab/ccna-enterprise-lab.pkt) and open it in Cisco Packet Tracer 9.0 or newer. Everything is configured and cabled, so you can start running `show` commands straight away.

## Proof it works

| | |
|---|---|
| ![HSRP failover](images/pt-hsrp-failover-dsw2-active.png) | ![Guest Wi-Fi ACL](images/pt-wifi-acl-ping.png) |
| **HSRP failover**: DSW1's VLAN 10 gateway shut down, DSW2 goes `Standby -> Active`, and the PCs keep their internet access | **Guest Wi-Fi isolation**: the internet works, a staff PC gets 100% loss |
| ![R1 OSPF and DHCP](images/pt-r1-ospf-routes-dhcp.png) | ![Branch traceroute](images/pt-branch-traceroute.png) |
| **R1**: two FULL OSPF neighbours, every subnet learned, DHCP leases handed out through the relay | **Branch to HQ**: R2 → R1 → DSW1 → server, resolved by the internal DNS |

All 16 tests and their screenshots are in [12 · Lab verification run](docs/12-lab-verification.md).

## Chapters

| # | Topic | In the lab |
|---|---|---|
| 01 | [IPv4 subnetting](docs/01-subnetting.md) | Magic-number method, VLSM, wildcards, checked with `ipcalc` |
| 02 | [VLANs and trunking](docs/02-vlans-and-trunking.md) | VLAN plan, hardened 802.1Q trunks, unused native VLAN, parking VLAN |
| 03 | [Inter-VLAN routing](docs/03-inter-vlan-routing.md) | SVIs on the 3560 core at HQ, router-on-a-stick at the branch |
| 04 | [Spanning tree](docs/04-spanning-tree.md) | Rapid PVST+, root placed with the HSRP active, PortFast + BPDU Guard |
| 05 | [EtherChannel](docs/05-etherchannel.md) | LACP Po1 between the core switches, and a real troubleshooting story |
| 06 | [Static routing and OSPF](docs/06-routing-static-and-ospf.md) | Four OSPF routers in area 0, passive-interface default, default-route origination |
| 07 | [ACLs](docs/07-acls.md) | Guest Wi-Fi ACL on the SVI, VTY `access-class` |
| 08 | [NAT/PAT, DHCP, NTP, syslog](docs/08-nat-dhcp-ntp.md) | PAT for HQ and branch, central DHCP with `ip helper-address`, syslog server |
| 09 | [Device and port security](docs/09-device-security.md) | SSH only, port security, DHCP snooping, DAI |
| 10 | [Wireless, automation, exam tips](docs/10-wireless-automation-and-exam-tips.md) | The lab AP, WLC/CAPWAP, REST/JSON, Ansible |
| 11 | [HSRP and a failover test](docs/11-hsrp-and-failover.md) | Active/standby gateways, failover with a live ping, preemption |
| 12 | [Lab verification run](docs/12-lab-verification.md) | 16 tests, how to rebuild the lab yourself |

Each chapter ends with the **`show` commands to verify it and what a healthy result looks like**.

## Related

- [linux-administration-handbook](https://github.com/shokrfy/linux-administration-handbook): networking from the Linux side (`ip`, `nmcli`, `ss`)
- [aws-solutions-architect-notes](https://github.com/shokrfy/aws-solutions-architect-notes): the same ideas in a VPC, with an on-prem ↔ AWS comparison table

---

<sub>By <a href="https://github.com/shokrfy">Ahmed Hossam Al-Shokrfy</a> · CCNA · Network &amp; Systems Administrator. Found an error in a config? Open an issue.</sub>

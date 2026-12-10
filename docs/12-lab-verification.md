# 12 · Lab Verification Run

After the whole network was built and saved, I tested every feature from the device that would actually notice if it broke. Everything below is a screenshot from that run in Packet Tracer 9.0.

![The lab in Packet Tracer](../images/pt-topology.png)

## Results

| # | Test | From | Expected | Result |
|---|---|---|---|---|
| 1 | Get an address by DHCP through the relay | STAFF-PC1 | 192.168.10.x, gateway .1, DNS 192.168.20.10 | ✔ 192.168.10.21 |
| 2 | Internet through PAT | STAFF-PC1 | Replies from 8.8.8.8 | ✔ 0% loss |
| 3 | Internal DNS | STAFF-PC1 | `www.lab.local` → 192.168.20.10 | ✔ |
| 4 | HQ → branch over OSPF | STAFF-PC1 | Replies from 172.16.50.21 | ✔ |
| 5 | Branch → HQ path | BRANCH-PC1 | R2 → R1 → DSW1 → server | ✔ 4 hops |
| 6 | OSPF adjacencies | R1 | DSW1 and R2 FULL | ✔ |
| 7 | Default route propagation | DSW1 | `O*E2 0.0.0.0/0` via R1 | ✔ |
| 8 | EtherChannel | DSW1 | `Po1(SU)`, both members `(P)` | ✔ |
| 9 | STP root placement | DSW1 / DSW2 | DSW1 root, DSW2 root port Po1 | ✔ |
| 10 | HSRP roles | DSW1 / DSW2 | Active / Standby on all 4 VLANs | ✔ |
| 11 | HSRP failover | STAFF-PC1 while DSW1 Vlan10 is down | Internet still reachable | ✔ 1 packet lost |
| 12 | HSRP preemption | DSW1 | Takes Active back on recovery | ✔ |
| 13 | Guest Wi-Fi isolation | WIFI-PHONE | Staff PC unreachable | ✔ 100% loss |
| 14 | Guest Wi-Fi allowed services | WIFI-PHONE | Internet and the internal web page work | ✔ |
| 15 | Port security / snooping | ASW1 | 2 secured ports, uplinks trusted | ✔ |
| 16 | Central logging | SRV2 | OSPF and HSRP events from DSW1 and DSW2 | ✔ |

## Screenshots

**Staff PC (tests 1–4)**

![STAFF-PC1](../images/pt-staff-pc-end-to-end.png)

**Branch traceroute (test 5)**

![Branch traceroute](../images/pt-branch-traceroute.png)

**R1 routing and DHCP (tests 6, 1)**

![R1](../images/pt-r1-ospf-routes-dhcp.png)

**Core switching (tests 8–10)**

![DSW1](../images/pt-dsw1-etherchannel-stp.png)

![DSW2](../images/pt-dsw2-hsrp-standby-ospf.png)

**HSRP failover and recovery (tests 11–12)**: see [chapter 11](11-hsrp-and-failover.md) for the full sequence.

**Guest Wi-Fi (tests 13–14)**

![Wi-Fi ACL](../images/pt-wifi-acl-ping.png)

![Wi-Fi web](../images/pt-wifi-web-allowed.png)

**Access layer (test 15)**

![ASW1](../images/pt-asw1-port-security-snooping.png)

**Syslog (test 16)**

![Syslog](../images/pt-syslog-server.png)

## Open it or rebuild it yourself

The finished lab is in the repo: [lab/ccna-enterprise-lab.pkt](../lab/ccna-enterprise-lab.pkt) (Packet Tracer 9.0+). Give it a minute after opening, or click the fast-forward time button a few times, so STP and OSPF can converge before you test. To build it from scratch instead:

1. Place the devices from the [topology diagram](../diagrams/lab-topology.svg): 2911 routers, 3560-24PS for the core, 2960-24TT for access, an AccessPoint-PT and a smartphone.
2. Cable them on the ports named in each config's `description` lines.
3. Paste each file from [configs/](../configs) into the matching device's CLI. They start with `enable` / `configure terminal` and end with `write memory`.
4. Give the servers static addresses (SRV1 192.168.20.10, SRV2 192.168.20.20, gateway 192.168.20.1), turn on DNS (`www.lab.local` → 192.168.20.10) on SRV1 and Syslog/NTP on SRV2.
5. Set the PCs and the phone to DHCP, put a WPA2-PSK SSID on the AP and join the phone to it.
6. Run the tests above. If HSRP shows both switches Active, read the note in [chapter 05](05-etherchannel.md).

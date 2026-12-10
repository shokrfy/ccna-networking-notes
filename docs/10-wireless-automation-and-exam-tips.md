# 10 · Wireless, Automation and Exam Tips

## Wireless essentials

| Topic | Remember |
|---|---|
| Bands | 2.4 GHz: longer range, only 3 non-overlapping channels (1, 6, 11). 5 GHz: more channels, shorter range. 6 GHz with Wi-Fi 6E |
| Standards | 802.11n (Wi-Fi 4), ac (Wi-Fi 5), ax (Wi-Fi 6/6E) |
| Architectures | Autonomous APs · Lightweight APs + **WLC** over **CAPWAP** · cloud-managed |
| AP modes | Local, FlexConnect (switches locally if the WLC is unreachable), monitor, sniffer |
| Security | WPA2-Personal (PSK) · WPA2/3-Enterprise (802.1X + RADIUS) · WPA3 uses SAE instead of a PSK handshake |

A lightweight AP's switch port is an **access** port (local mode, traffic tunnelled to the WLC). A FlexConnect AP usually needs a **trunk**.

In the lab, AP-HQ-WIFI is an autonomous AP on ASW1 Fa0/11, an access port in VLAN 30 with PortFast. It broadcasts one WPA2-PSK SSID. Wireless clients land in VLAN 30, get DHCP from R1 through the relay, and are filtered by the `WIFI-IN` ACL ([chapter 07](07-acls.md)). With more than one SSID, you'd trunk the AP port and map each SSID to its own VLAN.

## Automation and programmability

| Topic | Remember |
|---|---|
| Planes | Management (SSH, SNMP) · control (OSPF, STP) · data (forwarding) |
| Controller-based networking | Southbound APIs to devices (NETCONF, RESTCONF, OpenFlow), northbound REST APIs to apps |
| REST | HTTP verbs map to CRUD: GET read · POST create · PUT/PATCH update · DELETE |
| Data formats | **JSON** (key: value, `{}` objects, `[]` arrays), XML, YAML |
| Config management | Ansible (agentless, SSH, YAML playbooks, push) · Puppet / Chef (agent-based, pull) |

A JSON example you should be able to read:

```json
{
  "interface": "GigabitEthernet0/0.10",
  "vlan": 10,
  "ipv4": { "address": "192.168.10.1", "prefix": 24 },
  "enabled": true
}
```

## Exam tips

- Learn subnetting until it's automatic. It's in half of all questions in some form.
- For every `show` command in these notes, know **what a healthy output looks like**. Simulations reward that more than memorised configs.
- In simulations, `do show run | section ospf` from config mode saves time. Remember `copy run start` if the task says the config must persist.
- Read the topology diagram before the question text. Half the answer is in the interface names and addresses.

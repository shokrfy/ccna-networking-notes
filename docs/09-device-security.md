# 09 · Securing Devices and Access Ports

## Management plane

```
hostname R1
ip domain-name lab.local
username admin privilege 15 secret CHANGE-ME
enable secret CHANGE-ME
service password-encryption
banner motd ^Authorized access only.^
crypto key generate rsa general-keys modulus 2048
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
 access-class MGMT-ONLY in
 exec-timeout 10 0
```

- Use `secret` (hashed) instead of `password`. `service password-encryption` only weakly obscures any `password` lines left over.
- SSH needs a hostname, a domain name and RSA keys. Use `modulus 2048` on real gear. Packet Tracer's lab file uses 1024 to keep key generation quick. **Telnet off** (`transport input ssh`).
- The switches are managed on VLAN 99 (192.168.99.11, .12 for the access switches), with `ip default-gateway 192.168.99.1`, the HSRP address.

## Port security

```
interface range FastEthernet0/1 - 2
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
```

| Violation mode | Drops traffic | Logs/counts | Shuts the port |
|---|---|---|---|
| protect | ✔ | ✘ | ✘ |
| restrict | ✔ | ✔ | ✘ |
| shutdown (default) | ✔ | ✔ | ✔ (err-disabled) |

`sticky` learns the MAC addresses and writes them into the running config. Save it, or they're gone after a reload. The AP port deliberately has no port security, because many phones behind one AP would trip it.

## DHCP snooping

DHCP snooping stops a rogue DHCP server: only **trusted** ports (the uplinks towards the real server) may send DHCP offers.

```
ip dhcp snooping
ip dhcp snooping vlan 10,30
no ip dhcp snooping information option
interface range GigabitEthernet0/1 - 2
 ip dhcp snooping trust
```

`no ip dhcp snooping information option` matters here. By default the switch inserts option 82 into requests, and a relay agent (the DSW SVIs) will drop them unless it is told to trust that. Turning it off on the access switch is the usual fix.

The binding table it builds (`show ip dhcp snooping binding`) is what **Dynamic ARP Inspection** uses to drop spoofed ARP replies:

```
ip arp inspection vlan 10
interface range GigabitEthernet0/1 - 2
 ip arp inspection trust
```

## Unused ports

Shut down, in the parking VLAN (666), set to access mode. All three, because a single forgotten port is a free network connection for anyone with a cable.

## In the lab

ASW1: two secured staff ports in `Restrict` mode with one MAC learned each, snooping on VLANs 10 and 30 with only the uplinks trusted, and 21 ports parked in VLAN 666:

![ASW1 port security, DHCP snooping and VLANs](../images/pt-asw1-port-security-snooping.png)

## Verify

| Command | Look for |
|---|---|
| `show port-security` | Max/current MACs and the violation count per port |
| `show port-security interface f0/1` | Status, sticky MACs, last source address |
| `show ip ssh` | SSH enabled, version 2 |
| `show ip dhcp snooping` | Enabled VLANs, trusted interfaces |
| `show interfaces status` | Unused ports `disabled` |

Full configs: [ASW1](../configs/ASW1.txt) · [R1](../configs/R1.txt)

# 09 · Securing Devices and Access Ports

## Management plane

```
hostname R1
ip domain-name lab.local
username admin privilege 15 secret CHANGE-ME
enable secret CHANGE-ME
service password-encryption
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
 access-class MGMT-ONLY in
 exec-timeout 10 0
```

- `secret` (hashed) instead of `password`. `service password-encryption` only weakly obscures any `password` lines that are left.
- SSH needs a hostname, a domain name and RSA keys. **Telnet off** (`transport input ssh`).
- Manage through a dedicated VLAN (99 here), and restrict VTY with an ACL.

## Port security

```
interface FastEthernet0/1
 switchport mode access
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

`sticky` learns the MAC addresses and writes them into the running config. Save it, or they're gone after a reload.

## DHCP snooping and Dynamic ARP Inspection

DHCP snooping stops a rogue DHCP server: only **trusted** ports (uplinks towards the real server) may send DHCP offers.

```
ip dhcp snooping
ip dhcp snooping vlan 10
no ip dhcp snooping information option
interface Port-channel1
 ip dhcp snooping trust
```

The binding table it builds (`show ip dhcp snooping binding`) is then used by **DAI** to drop spoofed ARP replies:

```
ip arp inspection vlan 10
interface Port-channel1
 ip arp inspection trust
```

## Unused ports

Shut down, in an unused "parking" VLAN, set to access mode. All three, because a single forgotten port is a free network connection for anyone with a cable.

## Verify

| Command | Look for |
|---|---|
| `show port-security interface f0/1` | Status, max/current MACs, violation count |
| `show ip ssh` | SSH enabled, version 2 |
| `show ip dhcp snooping` | Enabled VLANs, trusted interfaces |
| `show interfaces status` | Unused ports `disabled` |

# 07 · Access Control Lists

## Rules that decide every ACL question

1. Processed **top to bottom**, and the first match wins.
2. An invisible **`deny any`** sits at the end. An ACL with only deny lines blocks everything.
3. One ACL **per interface, per direction, per protocol**.
4. **Standard** ACLs (source only) go **close to the destination**. **Extended** ACLs (source, destination, protocol, port) go **close to the source**.

## Extended ACL in the lab: guest Wi-Fi gets the internet, not the network

Phones and laptops on the Wi-Fi (VLAN 30) need DHCP, DNS, the company web page and the internet. They must not reach staff PCs, servers, the management VLAN or the branch.

```
ip access-list extended WIFI-IN
 permit udp any any eq bootps
 permit udp 192.168.30.0 0.0.0.255 host 192.168.20.10 eq domain
 permit tcp 192.168.30.0 0.0.0.255 host 192.168.20.10 eq www
 deny   ip 192.168.30.0 0.0.0.255 192.168.0.0 0.0.255.255
 deny   ip 192.168.30.0 0.0.0.255 172.16.0.0 0.0.255.255
 permit ip 192.168.30.0 0.0.0.255 any
!
interface Vlan30
 ip access-group WIFI-IN in
```

| Line | Why |
|---|---|
| `permit udp any any eq bootps` | DHCP Discover comes from 0.0.0.0, so the Wi-Fi subnet as source wouldn't match. Without it the phone never gets an address |
| DNS + HTTP to 192.168.20.10 | The only internal service guests are allowed to use |
| two `deny` lines | Everything else that's private (HQ and branch) |
| `permit … any` | Whatever is left is the internet |

It's applied **inbound on the VLAN 30 SVI** on both DSW1 and DSW2. That's as close to the source as it gets, and it keeps working after an HSRP failover.

## In the lab

From WIFI-PHONE: 8.8.8.8 answers, and a staff PC (192.168.10.21) gets 100% loss.

![Guest Wi-Fi ACL test](../images/pt-wifi-acl-ping.png)

The same phone still loads the internal website, which proves the DNS and HTTP permits come before the deny:

![Guest Wi-Fi reaching the allowed web server](../images/pt-wifi-web-allowed.png)

## Standard ACL: who may manage the router

```
ip access-list standard MGMT-ONLY
 permit 192.168.99.0 0.0.0.255
 permit 192.168.10.0 0.0.0.255
!
line vty 0 4
 access-class MGMT-ONLY in
```

On VTY lines it's `access-class`, not `access-group`. It protects SSH no matter which interface the connection arrives on.

## Editing named ACLs

```
DSW1# show access-lists WIFI-IN
DSW1(config)# ip access-list extended WIFI-IN
DSW1(config-ext-nacl)# 35 permit tcp 192.168.30.0 0.0.0.255 host 192.168.20.10 eq 443
DSW1(config-ext-nacl)# no 35
```

Sequence numbers let you insert or remove single lines without retyping the whole list. That's the main reason to prefer named ACLs. Remember to make the same change on DSW2.

## Verify

| Command | Look for |
|---|---|
| `show access-lists` | Hit counters (`matches`) going up on the line you expect |
| `show ip interface vlan 30` | "Inbound access list is WIFI-IN" |

Full configs: [DSW1](../configs/DSW1.txt) · [R1](../configs/R1.txt)

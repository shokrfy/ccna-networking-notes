# 07 · Access Control Lists

## Rules that decide every ACL question

1. Processed **top to bottom**, and the first match wins.
2. An invisible **`deny any`** sits at the end. An ACL with only deny lines blocks everything.
3. One ACL **per interface, per direction, per protocol**.
4. **Standard** ACLs (source only) go **close to the destination**. **Extended** ACLs (source, destination, protocol, port) go **close to the source**.

## Extended ACL in the lab: staff can't SSH/RDP to servers

```
ip access-list extended STAFF-IN
 deny   tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 22
 deny   tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 3389
 permit ip any any
!
interface GigabitEthernet0/0.10
 ip access-group STAFF-IN in
```

It's applied **inbound on the staff subinterface**, as close to the source as possible, so denied packets are dropped before they're routed at all. Staff can still browse to the servers on HTTP/HTTPS.

## Standard ACL: who may manage the router

```
ip access-list standard MGMT-ONLY
 permit 192.168.99.0 0.0.0.255
!
line vty 0 4
 access-class MGMT-ONLY in
```

On VTY lines it's `access-class`, not `access-group`. This protects SSH no matter which interface the connection arrives on.

## Editing named ACLs

```
R1# show access-lists STAFF-IN
R1(config)# ip access-list extended STAFF-IN
R1(config-ext-nacl)# 15 deny tcp 192.168.10.0 0.0.0.255 host 192.168.20.10 eq 445
R1(config-ext-nacl)# no 30
```

Sequence numbers let you insert or remove single lines without retyping the whole list. That's the main reason to prefer named ACLs.

## Verify

| Command | Look for |
|---|---|
| `show access-lists` | Hit counters (`matches`) going up on the line you expect |
| `show ip interface g0/0.10` | "Inbound access list is STAFF-IN" |

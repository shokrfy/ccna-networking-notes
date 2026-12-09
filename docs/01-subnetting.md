# 01 · IPv4 Subnetting

Everything else in CCNA assumes you can do this quickly and correctly, without a calculator in the exam. The method I use:

## The magic number method

1. Find the **interesting octet**: the one where the mask isn't 255 or 0.
2. **Block size** = 256 − mask value in that octet.
3. Networks start at multiples of the block size. Broadcast = next network − 1.

Example: `192.168.10.77/26` → mask `255.255.255.192` → block size 256 − 192 = **64**
→ networks .0, .64, .128, .192 → .77 is in **.64**, broadcast **.127**, hosts **.65 – .126**.

| Prefix | Mask | Block | Hosts |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | .128 | 128 | 126 |
| /26 | .192 | 64 | 62 |
| /27 | .224 | 32 | 30 |
| /28 | .240 | 16 | 14 |
| /29 | .248 | 8 | 6 |
| /30 | .252 | 4 | 2 (point-to-point links) |

Usable hosts = 2^(host bits) − 2.

## Checking my work

On Linux I verify answers with `ipcalc` (these are from my RHEL lab):

![ipcalc: a /24 and its /26 split](../images/01-ipcalc.png)

![ipcalc: the R1–R2 /30 link and an invalid address](../images/01-ipcalc-p2p.png)

The `/30` is the R1–R2 link in the [lab topology](../diagrams/lab-topology.svg): exactly two usable addresses, `.1` for R1 and `.2` for R2.

## VLSM: biggest first

Allocate the largest subnets first, so the smaller ones fit in the gaps. For `192.168.10.0/24` with needs of 100, 50, 20 hosts and two P2P links:

| Need | Prefix | Subnet | Range |
|---|---|---|---|
| 100 hosts | /25 | 192.168.10.0 | .1 – .126 |
| 50 hosts | /26 | 192.168.10.128 | .129 – .190 |
| 20 hosts | /27 | 192.168.10.192 | .193 – .222 |
| P2P link | /30 | 192.168.10.224 | .225 – .226 |
| P2P link | /30 | 192.168.10.228 | .229 – .230 |

## Wildcard masks

ACLs and OSPF use wildcard masks: wildcard = 255.255.255.255 − subnet mask.
`/24` → `0.0.0.255` · `/30` → `0.0.0.3` · a single host → `0.0.0.0` (or the keyword `host`).

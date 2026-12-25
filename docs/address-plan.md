# Address plan

All labs use the same names and numbers. After three labs, you know them by heart. Every address here is an example for a lab.

## VLANs and networks

| VLAN | Name | Network | Gateway |
|---|---|---|---|
| 10 | Staff | 10.20.10.0/24 | 10.20.10.1 |
| 20 | Guests | 10.20.20.0/24 | 10.20.20.1 |
| 30 | Voice | 10.20.30.0/24 | 10.20.30.1 |
| 40 | Camera (Episode 14) | - | - |
| 50 | Servers (Episode 30) | 10.20.50.0/24 | 10.20.50.1 |
| 99 | Management | 10.20.99.0/24 | 10.20.99.1 |
| 999 | Native, unused | - | - |

## The three routers (Episodes 22 to 28)

| Link | Network | Left side | Right side |
|---|---|---|---|
| R1 to R2 | 10.20.255.0/30 | R1 Gi1/0/2 = .1 | R2 Gi1/0/1 = .2 |
| R2 to R3 | 10.20.255.4/30 | R2 Gi1/0/3 = .5 | R3 Gi1/0/2 = .6 |
| R1 to R3 | 10.20.255.8/30 | R1 Gi1/0/3 = .9 | R3 Gi1/0/1 = .10 |

| Router | Local network (port 10) | Router ID |
|---|---|---|
| R1 | 10.20.10.0/24 | 1.1.1.1 |
| R2 | 10.20.40.0/24 | 2.2.2.2 |
| R3 | 10.20.50.0/24 | 3.3.3.3 |

The rule: **the port number is the number of the neighbor.** R1 reaches R2 over port 2, and R3 over port 3. Port 10 is always the local network.

## Names that you see often

| Name | Address | Job |
|---|---|---|
| PC1 | 10.20.10.11 | Staff |
| PC2 | 10.20.10.12, or 10.20.40.11 behind R2 | Staff |
| PC3 | 10.20.20.13 | Guest |
| DEB01 | 10.20.10.70, or 10.20.99.70 in Episodes 36 and 43 | DNS, web, login and log server |
| SRV1 | 10.20.50.80, or 10.20.10.80 in Episode 33 | Server in another network |
| PC9 | 203.0.113.50 | A computer on the internet, Episode 33 |

## Outside

| What | Address | Remark |
|---|---|---|
| Provider network | 203.0.113.0/24 | Reserved for documentation |
| "The internet" | 9.9.9.9 | Only a loopback address on a router in the lab |
| IPv6 | 2001:db8:20::/48 | Reserved for documentation |
| Domain | homelabit.local | Only in the lab |

## Passwords in the labs

`Change-Me-1`, `Change-Me-2`, `LabPass-Change-Me`, `Other-Pass-Change-Me`, `LabKey-Change-Me`, `LabPass-2026`, `LabAuth123` and `LabPriv123` are examples. **Never use them in a real network.**

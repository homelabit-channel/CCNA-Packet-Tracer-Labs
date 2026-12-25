# Episode 23: Static and default routes

**Season 3: IP routing** | Level: Medium | 15 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 3.2.a, b, c: IPv4 and IPv6 static routing: default, network and host route

## What you learn

- Write static routes in both directions
- Add a host route and a default route
- Do the same with IPv6

## Layout

![Layout of the lab, Episode 23](layout.svg)

> The port number is the number of the neighbor. Port 10 is the local network.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep23-start.pkt](ep23-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **R1** | C9200L-24T-4G |
| **R2** | C9200L-24T-4G |
| **R3** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC2** | PC-PT |
| **SRV1** | Server-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| R1 | Gi1/0/2 | R2 | Gi1/0/1 |
| R2 | Gi1/0/3 | R3 | Gi1/0/2 |
| R1 | Gi1/0/3 | R3 | Gi1/0/1 |
| R1 | Gi1/0/10 | PC1 | Fa0 |
| R2 | Gi1/0/10 | PC2 | Fa0 |
| R3 | Gi1/0/10 | SRV1 | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | 10.20.10.1 |
| **PC2** | 10.20.40.11 | 255.255.255.0 | 10.20.40.1 |
| **SRV1** | 10.20.50.80 | 255.255.255.0 | 10.20.50.1 |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| R1 | Gi1/0/2 | 10.20.255.1/30 |
| R1 | Gi1/0/3 | 10.20.255.9/30 |
| R1 | Gi1/0/10 | 10.20.10.1/24 |
| R2 | Gi1/0/1 | 10.20.255.2/30 |
| R2 | Gi1/0/3 | 10.20.255.5/30 |
| R2 | Gi1/0/10 | 10.20.40.1/24 |
| R3 | Gi1/0/1 | 10.20.255.10/30 |
| R3 | Gi1/0/2 | 10.20.255.6/30 |
| R3 | Gi1/0/10 | 10.20.50.1/24 |
| R1 | Gi1/0/3 | 2001:db8:20:ff13::1/64 |
| R1 | Gi1/0/10 | 2001:db8:20:10::1/64 |
| R3 | Gi1/0/1 | 2001:db8:20:ff13::3/64 |
| R3 | Gi1/0/10 | 2001:db8:20:50::1/64 |

</details>

### Good to know

- The port number is the number of the neighbor: R1 uses port 2 to reach R2, and port 3 to reach R3. Port 10 is always the local network.
- R1, R2 and R3 are switches of the type C9200L. With `ip routing` and `no switchport`, they work as routers.
- In the extended ping, type the long port name: `GigabitEthernet1/0/10`.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP23.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - R1: Prepare R1

On **R1**, tab CLI:

```text
enable
configure terminal
hostname R1
no ip domain lookup
line console 0
logging synchronous
exec-timeout 0 0
exit
ip routing
interface Gi1/0/2
no switchport
ip address 10.20.255.1 255.255.255.252
no shutdown
exit
interface Gi1/0/3
no switchport
ip address 10.20.255.9 255.255.255.252
no shutdown
exit
interface Gi1/0/10
no switchport
ip address 10.20.10.1 255.255.255.0
no shutdown
end
```

- [ ] Step 1 done

### Step 2 - R2: Prepare R2

On **R2**, tab CLI:

```text
enable
configure terminal
hostname R2
no ip domain lookup
line console 0
logging synchronous
exec-timeout 0 0
exit
ip routing
interface Gi1/0/1
no switchport
ip address 10.20.255.2 255.255.255.252
no shutdown
exit
interface Gi1/0/3
no switchport
ip address 10.20.255.5 255.255.255.252
no shutdown
exit
interface Gi1/0/10
no switchport
ip address 10.20.40.1 255.255.255.0
no shutdown
end
```

- [ ] Step 2 done

### Step 3 - R3: Prepare R3

On **R3**, tab CLI:

```text
enable
configure terminal
hostname R3
no ip domain lookup
line console 0
logging synchronous
exec-timeout 0 0
exit
ip routing
interface Gi1/0/1
no switchport
ip address 10.20.255.10 255.255.255.252
no shutdown
exit
interface Gi1/0/2
no switchport
ip address 10.20.255.6 255.255.255.252
no shutdown
exit
interface Gi1/0/10
no switchport
ip address 10.20.50.1 255.255.255.0
no shutdown
end
```

- [ ] Step 3 done

### Step 4 - R1: Routes on R1

On **R1**, tab CLI:

```text
configure terminal
ip route 10.20.50.0 255.255.255.0 Gi1/0/3 10.20.255.10
ip route 10.20.40.0 255.255.255.0 Gi1/0/2 10.20.255.2
end
show ip route static
            
```

**You should see:** Two `S` lines: 10.20.40.0/24 and 10.20.50.0/24.

- [ ] Step 4 done, and my result is the same

### Step 5 - By hand: Wait

Wait 30 seconds.

- [ ] Step 5 done

### Step 6 - PC1: It fails: the way back is missing

On **PC1**, Command Prompt:

```text
ping 10.20.50.80
```

**You should see:** 0 of 4. The packet arrives, but R3 does not know the way back.

- [ ] Step 6 done, and my result is the same

### Step 7 - R3: Routes on R3

On **R3**, tab CLI:

```text
configure terminal
ip route 10.20.10.0 255.255.255.0 Gi1/0/1 10.20.255.9
ip route 10.20.40.0 255.255.255.0 Gi1/0/2 10.20.255.5
end
show ip route static
            
```

**You should see:** Two `S` lines.

- [ ] Step 7 done, and my result is the same

### Step 8 - R2: Routes on R2

On **R2**, tab CLI:

```text
configure terminal
ip route 10.20.10.0 255.255.255.0 Gi1/0/1 10.20.255.1
ip route 10.20.50.0 255.255.255.0 Gi1/0/3 10.20.255.6
end
show ip route static
            
```

**You should see:** Two `S` lines.

- [ ] Step 8 done, and my result is the same

### Step 9 - PC1: Now it works

On **PC1**, Command Prompt:

```text
ping 10.20.50.80
tracert 10.20.50.80
```

**You should see:** 4 of 4, the first one can be lost. `tracert`: 10.20.10.1, 10.20.255.10, 10.20.50.80.

- [ ] Step 9 done, and my result is the same

### Step 10 - R1: Extended ping

On **R1**, tab CLI. Type `ping` and press Enter. Then answer the questions:

| Question | Your answer |
|---|---|
| `Protocol [ip]` | only Enter |
| `Target IP address` | `10.20.50.80` |
| `Repeat count [5]` | only Enter |
| `Datagram size [100]` | only Enter |
| `Timeout in seconds [2]` | only Enter |
| `Extended commands [n]` | `y` |
| `Source address or interface` | `GigabitEthernet1/0/10` |

Press Enter at all other questions.

**You should see:** 4 or 5 of 5. The source is the address of port 10: 10.20.10.1.

- [ ] Step 10 done, and my result is the same

### Step 11 - R1: Host route and default route

On **R1**, tab CLI:

```text
configure terminal
ip route 10.20.50.90 255.255.255.255 Gi1/0/2 10.20.255.2
ip route 0.0.0.0 0.0.0.0 Gi1/0/3 10.20.255.10
end
show ip route static
            
show ip route | include Gateway
            
```

**You should see:** The host route `10.20.50.90/32` and the default route `S* 0.0.0.0/0`. The gateway of last resort is 10.20.255.10.

- [ ] Step 11 done, and my result is the same

### Step 12 - R1: IPv6 on R1

On **R1**, tab CLI:

```text
configure terminal
ipv6 unicast-routing
interface Gi1/0/3
ipv6 address 2001:db8:20:ff13::1/64
ipv6 address fe80::1 link-local
interface Gi1/0/10
ipv6 address 2001:db8:20:10::1/64
ipv6 address fe80::1 link-local
exit
ipv6 route 2001:db8:20:50::/64 Gi1/0/3 fe80::3
ipv6 route ::/0 Gi1/0/3 fe80::3
end
```

- [ ] Step 12 done

### Step 13 - R3: IPv6 on R3

On **R3**, tab CLI:

```text
configure terminal
ipv6 unicast-routing
interface Gi1/0/1
ipv6 address 2001:db8:20:ff13::3/64
ipv6 address fe80::3 link-local
interface Gi1/0/10
ipv6 address 2001:db8:20:50::1/64
ipv6 address fe80::3 link-local
exit
ipv6 route 2001:db8:20:10::/64 Gi1/0/1 fe80::1
end
```

- [ ] Step 13 done

### Step 14 - R1: Look at IPv6

On **R1**, tab CLI:

```text
show ipv6 route static
            
show ipv6 route
            
```

**You should see:** Two static IPv6 routes, both over FE80::3.

- [ ] Step 14 done, and my result is the same

### Step 15 - R1: Test IPv6

On **R1**, tab CLI:

```text
ping 2001:db8:20:50::1
```

**You should see:** The first two pings can be lost. Then it works.

- [ ] Step 15 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Add IPv6 to R2, with both links and the LAN.
   <details><summary>Hint</summary>2001:db8:20:40::/64</details>

2. Delete one route on R3, and ping again.
   <details><summary>Hint</summary>What does PC1 see? What does R1 see?</details>

---

Previous: [Episode 22](../../season-3-ip-routing/ep22-routing-table/README.md) | [All labs](../../README.md) | Next: [Episode 24](../../season-3-ip-routing/ep24-floating-routes-and-faults/README.md)

<sub>Every command was tested in Packet Tracer 9.2.0. Some steps were corrected after the test, and the new order was not run again as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

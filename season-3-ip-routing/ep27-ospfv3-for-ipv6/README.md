# Episode 27: OSPFv3 for IPv6

**Season 3: IP routing** | Level: Hard | 14 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 3.3: Configure single-area OSPFv3 for IPv6: adjacencies, P2P, DR/BDR, router ID

## What you learn

- Run OSPFv3 beside OSPFv2
- Read IPv6 neighbors and routes
- Find a network that nobody announces

## Layout

![Layout of the lab, Episode 27](layout.svg)

> fe80::1 is R1, fe80::2 is R2, fe80::3 is R3.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep27-start.pkt](ep27-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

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

| Device | Address | Prefix | Gateway |
|---|---|---|---|
| **PC1** | 2001:db8:20:10::11 | /64 | fe80::1 |
| **PC2** | 2001:db8:20:40::11 | /64 | fe80::2 |
| **SRV1** | 2001:db8:20:50::80 | /64 | fe80::3 |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| R1 | Gi1/0/2 | 10.20.255.1/30 |
| R1 | Gi1/0/3 | 10.20.255.9/30 |
| R1 | Gi1/0/10 | 10.20.10.1/24 |
| R1 | Gi1/0/2 | 2001:db8:20:ff12::1/64 |
| R1 | Gi1/0/3 | 2001:db8:20:ff13::1/64 |
| R1 | Gi1/0/10 | 2001:db8:20:10::1/64 |
| R2 | Gi1/0/1 | 10.20.255.2/30 |
| R2 | Gi1/0/3 | 10.20.255.5/30 |
| R2 | Gi1/0/10 | 10.20.40.1/24 |
| R2 | Gi1/0/1 | 2001:db8:20:ff12::2/64 |
| R2 | Gi1/0/3 | 2001:db8:20:ff23::2/64 |
| R2 | Gi1/0/10 | 2001:db8:20:40::1/64 |
| R3 | Gi1/0/1 | 10.20.255.10/30 |
| R3 | Gi1/0/2 | 10.20.255.6/30 |
| R3 | Gi1/0/10 | 10.20.50.1/24 |
| R3 | Gi1/0/1 | 2001:db8:20:ff13::3/64 |
| R3 | Gi1/0/2 | 2001:db8:20:ff23::3/64 |
| R3 | Gi1/0/10 | 2001:db8:20:50::1/64 |

</details>

### Good to know

- The port number is the number of the neighbor: R1 uses port 2 to reach R2, and port 3 to reach R3. Port 10 is always the local network.
- R1, R2 and R3 are switches of the type C9200L. With `ip routing` and `no switchport`, they work as routers.
- fe80::1 is always R1, fe80::2 is R2, and fe80::3 is R3.
- `router ospfv3` does not exist here. We use `ipv6 router ospf 1`.
- The ping to a link-local address (fe80::2) does not work in Packet Tracer. Ping the global address.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP27.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - R1: Prepare R1 with IPv6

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
exit
router ospf 1
router-id 1.1.1.1
network 10.20.255.1 0.0.0.0 area 0
network 10.20.255.9 0.0.0.0 area 0
network 10.20.10.1 0.0.0.0 area 0
exit
interface Gi1/0/2
ip ospf network point-to-point
exit
interface Gi1/0/3
ip ospf network point-to-point
exit
ipv6 unicast-routing
interface Gi1/0/2
ipv6 address 2001:db8:20:ff12::1/64
ipv6 address fe80::1 link-local
exit
interface Gi1/0/3
ipv6 address 2001:db8:20:ff13::1/64
ipv6 address fe80::1 link-local
exit
interface Gi1/0/10
ipv6 address 2001:db8:20:10::1/64
ipv6 address fe80::1 link-local
end
```

- [ ] Step 1 done

### Step 2 - R2: Prepare R2 with IPv6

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
exit
router ospf 1
router-id 2.2.2.2
network 10.20.255.2 0.0.0.0 area 0
network 10.20.255.5 0.0.0.0 area 0
network 10.20.40.1 0.0.0.0 area 0
exit
interface Gi1/0/1
ip ospf network point-to-point
exit
interface Gi1/0/3
ip ospf network point-to-point
exit
ipv6 unicast-routing
interface Gi1/0/1
ipv6 address 2001:db8:20:ff12::2/64
ipv6 address fe80::2 link-local
exit
interface Gi1/0/3
ipv6 address 2001:db8:20:ff23::2/64
ipv6 address fe80::2 link-local
exit
interface Gi1/0/10
ipv6 address 2001:db8:20:40::1/64
ipv6 address fe80::2 link-local
end
```

- [ ] Step 2 done

### Step 3 - R3: Prepare R3 with IPv6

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
exit
router ospf 1
router-id 3.3.3.3
network 10.20.255.10 0.0.0.0 area 0
network 10.20.255.6 0.0.0.0 area 0
network 10.20.50.1 0.0.0.0 area 0
exit
interface Gi1/0/1
ip ospf network point-to-point
exit
interface Gi1/0/2
ip ospf network point-to-point
exit
ipv6 unicast-routing
interface Gi1/0/1
ipv6 address 2001:db8:20:ff13::3/64
ipv6 address fe80::3 link-local
exit
interface Gi1/0/2
ipv6 address 2001:db8:20:ff23::3/64
ipv6 address fe80::3 link-local
exit
interface Gi1/0/10
ipv6 address 2001:db8:20:50::1/64
ipv6 address fe80::3 link-local
end
```

- [ ] Step 3 done

### Step 4 - By hand: Wait

Wait 10 seconds.

- [ ] Step 4 done

### Step 5 - R1: Ping the neighbor

On **R1**, tab CLI:

```text
ping 2001:db8:20:ff12::2
```

**You should see:** 4 or 5 of 5.

- [ ] Step 5 done, and my result is the same

### Step 6 - R1: OSPFv3 on R1

On **R1**, tab CLI:

```text
configure terminal
ipv6 router ospf 1
router-id 1.1.1.1
exit
interface Gi1/0/2
ipv6 ospf 1 area 0
ipv6 ospf network point-to-point
exit
interface Gi1/0/3
ipv6 ospf 1 area 0
ipv6 ospf network point-to-point
exit
interface Gi1/0/10
ipv6 ospf 1 area 0
exit
ipv6 router ospf 1
passive-interface Gi1/0/10
end
```

- [ ] Step 6 done

### Step 7 - R2: OSPFv3 on R2

On **R2**, tab CLI:

```text
configure terminal
ipv6 router ospf 1
router-id 2.2.2.2
exit
interface Gi1/0/1
ipv6 ospf 1 area 0
ipv6 ospf network point-to-point
exit
interface Gi1/0/3
ipv6 ospf 1 area 0
ipv6 ospf network point-to-point
exit
interface Gi1/0/10
ipv6 ospf 1 area 0
end
```

- [ ] Step 7 done

### Step 8 - R3: OSPFv3 on R3. Fault: the LAN port is forgotten

On **R3**, tab CLI:

```text
configure terminal
ipv6 router ospf 1
router-id 3.3.3.3
exit
interface Gi1/0/1
ipv6 ospf 1 area 0
ipv6 ospf network point-to-point
exit
interface Gi1/0/2
ipv6 ospf 1 area 0
ipv6 ospf network point-to-point
end
show ipv6 ospf interface brief
            
show ipv6 ospf interface
            
```

**You should see:** R3 shows only Gi1/0/1 and Gi1/0/2. The LAN port 10 is missing. This is the fault.

- [ ] Step 8 done, and my result is the same

### Step 9 - By hand: Wait

Wait 60 seconds.

- [ ] Step 9 done

### Step 10 - R1: Look at it: one network is missing

On **R1**, tab CLI:

```text
show ipv6 ospf neighbor
            
show ipv6 route ospf
            
```

**You should see:** Both neighbors are `FULL`, but the network 2001:DB8:20:50::/64 is not in the table.

- [ ] Step 10 done, and my result is the same

### Step 11 - R3: Repair it

On **R3**, tab CLI:

```text
configure terminal
interface Gi1/0/10
ipv6 ospf 1 area 0
end
```

- [ ] Step 11 done

### Step 12 - By hand: Wait

Wait 15 seconds.

- [ ] Step 12 done

### Step 13 - R1: Now all networks are here

On **R1**, tab CLI:

```text
show ipv6 route ospf
            
```

**You should see:** 2001:DB8:20:50::/64 is there, over FE80::3.

- [ ] Step 13 done, and my result is the same

### Step 14 - PC1: Test

On **PC1**, Command Prompt:

```text
ping 2001:db8:20:50::80
tracert 2001:db8:20:50::80
```

**You should see:** The first two pings can be lost. `tracert` shows 3 lines: R1, R3 and the server.

- [ ] Step 14 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Add a second IPv6 network on port 10 of R3.
   <details><summary>Hint</summary>Do you need a new OSPF line?</details>

2. Compare the two databases.
   <details><summary>Hint</summary>show ip ospf database and show ipv6 ospf database</details>

---

Previous: [Episode 26](../../season-3-ip-routing/ep26-configure-ospfv2/README.md) | [All labs](../../README.md) | Next: [Episode 28](../../season-3-ip-routing/ep28-ospf-problems/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

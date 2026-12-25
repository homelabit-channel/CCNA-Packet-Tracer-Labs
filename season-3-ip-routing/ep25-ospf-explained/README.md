# Episode 25: OSPF explained

**Season 3: IP routing** | Level: Medium | 12 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 3.3.a: Single-area OSPFv2: neighbor adjacencies

## What you learn

- Bring up the first OSPF neighbor
- Read the neighbor table and the database
- Change the cost, and see the way change

## Layout

![Layout of the lab, Episode 25](layout.svg)

> First R1 and R2. Then R3 joins.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep25-start.pkt](ep25-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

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

</details>

### Good to know

- The port number is the number of the neighbor: R1 uses port 2 to reach R2, and port 3 to reach R3. Port 10 is always the local network.
- R1, R2 and R3 are switches of the type C9200L. With `ip routing` and `no switchport`, they work as routers.
- `ip ospf 1 area 0` on an interface does not exist on this switch in Packet Tracer. So we use the `network` lines.
- The column `Nbrs F/C` always shows `0/0` in Packet Tracer, also with neighbors. Do not use it.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP25.pkt`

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

### Step 4 - R2: OSPF on R2

On **R2**, tab CLI:

```text
configure terminal
router ospf 1
router-id 2.2.2.2
network 10.20.255.2 0.0.0.0 area 0
network 10.20.40.1 0.0.0.0 area 0
end
```

- [ ] Step 4 done

### Step 5 - R1: OSPF on R1: the first neighbor

On **R1**, tab CLI:

```text
configure terminal
router ospf 1
router-id 1.1.1.1
network 10.20.255.1 0.0.0.0 area 0
end
```

- [ ] Step 5 done

### Step 6 - By hand: Wait

Wait 60 seconds. R1 prints a message: `from LOADING to FULL, Loading Done`.

- [ ] Step 6 done

### Step 7 - R1: Neighbor, database, route

On **R1**, tab CLI:

```text
show ip ospf neighbor
            
configure terminal
router ospf 1
network 10.20.10.1 0.0.0.0 area 0
end
show ip ospf database
            
show ip route ospf
            
```

**You should see:** 

* The neighbor 2.2.2.2 is `FULL`. The database has two router entries and one network entry.
* The route to 10.20.40.0/24 comes over 10.20.255.2.

- [ ] Step 7 done, and my result is the same

### Step 8 - R3: R3 joins

On **R3**, tab CLI:

```text
configure terminal
router ospf 1
router-id 3.3.3.3
network 10.20.255.10 0.0.0.0 area 0
network 10.20.255.6 0.0.0.0 area 0
network 10.20.50.1 0.0.0.0 area 0
end
```

- [ ] Step 8 done

### Step 9 - R1: R1 to R3

On **R1**, tab CLI:

```text
configure terminal
router ospf 1
network 10.20.255.9 0.0.0.0 area 0
end
```

- [ ] Step 9 done

### Step 10 - R2: R2 to R3

On **R2**, tab CLI:

```text
configure terminal
router ospf 1
network 10.20.255.5 0.0.0.0 area 0
end
```

- [ ] Step 10 done

### Step 11 - By hand: Wait

Wait 60 seconds.

- [ ] Step 11 done

### Step 12 - R1: Change the cost, and see the way

On **R1**, tab CLI:

```text
show ip ospf neighbor
            
show ip ospf interface brief
            
show ip route 10.20.50.0
            
configure terminal
interface Gi1/0/3
ip ospf cost 50
end
show ip ospf interface brief
            
show ip route 10.20.50.0
            
configure terminal
interface Gi1/0/3
no ip ospf cost
end
show ip route 10.20.50.0
            
```

**You should see:** 

* Cost 1: the way to 10.20.50.0/24 is 10.20.255.10 (R3), metric 2.
* Cost 50: the way changes to 10.20.255.2 (R2), metric 3.
* Without the cost line, the first way is back after some seconds.

- [ ] Step 12 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Calculate the cost from R2 to 10.20.10.0/24.
   <details><summary>Hint</summary>Both ways, with the formula</details>

2. Pull the cable between R1 and R2.
   <details><summary>Hint</summary>What happens in the log, and when?</details>

---

Previous: [Episode 24](../../season-3-ip-routing/ep24-floating-routes-and-faults/README.md) | [All labs](../../README.md) | Next: [Episode 26](../../season-3-ip-routing/ep26-configure-ospfv2/README.md)

<sub>Every command was tested in Packet Tracer 9.2.0. Some steps were corrected after the test, and the new order was not run again as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

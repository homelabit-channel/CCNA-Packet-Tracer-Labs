# Episode 26: Configure OSPFv2

**Season 3: IP routing** | Level: Hard | 22 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 3.3.b, c, d: Point-to-point and broadcast networks (DR/BDR), router ID

## What you learn

- Configure OSPF on three routers
- Decide who is the DR
- Use point-to-point links and passive ports
- Measure how fast OSPF finds another way

## Layout

![Layout of the lab, Episode 26](layout.svg)

> Router ID: 1.1.1.1, 2.2.2.2 and 3.3.3.3.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep26-start.pkt](ep26-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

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
- A new DR election needs the port off and on. A higher priority alone changes nothing.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP26.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - R1: R1: OSPF with network lines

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
network 10.20.255.0 0.0.0.3 area 0
network 10.20.255.8 0.0.0.3 area 0
network 10.20.10.0 0.0.0.255 area 0
end
```

- [ ] Step 1 done

### Step 2 - R2: R2: OSPF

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
end
```

- [ ] Step 2 done

### Step 3 - R3: R3: OSPF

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
end
```

- [ ] Step 3 done

### Step 4 - By hand: Wait

Wait 60 seconds.

- [ ] Step 4 done

### Step 5 - R1: The neighbors

On **R1**, tab CLI:

```text
show ip ospf neighbor
            
```

**You should see:** R1 sees 2.2.2.2 and 3.3.3.3, both `FULL`.

- [ ] Step 5 done, and my result is the same

### Step 6 - R1: DR: raise the priority

On **R1**, tab CLI:

```text
configure terminal
interface Gi1/0/2
ip ospf priority 100
end
```

- [ ] Step 6 done

### Step 7 - R1: A new election: port off on R1

On **R1**, tab CLI:

```text
configure terminal
interface Gi1/0/2
shutdown
end
```

- [ ] Step 7 done

### Step 8 - R2: Port off on R2

On **R2**, tab CLI:

```text
configure terminal
interface Gi1/0/1
shutdown
end
```

- [ ] Step 8 done

### Step 9 - R1: Port on again on R1

On **R1**, tab CLI:

```text
configure terminal
interface Gi1/0/2
no shutdown
end
```

- [ ] Step 9 done

### Step 10 - R2: Port on again on R2

On **R2**, tab CLI:

```text
configure terminal
interface Gi1/0/1
no shutdown
end
```

- [ ] Step 10 done

### Step 11 - By hand: Wait

Wait 60 seconds.

- [ ] Step 11 done

### Step 12 - R1: Who is the DR? Then point-to-point on R1

On **R1**, tab CLI:

```text
show ip ospf interface brief
            
show ip ospf neighbor
            
configure terminal
interface Gi1/0/2
ip ospf network point-to-point
interface Gi1/0/3
ip ospf network point-to-point
end
```

**You should see:** R1 is now DR on Gi1/0/2, because its priority is 100. On Gi1/0/3 there was no new election, so nothing changed there.

- [ ] Step 12 done, and my result is the same

### Step 13 - R2: Point-to-point on R2

On **R2**, tab CLI:

```text
configure terminal
interface Gi1/0/1
ip ospf network point-to-point
interface Gi1/0/3
ip ospf network point-to-point
end
```

- [ ] Step 13 done

### Step 14 - R3: Point-to-point on R3

On **R3**, tab CLI:

```text
configure terminal
interface Gi1/0/1
ip ospf network point-to-point
interface Gi1/0/2
ip ospf network point-to-point
end
```

- [ ] Step 14 done

### Step 15 - By hand: Wait

Wait 60 seconds.

- [ ] Step 15 done

### Step 16 - R1: Passive interface

On **R1**, tab CLI:

```text
show ip ospf neighbor
            
configure terminal
router ospf 1
passive-interface Gi1/0/10
passive-interface default
no passive-interface Gi1/0/2
no passive-interface Gi1/0/3
end
show ip protocols
            
show ip route 10.20.50.0
            
```

**You should see:** 

* The state is `FULL/  -`: no DR and no BDR on a point-to-point link.
* The way to 10.20.50.0 is 10.20.255.10, metric 2.

- [ ] Step 16 done, and my result is the same

### Step 17 - PC1: Start this ping, and let it run

On **PC1**, Command Prompt:

```text
ping -t 10.20.50.80
```

**You should see:** Replies, one after the other.

- [ ] Step 17 done, and my result is the same

### Step 18 - R1: Break the direct way

On **R1**, tab CLI:

```text
configure terminal
interface Gi1/0/3
shutdown
end
```

- [ ] Step 18 done

### Step 19 - By hand: Wait

Wait 20 seconds.

- [ ] Step 19 done

### Step 20 - R1: The new way

On **R1**, tab CLI:

```text
show ip route 10.20.50.0
            
show ip route ospf
            
```

**You should see:** The new way is 10.20.255.2, metric 3.

- [ ] Step 20 done, and my result is the same

### Step 21 - By hand: Count the lost pings

On PC1, stop the ping with Ctrl+C. Read the number of lost pings.

**You should see:** In our test, one ping was lost at the change, and one at the very start.

- [ ] Step 21 done, and my result is the same

### Step 22 - R1: Bring it back

On **R1**, tab CLI:

```text
configure terminal
interface Gi1/0/3
no shutdown
end
```

**You should see:** After about 45 seconds, the direct way is back with metric 2.

- [ ] Step 22 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Give each router a loopback, and put it into OSPF.
   <details><summary>Hint</summary>R1: 10.20.254.1/32, and so on</details>

2. Connect all three to one switch: who is DR?
   <details><summary>Hint</summary>Which state is between the DROTHERs?</details>

---

Previous: [Episode 25](../../season-3-ip-routing/ep25-ospf-explained/README.md) | [All labs](../../README.md) | Next: [Episode 27](../../season-3-ip-routing/ep27-ospfv3-for-ipv6/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

# Episode 28: OSPF problems

**Season 3: IP routing** | Level: Hard | 27 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topics 3.3.a and 2.4: OSPF adjacencies, troubleshooting with show commands

## What you learn

- Compare both sides of an OSPF link
- Find five faults: area, timers, access list, passive port, network type
- Send a default route with OSPF

## Layout

![Layout of the lab, Episode 28](layout.svg)

> All faults are between R1 and R2.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep28-start.pkt](ep28-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **R1** | C9200L-24T-4G |
| **R2** | C9200L-24T-4G |
| **R3** | C9200L-24T-4G |
| **R4** | 4331 |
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
| R3 | Gi1/0/20 | R4 | Gi0/0/0 |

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
| R3 | Gi1/0/20 | 203.0.113.2/24 |
| R4 | Gi0/0/0 | 203.0.113.1/24 |
| R4 | Loopback9 | 9.9.9.9/32 |

</details>

### Good to know

- The port number is the number of the neighbor: R1 uses port 2 to reach R2, and port 3 to reach R3. Port 10 is always the local network.
- R1, R2 and R3 are switches of the type C9200L. With `ip routing` and `no switchport`, they work as routers.
- The column `Nbrs F/C` always shows `0/0` in Packet Tracer, also with neighbors. Do not use it.
- The video shows one more fault, a different MTU. Packet Tracer does not check the MTU, so it is not in this lab.
- The dead time is 40 seconds. If you look too early, you still see the old state.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP28.pkt`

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
end
```

- [ ] Step 2 done

### Step 3 - R3: Prepare R3 with the default route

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
interface Gi1/0/20
no switchport
ip address 203.0.113.2 255.255.255.0
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 Gi1/0/20 203.0.113.1
router ospf 1
default-information originate
end
```

- [ ] Step 3 done

### Step 4 - R4: The provider

On **R4**, tab CLI:

```text
enable
configure terminal
hostname R4
no ip domain lookup
line console 0
logging synchronous
exec-timeout 0 0
exit
interface Gi0/0/0
ip address 203.0.113.1 255.255.255.0
no shutdown
exit
interface Loopback9
ip address 9.9.9.9 255.255.255.255
exit
ip route 10.20.0.0 255.255.0.0 203.0.113.2
end
```

- [ ] Step 4 done

### Step 5 - By hand: Wait

Wait 60 seconds.

- [ ] Step 5 done

### Step 6 - R1: The good state

On **R1**, tab CLI:

```text
show ip route ospf
            
show ip route | include Gateway
            
show ip ospf neighbor
            
show ip ospf interface brief
            
show ip ospf interface Gi1/0/2
            
show ip protocols
            
```

**You should see:** Two neighbors in the state `FULL`. The default route comes as `O*E2`.

- [ ] Step 6 done, and my result is the same

### Step 7 - PC1: The internet works

On **PC1**, Command Prompt:

```text
ping 9.9.9.9
```

**You should see:** 4 of 4, the first one can be lost.

- [ ] Step 7 done, and my result is the same

### Step 8 - R2: Fault 1: wrong area

On **R2**, tab CLI:

```text
configure terminal
router ospf 1
no network 10.20.255.2 0.0.0.0 area 0
network 10.20.255.2 0.0.0.0 area 1
end
show ip ospf interface brief
            
show ip ospf interface Gi1/0/1
            
```

**You should see:** Gi1/0/1 is in area 1 now.

- [ ] Step 8 done, and my result is the same

### Step 9 - By hand: Wait

Wait 45 seconds.

- [ ] Step 9 done

### Step 10 - R1: What does R1 see?

On **R1**, tab CLI:

```text
show ip ospf neighbor
            
show logging | include OSPF
            
```

**You should see:** The neighbor 2.2.2.2 is gone. The log says `Neighbor Down: Dead timer expired`.

- [ ] Step 10 done, and my result is the same

### Step 11 - R2: Repair it

On **R2**, tab CLI:

```text
configure terminal
router ospf 1
no network 10.20.255.2 0.0.0.0 area 1
network 10.20.255.2 0.0.0.0 area 0
end
```

- [ ] Step 11 done

### Step 12 - By hand: Wait

Wait 45 seconds.

- [ ] Step 12 done

### Step 13 - R1: Fault 2: other timers

On **R1**, tab CLI:

```text
configure terminal
interface Gi1/0/2
ip ospf hello-interval 5
end
show ip ospf interface Gi1/0/2
            
```

**You should see:** Hello 5.

- [ ] Step 13 done, and my result is the same

### Step 14 - By hand: Wait

Wait 60 seconds.

- [ ] Step 14 done

### Step 15 - R2: Compare

On **R2**, tab CLI:

```text
show ip ospf interface Gi1/0/1
            
show ip ospf neighbor
            
```

**You should see:** Hello 10. The timers are different, so R1 is not in the list any more.

- [ ] Step 15 done, and my result is the same

### Step 16 - R1: Repair it

On **R1**, tab CLI:

```text
configure terminal
interface Gi1/0/2
no ip ospf hello-interval
end
```

- [ ] Step 16 done

### Step 17 - By hand: Wait

Wait 45 seconds.

- [ ] Step 17 done

### Step 18 - R2: Fault 3: an access list blocks OSPF

On **R2**, tab CLI:

```text
configure terminal
ip access-list standard BLOCK-ALL
deny any
exit
interface Gi1/0/1
ip access-group BLOCK-ALL in
end
show access-lists
            
```

**You should see:** The list BLOCK-ALL denies everything.

- [ ] Step 18 done, and my result is the same

### Step 19 - By hand: Wait

Wait 60 seconds.

- [ ] Step 19 done

### Step 20 - R1: What does R1 see?

On **R1**, tab CLI:

```text
show ip ospf neighbor
            
```

**You should see:** R2 is in the state `INIT`: R1 hears R2, but R2 does not hear R1.

- [ ] Step 20 done, and my result is the same

### Step 21 - R2: Repair it

On **R2**, tab CLI:

```text
configure terminal
interface Gi1/0/1
no ip access-group BLOCK-ALL in
exit
no ip access-list standard BLOCK-ALL
end
```

- [ ] Step 21 done

### Step 22 - By hand: Wait

Wait 45 seconds.

- [ ] Step 22 done

### Step 23 - R1: Fault 4: passive on the wrong port, and the repair

On **R1**, tab CLI:

```text
configure terminal
router ospf 1
passive-interface Gi1/0/2
end
show ip ospf interface Gi1/0/2
            
show ip ospf neighbor
            
configure terminal
router ospf 1
no passive-interface Gi1/0/2
end
```

**You should see:** `No Hellos (Passive interface)`. The neighbor R2 is gone at once.

- [ ] Step 23 done, and my result is the same

### Step 24 - R2: Fault 5: another network type

On **R2**, tab CLI:

```text
configure terminal
interface Gi1/0/1
no ip ospf network point-to-point
end
show ip ospf interface brief
            
```

**You should see:** The link type is no longer point-to-point.

- [ ] Step 24 done, and my result is the same

### Step 25 - By hand: Wait

Wait 60 seconds.

- [ ] Step 25 done

### Step 26 - R1: What does R1 see?

On **R1**, tab CLI:

```text
show ip ospf neighbor
            
show ip ospf interface brief
            
show ip route ospf
            
```

**You should see:** R2 is stuck in `EXSTART`. The way to 10.20.40.0 goes over R3 now, metric 3.

- [ ] Step 26 done, and my result is the same

### Step 27 - R2: Repair it

On **R2**, tab CLI:

```text
configure terminal
interface Gi1/0/1
ip ospf network point-to-point
end
```

**You should see:** After about 50 seconds, both neighbors are `FULL` again.

- [ ] Step 27 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Let a friend make one of the five faults.
   <details><summary>Hint</summary>Three commands, five minutes</details>

2. Pull the cable to the provider.
   <details><summary>Hint</summary>What happens on R1 with O*E2?</details>

---

Previous: [Episode 27](../../season-3-ip-routing/ep27-ospfv3-for-ipv6/README.md) | [All labs](../../README.md) | Next: [Episode 29](../../season-3-ip-routing/ep29-hsrp-and-vrrp/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

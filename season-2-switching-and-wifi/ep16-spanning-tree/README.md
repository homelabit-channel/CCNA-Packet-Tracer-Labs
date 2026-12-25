# Episode 16: Spanning Tree

**Season 2: Switching and Wi-Fi** | Level: Medium | 17 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 2.5.a, 2.5.b: Rapid PVST+: root bridge, root port, port roles and states

## What you learn

- Find the root bridge and the blocked port
- Choose the root by yourself
- Pull a cable, and watch the network heal

## Layout

![Layout of the lab, Episode 16](layout.svg)

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep16-start.pkt](ep16-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | C9200L-24T-4G |
| **SW2** | C9200L-24T-4G |
| **SW3** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC5** | PC-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/23 | SW2 | Gi1/0/23 |
| SW2 | Gi1/0/22 | SW3 | Gi1/0/22 |
| SW1 | Gi1/0/24 | SW3 | Gi1/0/24 |
| SW1 | Gi1/0/1 | PC5 | Fa0 |
| SW3 | Gi1/0/1 | PC1 | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | - |
| **PC5** | 10.20.10.15 | 255.255.255.0 | - |

### Good to know

- The C9200L uses Rapid PVST+ from the start: `protocol rstp`.
- After step 8, Packet Tracer can show one blocked port on the new root. A root bridge should have only designated ports. Do not learn from this picture. Look at the final step.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP16.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare SW1

On **SW1**, tab CLI:

```text
enable
configure terminal
hostname SW1
no ip domain lookup
line console 0
logging synchronous
exec-timeout 0 0
exit
vlan 10
name Staff
exit
vlan 20
name Guests
exit
vlan 30
name Voice
exit
vlan 99
name Mgmt
exit
vlan 999
name Native-Unused
exit
interface Gi1/0/23
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,99
exit
interface Gi1/0/24
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,99
exit
interface Gi1/0/1
description PC5
switchport mode access
switchport access vlan 10
end
```

- [ ] Step 1 done

### Step 2 - SW2: Prepare SW2

On **SW2**, tab CLI:

```text
enable
configure terminal
hostname SW2
no ip domain lookup
line console 0
logging synchronous
exec-timeout 0 0
exit
vlan 10
name Staff
exit
vlan 20
name Guests
exit
vlan 30
name Voice
exit
vlan 99
name Mgmt
exit
vlan 999
name Native-Unused
exit
interface Gi1/0/23
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,99
exit
interface Gi1/0/22
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,99
end
```

- [ ] Step 2 done

### Step 3 - SW3: Prepare SW3

On **SW3**, tab CLI:

```text
enable
configure terminal
hostname SW3
no ip domain lookup
line console 0
logging synchronous
exec-timeout 0 0
exit
vlan 10
name Staff
exit
vlan 20
name Guests
exit
vlan 30
name Voice
exit
vlan 99
name Mgmt
exit
vlan 999
name Native-Unused
exit
interface Gi1/0/24
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,99
exit
interface Gi1/0/22
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,99
exit
interface Gi1/0/1
description PC1
switchport mode access
switchport access vlan 10
end
```

- [ ] Step 3 done

### Step 4 - By hand: Wait

Wait one minute, until the link lights are green.

- [ ] Step 4 done

### Step 5 - SW1: Who is the root? (SW1)

On **SW1**, tab CLI:

```text
show spanning-tree vlan 10
            
```

**You should see:** The priority is 32778 on all switches (32768 + VLAN 10).

- [ ] Step 5 done, and my result is the same

### Step 6 - SW2: Who is the root? (SW2)

On **SW2**, tab CLI:

```text
show spanning-tree vlan 10
            
```

**You should see:** One switch says `This bridge is the root`: the one with the lowest MAC address. In your lab it can be another one than in the video.

- [ ] Step 6 done, and my result is the same

### Step 7 - SW3: Who is the root? (SW3)

On **SW3**, tab CLI:

```text
show spanning-tree vlan 10
            
```

**You should see:** One port in the triangle is `Altn BLK`. This is the spare wheel.

- [ ] Step 7 done, and my result is the same

### Step 8 - SW1: Make SW1 the root

On **SW1**, tab CLI:

```text
configure terminal
spanning-tree vlan 10,20,30,99 root primary
end
show spanning-tree vlan 10
            
```

**You should see:** SW1 has the priority 24586 and is the root.

- [ ] Step 8 done, and my result is the same

### Step 9 - SW2: Make SW2 the second one

On **SW2**, tab CLI:

```text
configure terminal
spanning-tree vlan 10,20,30,99 root secondary
end
show spanning-tree vlan 10
            
```

**You should see:** SW2 has the priority 28682.

- [ ] Step 9 done, and my result is the same

### Step 10 - SW3: Before the cable is pulled

On **SW3**, tab CLI:

```text
show spanning-tree vlan 10
            
```

- [ ] Step 10 done

### Step 11 - PC1: Start this ping, and let it run

On **PC1**, Command Prompt:

```text
ping -t 10.20.10.15
```

**You should see:** Replies, one after the other.

- [ ] Step 11 done, and my result is the same

### Step 12 - SW1: Pull the cable SW1 to SW3

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/24
shutdown
end
```

- [ ] Step 12 done

### Step 13 - SW3: After the cable is pulled (count the lost pings, then Ctrl+C on PC1)

On **SW3**, tab CLI:

```text
show spanning-tree vlan 10
            
```

**You should see:** The blocked port of SW3 is now `Root FWD`. In our test, no ping was lost, or only one.

- [ ] Step 13 done, and my result is the same

### Step 14 - SW1: Connect it again, and set the priority by hand on SW1

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/24
no shutdown
exit
spanning-tree vlan 10,20,30,99 priority 4096
end
show spanning-tree vlan 10
            
```

**You should see:** The priority is 4106 (4096 + VLAN 10).

- [ ] Step 14 done, and my result is the same

### Step 15 - SW2: Set the priority by hand on SW2

On **SW2**, tab CLI:

```text
configure terminal
spanning-tree vlan 10,20,30,99 priority 8192
end
```

- [ ] Step 15 done

### Step 16 - By hand: Wait

Wait 50 seconds.

- [ ] Step 16 done

### Step 17 - SW3: The final picture

On **SW3**, tab CLI:

```text
show spanning-tree vlan 10
            
```

**You should see:** Root port: Gi1/0/24. Blocked: Gi1/0/22 (`Altn BLK`). The root has the priority 4106, and this is SW1.

- [ ] Step 17 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Calculate first: which port blocks in VLAN 20? Then check it.
   <details><summary>Hint</summary>show spanning-tree vlan 20</details>

2. Make SW2 the root for VLAN 20 only.
   <details><summary>Hint</summary>What changes, and what stays?</details>

---

Previous: [Episode 15](../../season-2-switching-and-wifi/ep15-inter-vlan-routing/README.md) | [All labs](../../README.md) | Next: [Episode 17](../../season-2-switching-and-wifi/ep17-rapid-pvst-and-guards/README.md)

<sub>Every command was tested in Packet Tracer 9.2.0. Some steps were corrected after the test, and the new order was not run again as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

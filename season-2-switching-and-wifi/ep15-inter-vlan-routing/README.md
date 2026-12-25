# Episode 15: Inter-VLAN routing

**Season 2: Switching and Wi-Fi** | Level: Medium | 14 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topics 2.1.a and 2.1.d: Layer 2 and Layer 3 interfaces, switch virtual interfaces (SVI)

## What you learn

- Route between VLANs with a router on a stick
- Do the same with SVIs on a layer 3 switch
- Find three typical faults: no ip routing, SVI down, no gateway

## Layout

![Layout of the lab, Episode 15](layout.svg)

> Lab 1: R1 routes. Lab 2: SW1 routes alone.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep15-start.pkt](ep15-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **R1** | 4331 |
| **SW1** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC3** | PC-PT |

### Cables

| From | Port | To | Port | Remark |
|---|---|---|---|---|
| SW1 | Gi1/0/1 | PC1 | Fa0 | - |
| SW1 | Gi1/0/3 | PC3 | Fa0 | - |
| SW1 | Gi1/0/22 | R1 | Gi0/0/1 | - |
| SW1 | Gi1/0/24 | R1 | Gi0/0/0 | Later, in lab 3 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | 10.20.10.1 |
| **PC3** | 10.20.20.13 | 255.255.255.0 | 10.20.20.1 |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| R1 | Gi0/0/1.10 | 10.20.10.1/24 |
| R1 | Gi0/0/1.20 | 10.20.20.1/24 |
| SW1 | Vlan10 | 10.20.10.1/24 |
| SW1 | Vlan20 | 10.20.20.1/24 |
| R1 | Gi0/0/0 | 10.20.255.2/30 |
| SW1 | Gi1/0/24 | 10.20.255.1/30 |

</details>

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports (without the ones for later)
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP15.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare SW1 (switch only, no routing)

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
vlan 99
name Mgmt
exit
interface Gi1/0/1
description PC1
switchport mode access
switchport access vlan 10
exit
interface Gi1/0/3
description PC3
switchport mode access
switchport access vlan 20
exit
interface Gi1/0/22
switchport mode trunk
switchport trunk allowed vlan 10,20
end
```

- [ ] Step 1 done

### Step 2 - R1: Lab 1: router on a stick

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
interface Gi0/0/1
no shutdown
interface Gi0/0/1.10
encapsulation dot1q 10
ip address 10.20.10.1 255.255.255.0
interface Gi0/0/1.20
encapsulation dot1q 20
ip address 10.20.20.1 255.255.255.0
end
show ip interface brief
            
show ip route connected
            
```

**You should see:** Two connected networks: 10.20.10.0/24 and 10.20.20.0/24.

- [ ] Step 2 done, and my result is the same

### Step 3 - PC1: Test lab 1

On **PC1**, Command Prompt:

```text
ping 10.20.10.1
ping 10.20.20.13
tracert 10.20.20.13
```

**You should see:** 

* All pings work. The first ping to PC3 can be lost.
* `tracert` shows 2 lines: 10.20.10.1 and 10.20.20.13.

- [ ] Step 3 done, and my result is the same

### Step 4 - SW1: Lab 2: the switch routes, and R1 is cut off

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/22
shutdown
exit
ip routing
interface vlan 10
ip address 10.20.10.1 255.255.255.0
no shutdown
interface vlan 20
ip address 10.20.20.1 255.255.255.0
no shutdown
end
show ip interface brief | include Vlan
            
show ip route connected
            
```

**You should see:** Vlan10 and Vlan20 are up. The same two connected networks, now on the switch.

- [ ] Step 4 done, and my result is the same

### Step 5 - PC1: Test lab 2

On **PC1**, Command Prompt:

```text
ping 10.20.10.1
ping 10.20.20.1
ping 10.20.20.13
tracert 10.20.20.13
```

**You should see:** All pings work. The first ones can be lost.

- [ ] Step 5 done, and my result is the same

### Step 6 - By hand: A second cable for lab 3

Connect a second cable: R1 Gi0/0/0 to SW1 Gi1/0/24.

- [ ] Step 6 done

### Step 7 - R1: Lab 3: the other side

On **R1**, tab CLI:

```text
configure terminal
interface Gi0/0/0
ip address 10.20.255.2 255.255.255.252
no shutdown
end
```

- [ ] Step 7 done

### Step 8 - SW1: Lab 3: a routed port

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/24
no switchport
ip address 10.20.255.1 255.255.255.252
no shutdown
end
show interfaces status
            
show ip interface brief | include 10.20.255
            
configure terminal
interface Gi1/0/24
no ip address
switchport
end
```

**You should see:** Gi1/0/24 shows `routed` in the VLAN column.

- [ ] Step 8 done, and my result is the same

### Step 9 - SW1: Fault 1: ip routing is missing

On **SW1**, tab CLI:

```text
configure terminal
no ip routing
end
show ip route
            
```

**You should see:** `Default gateway is not set`. The routing table is gone.

- [ ] Step 9 done, and my result is the same

### Step 10 - PC1: See fault 1

On **PC1**, Command Prompt:

```text
ping 10.20.10.1
ping 10.20.20.13
```

**You should see:** The gateway answers, but PC3 does not: 0 of 4.

- [ ] Step 10 done, and my result is the same

### Step 11 - SW1: Repair it. Fault 2: the SVI is down

On **SW1**, tab CLI:

```text
configure terminal
ip routing
interface vlan 20
shutdown
end
show ip interface brief | include Vlan20
            
configure terminal
interface vlan 20
no shutdown
interface Gi1/0/3
shutdown
end
show ip interface brief | include Vlan20
            
configure terminal
interface Gi1/0/3
no shutdown
end
```

**You should see:** With `shutdown` on the SVI: `administratively down down`. With the only port of VLAN 20 closed: `up down`.

- [ ] Step 11 done, and my result is the same

### Step 12 - By hand: Fault 3: no gateway on the PC

On PC1: Desktop, IP Configuration. Delete the default gateway.

- [ ] Step 12 done

### Step 13 - PC1: See fault 3

On **PC1**, Command Prompt:

```text
ipconfig
ping 10.20.20.13
```

**You should see:** The gateway is 0.0.0.0. PC3: 0 of 4.

- [ ] Step 13 done, and my result is the same

### Step 14 - By hand: Repair it

Set the gateway of PC1 back to `10.20.10.1`. The ping to PC3 works again.

- [ ] Step 14 done

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Add a gateway for VLAN 30 and VLAN 99.
   <details><summary>Hint</summary>Which condition must be true for "up"?</details>

2. Draw the way of a ping, there and back.
   <details><summary>Hint</summary>Which MAC addresses are on each cable?</details>

---

Previous: [Episode 14](../../season-2-switching-and-wifi/ep14-edge-ports/README.md) | [All labs](../../README.md) | Next: [Episode 16](../../season-2-switching-and-wifi/ep16-spanning-tree/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

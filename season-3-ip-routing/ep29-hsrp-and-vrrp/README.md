# Episode 29: HSRP and VRRP

**Season 3: IP routing** | Level: Hard | 22 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 3.4: Interpret the operational status of first hop redundancy: HSRP and VRRP

## What you learn

- Give two switches one virtual gateway address with HSRP
- Let the reserve take over, and count the lost pings
- Follow the uplink with tracking
- Do the same with VRRP

## Layout

![Layout of the lab, Episode 29](layout.svg)

> The gateway of the PC is the virtual address: 10.20.10.1.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep29-start.pkt](ep29-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **R3** | C9200L-24T-4G |
| **SW1** | C9200L-24T-4G |
| **SW2** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **SRV1** | Server-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| R3 | Gi1/0/10 | SRV1 | Fa0 |
| R3 | Gi1/0/1 | SW1 | Gi1/0/24 |
| R3 | Gi1/0/2 | SW2 | Gi1/0/24 |
| SW1 | Gi1/0/23 | SW2 | Gi1/0/23 |
| SW2 | Gi1/0/1 | PC1 | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | 10.20.10.1 |
| **SRV1** | 10.20.50.80 | 255.255.255.0 | 10.20.50.1 |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Gi1/0/24 | 10.20.255.1/30 |
| SW1 | Vlan10 | 10.20.10.2/24 |
| SW2 | Gi1/0/24 | 10.20.255.5/30 |
| SW2 | Vlan10 | 10.20.10.3/24 |
| R3 | Gi1/0/1 | 10.20.255.2/30 |
| R3 | Gi1/0/2 | 10.20.255.6/30 |
| R3 | Gi1/0/10 | 10.20.50.1/24 |

</details>

### Good to know

- SW1, SW2 and R3 are switches of the type C9200L.
- The step for tracking is always 10 in Packet Tracer. You cannot choose another number.
- VRRP works only with the short form: `vrrp 10 ip` and `vrrp 10 priority`. Version 3 does not exist here.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP29.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare SW1 with HSRP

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
ip routing
vlan 10
name Staff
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
switchport trunk allowed vlan 10,99
exit
interface Gi1/0/24
no switchport
ip address 10.20.255.1 255.255.255.252
no shutdown
exit
interface vlan 10
ip address 10.20.10.2 255.255.255.0
no shutdown
exit
router ospf 1
router-id 0.0.0.20
network 10.20.0.0 0.0.255.255 area 0
exit
interface vlan 10
standby version 2
standby 10 ip 10.20.10.1
standby 10 priority 110
standby 10 preempt
end
```

- [ ] Step 1 done

### Step 2 - SW2: Prepare SW2 with HSRP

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
ip routing
vlan 10
name Staff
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
switchport trunk allowed vlan 10,99
exit
interface Gi1/0/24
no switchport
ip address 10.20.255.5 255.255.255.252
no shutdown
exit
interface vlan 10
ip address 10.20.10.3 255.255.255.0
no shutdown
exit
router ospf 1
router-id 0.0.0.30
network 10.20.0.0 0.0.255.255 area 0
exit
interface Gi1/0/1
description PC1
switchport mode access
switchport access vlan 10
exit
interface vlan 10
standby version 2
standby 10 ip 10.20.10.1
standby 10 preempt
end
```

- [ ] Step 2 done

### Step 3 - R3: Prepare R3 (a C9200L as router)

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
ip address 10.20.255.2 255.255.255.252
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
network 10.20.0.0 0.0.255.255 area 0
end
```

- [ ] Step 3 done

### Step 4 - By hand: Wait

Wait 60 seconds.

- [ ] Step 4 done

### Step 5 - SW1: Who is active? (SW1)

On **SW1**, tab CLI:

```text
show standby brief
            
show standby
            
```

**You should see:** SW1 is `Active` with priority 110.

- [ ] Step 5 done, and my result is the same

### Step 6 - SW2: Who is active? (SW2)

On **SW2**, tab CLI:

```text
show standby brief
            
```

**You should see:** SW2 is `Standby` with priority 100.

- [ ] Step 6 done, and my result is the same

### Step 7 - PC1: The virtual MAC address. Then start an endless ping

On **PC1**, Command Prompt:

```text
ping 10.20.10.1
arp -a
ping -t 10.20.50.80
```

**You should see:** The gateway 10.20.10.1 has the MAC address 0000.0c9f.f00a. No real device has this address.

- [ ] Step 7 done, and my result is the same

### Step 8 - SW1: Stop the active gateway (the ping is running)

On **SW1**, tab CLI:

```text
configure terminal
interface vlan 10
shutdown
end
```

- [ ] Step 8 done

### Step 9 - By hand: Wait

Wait 12 seconds.

- [ ] Step 9 done

### Step 10 - SW2: SW2 takes over

On **SW2**, tab CLI:

```text
show standby brief
            
```

**You should see:** SW2 is `Active`.

- [ ] Step 10 done, and my result is the same

### Step 11 - By hand: Count the lost pings

On PC1, stop the ping with Ctrl+C. Read the number of lost pings.

**You should see:** In our test, two pings were lost at the change, and one at the very start.

- [ ] Step 11 done, and my result is the same

### Step 12 - SW1: Bring it back, and track the uplink

On **SW1**, tab CLI:

```text
configure terminal
interface vlan 10
no shutdown
standby 10 track GigabitEthernet1/0/24
standby 10 priority 105
end
```

- [ ] Step 12 done

### Step 13 - By hand: Wait

Wait 30 seconds.

- [ ] Step 13 done

### Step 14 - SW1: Look at the tracking, then close the uplink

On **SW1**, tab CLI:

```text
show standby
            
configure terminal
interface Gi1/0/24
shutdown
end
```

**You should see:** `Track interface GigabitEthernet1/0/24 state Up decrement 10`. The priority is 105.

- [ ] Step 14 done, and my result is the same

### Step 15 - By hand: Wait

Wait 20 seconds.

- [ ] Step 15 done

### Step 16 - SW1: 95 is lower than 100. Then bring it back

On **SW1**, tab CLI:

```text
show standby brief
            
configure terminal
interface Gi1/0/24
no shutdown
end
```

**You should see:** SW1 has 95 and is `Standby`. The active switch is 10.20.10.3, this is SW2.

- [ ] Step 16 done, and my result is the same

### Step 17 - SW1: VRRP on SW1 (the short form)

On **SW1**, tab CLI:

```text
configure terminal
interface vlan 10
no standby 10 ip
vrrp 10 ip 10.20.10.1
vrrp 10 priority 110
end
```

- [ ] Step 17 done

### Step 18 - SW2: VRRP on SW2 (the short form)

On **SW2**, tab CLI:

```text
configure terminal
interface vlan 10
no standby 10 ip
vrrp 10 ip 10.20.10.1
end
```

- [ ] Step 18 done

### Step 19 - By hand: Wait

Wait 20 seconds.

- [ ] Step 19 done

### Step 20 - SW1: The status on SW1

On **SW1**, tab CLI:

```text
show vrrp brief
            
show vrrp
            
```

**You should see:** SW1 is `Active` with priority 110. Packet Tracer writes Active, and not Master.

- [ ] Step 20 done, and my result is the same

### Step 21 - SW2: The status on SW2

On **SW2**, tab CLI:

```text
show vrrp brief
            
```

**You should see:** SW2 is `Backup`.

- [ ] Step 21 done, and my result is the same

### Step 22 - PC1: The new virtual MAC address

On **PC1**, Command Prompt:

```text
ping 10.20.10.1
arp -a
```

**You should see:** The new virtual MAC address is 0000.5e00.010a. The first ping can be lost.

- [ ] Step 22 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Count the lost pings with VRRP too.
   <details><summary>Hint</summary>Three tests each, write it down</details>

2. Remove VLAN 10 from the trunk for a moment.
   <details><summary>Hint</summary>What do both switches say?</details>

---

Previous: [Episode 28](../../season-3-ip-routing/ep28-ospf-problems/README.md) | [All labs](../../README.md) | Next: [Episode 30](../../season-4-services-and-security/ep30-dhcp/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

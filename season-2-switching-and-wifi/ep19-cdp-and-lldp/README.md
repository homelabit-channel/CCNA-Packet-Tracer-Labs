# Episode 19: CDP and LLDP

**Season 2: Switching and Wi-Fi** | Level: Easy | 8 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 2.3: Validate the accuracy of network documentation with CDP and LLDP

## What you learn

- Check a network drawing with CDP and LLDP
- Find a cable in the wrong port
- Decide where the switch should be silent

## Layout

![Layout of the lab, Episode 19](layout.svg)

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep19-start.pkt](ep19-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | C9200L-24T-4G |
| **SW2** | C9200L-24T-4G |
| **SW3** | C9200L-24T-4G |
| **SW4** | 2960-24TT |
| **DEB01** | Server-PT |

### Cables

| From | Port | To | Port | Remark |
|---|---|---|---|---|
| SW1 | Gi1/0/23 | SW2 | Gi1/0/23 | - |
| SW2 | Gi1/0/21 | SW3 | Gi1/0/22 | The plan says port 22 on SW2. This is mistake one |
| SW1 | Gi1/0/24 | SW3 | Gi1/0/24 | - |
| SW1 | Gi1/0/10 | DEB01 | Fa0 | - |
| SW1 | Gi1/0/12 | SW4 | Fa0/1 | Not in the plan. This is mistake two |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **DEB01** | 10.20.10.70 | 255.255.255.0 | - |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Vlan99 | 10.20.99.1/24 |
| SW2 | Vlan99 | 10.20.99.2/24 |
| SW3 | Vlan99 | 10.20.99.3/24 |

</details>

### Good to know

- The 2960 has no configuration, so its name is `Switch`.
- LLDP can only be switched on or off for the whole switch here. `no lldp transmit` on one port does not exist.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP19.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - By hand: Cable it with the two mistakes

Connect the devices exactly like the layout. There are two "mistakes" on purpose: SW2 uses port 21 (the plan says 22), and a 2960 named SW4 is on SW1 port 12.

- [ ] Step 1 done

### Step 2 - SW1: Prepare SW1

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
interface Gi1/0/10
description DEB01
switchport mode access
switchport access vlan 10
exit
interface vlan 99
ip address 10.20.99.1 255.255.255.0
no shutdown
exit
ip domain name homelabit.local
lldp run
end
```

- [ ] Step 2 done

### Step 3 - SW2: Prepare SW2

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
interface Gi1/0/21
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,99
exit
interface vlan 99
ip address 10.20.99.2 255.255.255.0
no shutdown
exit
ip domain name homelabit.local
lldp run
end
```

- [ ] Step 3 done

### Step 4 - SW3: Prepare SW3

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
interface vlan 99
ip address 10.20.99.3 255.255.255.0
no shutdown
exit
ip domain name homelabit.local
lldp run
end
```

- [ ] Step 4 done

### Step 5 - By hand: Wait

Wait 3 minutes. Old entries without the right name go away.

- [ ] Step 5 done

### Step 6 - SW1: CDP and LLDP on SW1

On **SW1**, tab CLI:

```text
show cdp neighbors
            
show cdp neighbors detail
            
show cdp entry *
            
show lldp neighbors
            
```

**You should see:** 

* SW1 sees SW2, SW3 and the 2960. The platform is `9200L` and `2960`.
* LLDP shows only SW2 and SW3, because LLDP is off on the 2960.

- [ ] Step 6 done, and my result is the same

### Step 7 - SW3: CDP on SW3

On **SW3**, tab CLI:

```text
show cdp neighbors
            
```

**You should see:** The neighbor SW2 has the port `Gig 1/0/21`. The plan says 22: here is mistake number one.

- [ ] Step 7 done, and my result is the same

### Step 8 - SW1: Where should it be silent?

On **SW1**, tab CLI:

```text
configure terminal
interface range Gi1/0/13 - 16
no cdp enable
end
show cdp interface
            
configure terminal
no cdp run
no lldp run
end
show cdp neighbors
            
configure terminal
cdp run
lldp run
end
```

**You should see:** Ports 13 to 16 are no longer in the CDP list. After `no cdp run`: `% CDP is not enabled`.

- [ ] Step 8 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Draw the lab from zero, only with CDP.
   <details><summary>Hint</summary>Do not look at the cables</details>

2. Write the neighbor into every description.
   <details><summary>Hint</summary>Trunk to SW2 Gi1/0/23</details>

---

Previous: [Episode 18](../../season-2-switching-and-wifi/ep18-etherchannel-with-lacp/README.md) | [All labs](../../README.md) | Next: [Episode 21](../../season-2-switching-and-wifi/ep21-wifi-security-and-clients/README.md)

<sub>Every command was tested in Packet Tracer 9.2.0. Some steps were corrected after the test, and the new order was not run again as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

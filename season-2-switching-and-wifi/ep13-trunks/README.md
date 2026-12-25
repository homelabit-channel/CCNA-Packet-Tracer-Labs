# Episode 13: Trunks

**Season 2: Switching and Wi-Fi** | Level: Medium | 12 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 2.1.b: Configure switch-to-switch connectivity: Layer 2 802.1Q trunks

## What you learn

- Connect two switches with an 802.1Q trunk
- Use an unused native VLAN and an allowed list
- Find a native VLAN mismatch and a forgotten "add"

## Layout

![Layout of the lab, Episode 13](layout.svg)

> One cable, two VLANs: this is why we need a trunk.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep13-start.pkt](ep13-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | C9200L-24T-4G |
| **SW2** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC2** | PC-PT |
| **PC3** | PC-PT |
| **PC4** | PC-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/23 | SW2 | Gi1/0/23 |
| SW1 | Gi1/0/1 | PC1 | Fa0 |
| SW1 | Gi1/0/3 | PC3 | Fa0 |
| SW2 | Gi1/0/2 | PC2 | Fa0 |
| SW2 | Gi1/0/4 | PC4 | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | - |
| **PC2** | 10.20.10.12 | 255.255.255.0 | - |
| **PC3** | 10.20.20.13 | 255.255.255.0 | - |
| **PC4** | 10.20.20.14 | 255.255.255.0 | - |

### Good to know

- Right after a change, the last list in `show interfaces trunk` is shorter. Wait 30 seconds and look again.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP13.pkt`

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
interface Gi1/0/1
description PC1
switchport mode access
switchport access vlan 10
exit
interface Gi1/0/3
description PC3
switchport mode access
switchport access vlan 20
end
show interfaces Gi1/0/23 switchport
            
```

**You should see:** The mode of the new port is `dynamic auto`, and it works as static access.

- [ ] Step 1 done, and my result is the same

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
interface Gi1/0/2
description PC2
switchport mode access
switchport access vlan 10
exit
interface Gi1/0/4
description PC4
switchport mode access
switchport access vlan 20
end
```

- [ ] Step 2 done

### Step 3 - PC1: Before the trunk (it should fail)

On **PC1**, Command Prompt:

```text
ping 10.20.10.12
```

**You should see:** 0 of 4. There is no trunk yet.

- [ ] Step 3 done, and my result is the same

### Step 4 - SW1: Make the trunk on SW1

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/23
description Trunk to SW2
switchport mode trunk
switchport nonegotiate
end
```

- [ ] Step 4 done

### Step 5 - SW2: Make the trunk on SW2

On **SW2**, tab CLI:

```text
configure terminal
interface Gi1/0/23
description Trunk to SW1
switchport mode trunk
switchport nonegotiate
end
```

- [ ] Step 5 done

### Step 6 - SW1: Look at it

On **SW1**, tab CLI:

```text
show interfaces trunk
            
```

**You should see:** Gi1/0/23 is `trunking`, native VLAN 1.

- [ ] Step 6 done, and my result is the same

### Step 7 - PC1: Now it works

On **PC1**, Command Prompt:

```text
ping 10.20.10.12
```

**You should see:** 4 of 4.

- [ ] Step 7 done, and my result is the same

### Step 8 - SW1: Safer: native VLAN and allowed list

On **SW1**, tab CLI:

```text
configure terminal
vlan 999
name Native-Unused
interface Gi1/0/23
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,99
switchport trunk allowed vlan add 40
end
show interfaces trunk
            
```

**You should see:** Native VLAN 999. Allowed: 10,20,30,40,99. VLAN 40 is allowed but not active, because it does not exist.

- [ ] Step 8 done, and my result is the same

### Step 9 - SW2: Fault 1: SW2 still has native VLAN 1. Wait one minute, then:

On **SW2**, tab CLI:

```text
show interfaces trunk
            
show logging | include NATIVE
            
configure terminal
vlan 999
name Native-Unused
interface Gi1/0/23
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,40,99
end
show interfaces trunk
            
```

**You should see:** The log shows `%CDP-4-NATIVE_VLAN_MISMATCH`: one side has 999, the other side has 1. After the repair, both sides have 999.

- [ ] Step 9 done, and my result is the same

### Step 10 - SW1: Fault 2: the word add is forgotten

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/23
switchport trunk allowed vlan 40
end
show interfaces trunk
            
```

**You should see:** Only VLAN 40 is allowed. Active: none.

- [ ] Step 10 done, and my result is the same

### Step 11 - PC1: See fault 2

On **PC1**, Command Prompt:

```text
ping 10.20.10.12
```

**You should see:** 0 of 4.

- [ ] Step 11 done, and my result is the same

### Step 12 - SW1: Repair it

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/23
switchport trunk allowed vlan 10,20,30,40,99
end
show interfaces trunk
            
```

**You should see:** The full list is back. Wait 30 seconds, then the ping from PC1 to PC2 works again.

- [ ] Step 12 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Move PC3 to SW2, and ping PC4.
   <details><summary>Hint</summary>Which commands do you need?</details>

2. Draw the way of a frame from PC1 to PC2.
   <details><summary>Hint</summary>Where has it a tag, and where not?</details>

---

Previous: [Episode 12](../../season-2-switching-and-wifi/ep12-vlans-and-access-ports/README.md) | [All labs](../../README.md) | Next: [Episode 14](../../season-2-switching-and-wifi/ep14-edge-ports/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

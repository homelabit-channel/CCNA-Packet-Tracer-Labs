# Episode 17: Rapid PVST+ and guards

**Season 2: Switching and Wi-Fi** | Level: Hard | 14 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 2.5.a, 2.5.c, 2.5.d: PortFast, root guard, loop guard, BPDU guard

## What you learn

- Use PortFast and BPDU Guard on user ports
- Protect the root with Root Guard
- Switch on Loop Guard

## Layout

![Layout of the lab, Episode 17](layout.svg)

> SW4 is the switch that nobody ordered.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep17-start.pkt](ep17-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | C9200L-24T-4G |
| **SW2** | C9200L-24T-4G |
| **SW3** | C9200L-24T-4G |
| **SW4** | 2960-24TT |
| **PC1** | PC-PT |

### Cables

| From | Port | To | Port | Remark |
|---|---|---|---|---|
| SW1 | Gi1/0/23 | SW2 | Gi1/0/23 | - |
| SW2 | Gi1/0/22 | SW3 | Gi1/0/22 | - |
| SW1 | Gi1/0/24 | SW3 | Gi1/0/24 | - |
| SW3 | Gi1/0/1 | PC1 | Fa0 | - |
| SW3 | Gi1/0/5 | SW4 | Fa0/1 | Later, in the step "Connect the forbidden switch" |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | - |

### Good to know

- `errdisable recovery` does not exist in Packet Tracer. The port opens only with `shutdown` and `no shutdown`.
- Root Guard is only on Gi1/0/24 here. So SW1 can still hear the false root over SW2. To protect the root fully, put it on Gi1/0/23 too.
- After step 13, Packet Tracer can keep the old root. The clean-up step repairs it.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports (without the ones for later)
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP17.pkt`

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
spanning-tree vlan 10,20,30,99 priority 4096
spanning-tree mode rapid-pvst
end
show spanning-tree summary
            
```

**You should see:** `Switch is in rapid-pvst mode`.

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
exit
spanning-tree vlan 10,20,30,99 priority 8192
spanning-tree mode rapid-pvst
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
exit
interface Gi1/0/5
description Desk 5
switchport mode access
switchport access vlan 10
exit
spanning-tree mode rapid-pvst
end
```

- [ ] Step 3 done

### Step 4 - SW1: Look at the ports

On **SW1**, tab CLI:

```text
show spanning-tree vlan 10
            
```

**You should see:** SW1 is the root (4106). Both ports to the other switches are `Desg FWD`.

- [ ] Step 4 done, and my result is the same

### Step 5 - SW3: PortFast and BPDU Guard

On **SW3**, tab CLI:

```text
configure terminal
interface range Gi1/0/1 - 10
spanning-tree portfast
spanning-tree bpduguard enable
exit
spanning-tree portfast default
end
show spanning-tree interface Gi1/0/1
            
```

**You should see:** The long PortFast warning is normal.

- [ ] Step 5 done, and my result is the same

### Step 6 - By hand: Connect the forbidden switch

Take a **2960** as SW4. Connect SW4 Fa0/1 to SW3 Gi1/0/5. Wait 30 seconds.

- [ ] Step 6 done

### Step 7 - SW3: The port is closed. Read the reason

On **SW3**, tab CLI:

```text
show interfaces status
            
show logging | include BPDU
            
```

**You should see:** Gi1/0/5 is `err-disabled`. The log shows `BLOCK_BPDUGUARD`.

- [ ] Step 7 done, and my result is the same

### Step 8 - By hand: Remove SW4

Delete the cable between SW4 and SW3.

- [ ] Step 8 done

### Step 9 - SW3: Open the port

On **SW3**, tab CLI:

```text
configure terminal
interface Gi1/0/5
shutdown
no shutdown
end
```

**You should see:** The port is ready again. Without a cable, it shows `notconnect`.

- [ ] Step 9 done, and my result is the same

### Step 10 - SW1: Root Guard on SW1

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/24
spanning-tree guard root
end
```

- [ ] Step 10 done

### Step 11 - SW3: SW3 wants to be the root

On **SW3**, tab CLI:

```text
configure terminal
spanning-tree vlan 10 priority 0
end
```

**You should see:** SW1 answers in less than one second: `%SPANTREE-2-ROOTGUARDBLOCK`.

- [ ] Step 11 done, and my result is the same

### Step 12 - SW1: What does SW1 say?

On **SW1**, tab CLI:

```text
show spanning-tree vlan 10
            
```

**You should see:** Gi1/0/24 is `BKN*` with `*ROOT_Inc`: root inconsistent, so it is blocked.

- [ ] Step 12 done, and my result is the same

### Step 13 - SW3: Give up. Then Loop Guard

On **SW3**, tab CLI:

```text
configure terminal
spanning-tree vlan 10 priority 32768
spanning-tree loopguard default
end
show spanning-tree summary
            
```

**You should see:** Loop Guard Default is enabled.

- [ ] Step 13 done, and my result is the same

### Step 14 - SW3: Clean up: close and open the uplink once

On **SW3**, tab CLI:

```text
configure terminal
interface Gi1/0/24
shutdown
no shutdown
end
```

**You should see:** Wait 30 seconds. SW1 is the root again (4106).

- [ ] Step 14 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Draw the triangle, and write the right guard at each port.
   <details><summary>Hint</summary>User ports, up, down</details>

2. Put Root Guard on Gi1/0/23 of SW1 too, and do steps 11 and 12 again.
   <details><summary>Hint</summary>Who is the root now?</details>

---

Previous: [Episode 16](../../season-2-switching-and-wifi/ep16-spanning-tree/README.md) | [All labs](../../README.md) | Next: [Episode 18](../../season-2-switching-and-wifi/ep18-etherchannel-with-lacp/README.md)

<sub>Every command was tested in Packet Tracer 9.2.0. Some steps were corrected after the test, and the new order was not run again as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

# Episode 18: EtherChannel with LACP

**Season 2: Switching and Wi-Fi** | Level: Medium | 11 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 2.1.c: Layer 2 and Layer 3 port channels / EtherChannel with LACP

## What you learn

- Build a layer 2 bundle and a layer 3 bundle with LACP
- Pull one cable without losing the connection
- Find a port that does not fit into the bundle

## Layout

![Layout of the lab, Episode 18](layout.svg)

> Ports 19 and 20 = bundle 1. Ports 17 and 18 = bundle 2.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep18-start.pkt](ep18-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | C9200L-24T-4G |
| **SW2** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC2** | PC-PT |

### Cables

| From | Port | To | Port | Remark |
|---|---|---|---|---|
| SW1 | Gi1/0/17 | SW2 | Gi1/0/17 | Later, after the commands |
| SW1 | Gi1/0/18 | SW2 | Gi1/0/18 | Later, after the commands |
| SW1 | Gi1/0/19 | SW2 | Gi1/0/19 | Later, after the commands |
| SW1 | Gi1/0/20 | SW2 | Gi1/0/20 | Later, after the commands |
| SW1 | Gi1/0/1 | PC1 | Fa0 | - |
| SW2 | Gi1/0/2 | PC2 | Fa0 | - |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | - |
| **PC2** | 10.20.10.12 | 255.255.255.0 | - |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Port-channel 2 | 10.20.255.1/30 |
| SW2 | Port-channel 2 | 10.20.255.2/30 |

</details>

### Good to know

- Paste the commands before you connect the cables. Then there is no loop.
- When you connect the cables, Packet Tracer can print the message `CANNOT_BUNDLE2` many times. The bundle still works after that.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports (without the ones for later)
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP18.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Bundle 1 on SW1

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
interface Gi1/0/1
description PC1
switchport mode access
switchport access vlan 10
exit
interface range Gi1/0/19 - 20
shutdown
channel-group 1 mode active
exit
interface Port-channel 1
description Bundle to SW2
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,99
exit
interface range Gi1/0/19 - 20
no shutdown
end
```

- [ ] Step 1 done

### Step 2 - SW2: Bundle 1 on SW2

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
interface Gi1/0/2
description PC2
switchport mode access
switchport access vlan 10
exit
interface range Gi1/0/19 - 20
shutdown
channel-group 1 mode active
exit
interface Port-channel 1
description Bundle to SW1
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,99
exit
interface range Gi1/0/19 - 20
no shutdown
end
```

- [ ] Step 2 done

### Step 3 - By hand: Now connect the cables

Connect the 4 cables: 17 to 17, 18 to 18, 19 to 19, 20 to 20. Wait 30 seconds.

- [ ] Step 3 done

### Step 4 - SW1: Look at bundle 1

On **SW1**, tab CLI:

```text
show etherchannel summary
            
show lacp neighbor
            
show spanning-tree vlan 10
            
show interfaces trunk
            
```

**You should see:** `Po1(SU)`, both ports `(P)`. Spanning tree sees only one port: Po1.

- [ ] Step 4 done, and my result is the same

### Step 5 - PC1: Start this ping, and let it run

On **PC1**, Command Prompt:

```text
ping -t 10.20.10.12
```

**You should see:** Replies, one after the other.

- [ ] Step 5 done, and my result is the same

### Step 6 - SW1: Pull one cable, look, and connect it again. Then stop the ping with Ctrl+C

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/19
shutdown
end
show etherchannel summary
            
show interfaces Port-channel 1 | include BW
            
configure terminal
interface Gi1/0/19
no shutdown
end
```

**You should see:** Gi1/0/19 is `(D)`, but Po1 stays `(SU)`. No ping is lost when you pull the cable. One can be lost when it comes back.

- [ ] Step 6 done, and my result is the same

### Step 7 - SW1: Bundle 2 (layer 3) on SW1

On **SW1**, tab CLI:

```text
configure terminal
ip routing
interface range Gi1/0/17 - 18
no switchport
channel-group 2 mode active
no shutdown
exit
interface Port-channel 2
ip address 10.20.255.1 255.255.255.252
no shutdown
end
show etherchannel summary
            
```

**You should see:** Po2 is still down, because SW2 is not ready.

- [ ] Step 7 done, and my result is the same

### Step 8 - SW2: Bundle 2 (layer 3) on SW2

On **SW2**, tab CLI:

```text
configure terminal
ip routing
interface range Gi1/0/17 - 18
no switchport
channel-group 2 mode active
no shutdown
exit
interface Port-channel 2
ip address 10.20.255.2 255.255.255.252
no shutdown
end
show etherchannel summary
            
```

**You should see:** `Po2(RU)`, both ports `(P)`. The R means routed.

- [ ] Step 8 done, and my result is the same

### Step 9 - SW1: Test bundle 2

On **SW1**, tab CLI:

```text
ping 10.20.255.2
```

**You should see:** 4 of 5, the first one can be lost.

- [ ] Step 9 done, and my result is the same

### Step 10 - SW1: Fault: one port is different

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/20
switchport trunk allowed vlan 10,20
end
show etherchannel summary
            
```

**You should see:** Gi1/0/20 becomes `(s)`, suspended. The message says that the VLAN mask is different. Po1 stays up with one port.

- [ ] Step 10 done, and my result is the same

### Step 11 - SW1: Repair it

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/20
switchport trunk allowed vlan 10,20,30,99
interface Port-channel 1
switchport trunk allowed vlan add 40
end
show etherchannel summary
            
```

**You should see:** Both ports are `(P)` again.

- [ ] Step 11 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Set one side to passive, then both.
   <details><summary>Hint</summary>When does it work, and when not?</details>

2. Add a third cable to Port-channel 1.
   <details><summary>Hint</summary>What do you configure on the new port?</details>

---

Previous: [Episode 17](../../season-2-switching-and-wifi/ep17-rapid-pvst-and-guards/README.md) | [All labs](../../README.md) | Next: [Episode 19](../../season-2-switching-and-wifi/ep19-cdp-and-lldp/README.md)

<sub>Every command was tested in Packet Tracer 9.2.0. Some steps were corrected after the test, and the new order was not run again as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

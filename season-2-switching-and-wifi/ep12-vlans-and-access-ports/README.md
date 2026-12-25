# Episode 12: VLANs and access ports

**Season 2: Switching and Wi-Fi** | Level: Easy | 7 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 2.2.a: Layer 2 port attributes for desktops, printers and IoT devices

## What you learn

- Create VLANs and give ports to them
- Find a PC in the wrong VLAN
- See what happens when a VLAN is deleted

## Layout

![Layout of the lab, Episode 12](layout.svg)

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep12-start.pkt](ep12-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC2** | PC-PT |
| **PC3** | PC-PT |
| **PC4** | PC-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/1 | PC1 | Fa0 |
| SW1 | Gi1/0/2 | PC2 | Fa0 |
| SW1 | Gi1/0/3 | PC3 | Fa0 |
| SW1 | Gi1/0/4 | PC4 | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | - |
| **PC2** | 10.20.10.12 | 255.255.255.0 | - |
| **PC3** | 10.20.20.13 | 255.255.255.0 | - |
| **PC4** | 10.20.20.14 | 255.255.255.0 | - |

### Good to know

- PC3 is also in another subnet, so the ping to PC3 fails even without VLANs. The better proof is step 5: same subnet, other VLAN, no answer.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP12.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Create the VLANs

On **SW1**, tab CLI:

```text
enable
configure terminal
hostname SW1
no ip domain lookup
line console 0
logging synchronous
exec-timeout 0 0
end
show vlan brief
            
configure terminal
vlan 10
name Staff
vlan 20
name Guests
end
show vlan brief
            
```

**You should see:** VLAN 10 Staff and VLAN 20 Guests are in the list, without ports.

- [ ] Step 1 done, and my result is the same

### Step 2 - SW1: Give the ports to the VLANs

On **SW1**, tab CLI:

```text
configure terminal
interface range Gi1/0/1 - 2
description Staff PC
switchport mode access
switchport access vlan 10
interface range Gi1/0/3 - 4
description Guest PC
switchport mode access
switchport access vlan 20
end
show vlan brief
            
show interfaces status
            
```

**You should see:** Gi1/0/1 and 2 are in VLAN 10, Gi1/0/3 and 4 are in VLAN 20.

- [ ] Step 2 done, and my result is the same

### Step 3 - PC1: Test

On **PC1**, Command Prompt:

```text
ping 10.20.10.12
ping 10.20.20.13
```

**You should see:** PC2: 4 of 4. PC3: 0 of 4.

- [ ] Step 3 done, and my result is the same

### Step 4 - SW1: Fault 1: PC2 in the wrong VLAN

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/2
switchport access vlan 20
end
show interfaces status
            
```

**You should see:** Port 2 shows VLAN 20. The status is still `connected`, so the light is green.

- [ ] Step 4 done, and my result is the same

### Step 5 - PC1: See fault 1

On **PC1**, Command Prompt:

```text
ping 10.20.10.12
```

**You should see:** 0 of 4.

- [ ] Step 5 done, and my result is the same

### Step 6 - SW1: Repair it. Fault 2: the VLAN is deleted

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/2
switchport access vlan 10
exit
no vlan 10
end
show vlan brief
            
show interfaces Gi1/0/1 switchport
            
```

**You should see:** Ports 1 and 2 are in no VLAN at all. The switchport output says `Access Mode VLAN: 10 (Inactive)`.

- [ ] Step 6 done, and my result is the same

### Step 7 - SW1: Repair it

On **SW1**, tab CLI:

```text
configure terminal
vlan 10
name Staff
end
show vlan brief
            
```

**You should see:** Both ports are back in VLAN 10, without any change on the ports.

- [ ] Step 7 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Create VLAN 30 with the name Voice, and move PC4 there. Prove it with one command.
   <details><summary>Hint</summary>show interfaces status</details>

2. Close all ports that nobody uses.
   <details><summary>Hint</summary>interface range, then shutdown</details>

---

Previous: [Episode 11](../../season-1-foundations/ep11-troubleshooting-toolkit/README.md) | [All labs](../../README.md) | Next: [Episode 13](../../season-2-switching-and-wifi/ep13-trunks/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

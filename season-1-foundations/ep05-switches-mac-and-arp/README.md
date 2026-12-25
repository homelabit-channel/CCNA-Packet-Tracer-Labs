# Episode 05: Switches, MAC and ARP

**Season 1: Foundations** | Level: Easy | 4 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 2.4: Troubleshoot Layer 2 and Layer 3 connectivity with show commands

## What you learn

- Watch the MAC address table fill
- Read the ARP table on a PC and on a switch
- Find a computer: address, MAC, port

## Layout

![Layout of the lab, Episode 05](layout.svg)

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep05-start.pkt](ep05-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC2** | PC-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/1 | PC1 | Fa0 |
| SW1 | Gi1/0/2 | PC2 | Fa0 |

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
| SW1 | Vlan1 | 10.20.10.1/24 |

</details>

### Good to know

- Your MAC addresses are different from the video. They change each time you build the lab.
- If the table is empty, ping again. "Fast Forward Time" also empties the MAC table.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP05.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare the switch, empty the table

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
interface Gi1/0/1
description PC1
interface Gi1/0/2
description PC2
exit
interface vlan 1
ip address 10.20.10.1 255.255.255.0
no shutdown
end
clear mac address-table dynamic
show mac address-table dynamic
            
```

**You should see:** The table is empty after `clear`.

- [ ] Step 1 done, and my result is the same

### Step 2 - PC1: ARP on the PC

On **PC1**, Command Prompt:

```text
arp -a
ping -n 1 10.20.10.12
arp -a
arp -d
```

**You should see:** First the ARP table is empty. After the ping it has one line: the MAC address of PC2.

- [ ] Step 2 done, and my result is the same

### Step 3 - SW1: Find a computer: address, MAC, port

On **SW1**, tab CLI:

```text
show mac address-table dynamic
            
show mac address-table interface Gi1/0/1
            
show mac address-table interface Gi1/0/2
            
show interfaces status
            
ping 10.20.10.12
```

**You should see:** 

* PC1 is on Gig1/0/1 and PC2 is on Gig1/0/2.
* The ping from the switch: 4 of 5, the first one can be lost (`.!!!!`).

- [ ] Step 3 done, and my result is the same

### Step 4 - SW1: ARP on the switch

On **SW1**, tab CLI:

```text
show ip arp
            
```

**You should see:** Two lines: the switch itself (age `-`) and PC2.

- [ ] Step 4 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Add PC3 (10.20.10.13) on port 3, and find it only with show commands.
   <details><summary>Hint</summary>Ping first, then read the MAC table</details>

2. Move PC2 to port 4. What changes in the table?
   <details><summary>Hint</summary>Send one ping from PC2 first</details>

---

Previous: [Episode 04](../../season-1-foundations/ep04-cables-and-ports/README.md) | [All labs](../../README.md) | Next: [Episode 08](../../season-1-foundations/ep08-ipv6-and-eui-64/README.md)

<sub>Every command was tested in Packet Tracer 9.2.0. Some steps were corrected after the test, and the new order was not run again as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

# Episode 02: How data travels

**Season 1: Foundations** | Level: Easy | 3 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Background: OSI model

## What you learn

- Give a switch an address and test the connection from the bottom to the top
- See ARP and ICMP packet by packet in Simulation Mode
- Say on which OSI layer each address belongs

## Layout

![Layout of the lab, Episode 02](layout.svg)

> Both PCs: mask 255.255.255.0. No gateway is needed.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep02-start.pkt](ep02-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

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

- Without `arp -d` you see no ARP packet, because PC1 already knows the MAC address of PC2.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP02.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare the switch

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
interface vlan 1
ip address 10.20.10.1 255.255.255.0
no shutdown
end
```

- [ ] Step 1 done

### Step 2 - PC1: Test from bottom to top

On **PC1**, Command Prompt:

```text
ipconfig
ping 10.20.10.12
ping 10.20.10.1
arp -a
```

**You should see:** 

* Both pings: 4 of 4 replies. `arp -a` lists two addresses: 10.20.10.1 and 10.20.10.12.
* The TTL is 128 from PC2 and 255 from the switch.

- [ ] Step 2 done, and my result is the same

### Step 3 - By hand: Simulation Mode

1. Click **Simulation** at the bottom right.
2. Open **Edit Filters**. Leave only **ARP** and **ICMP** on.
3. On PC1, Command Prompt, type `arp -d` and then `ping -n 1 10.20.10.12`.
4. Click **Play**. Click a packet at SW1 and at PC2 to open it.

**You should see:** 

* First ARP: PC1 asks everybody, and only PC2 answers. Then ICMP: one question and one answer.
* In the OSI Model tab, SW1 shows layers 1 and 2. PC2 shows also layer 3.

- [ ] Step 3 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Ping the switch (10.20.10.1) in Simulation Mode.
   <details><summary>Hint</summary>Who answers the ARP question this time?</details>

2. Write the layers on paper, without help.
   <details><summary>Hint</summary>Number, name, address, device</details>

---

[All labs](../../README.md) | Next: [Episode 03](../../season-1-foundations/ep03-first-steps-in-ios/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

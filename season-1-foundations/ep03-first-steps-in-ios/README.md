# Episode 03: First steps in IOS

**Season 1: Foundations** | Level: Easy | 2 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 2.1.a: Layer 2 and Layer 3 physical interfaces

## What you learn

- Name the switch, set passwords and a banner
- Give the switch a management address on Vlan1
- Save the configuration

## Layout

![Layout of the lab, Episode 03](layout.svg)

> The address of the switch is on Vlan1, not on the port.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep03-start.pkt](ep03-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | C9200L-24T-4G |
| **PC1** | PC-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/1 | PC1 | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.99.10 | 255.255.255.0 | - |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Vlan1 | 10.20.99.2/24 |

</details>

### Good to know

- No setup question comes at the first start of the C9200L in Packet Tracer.
- `Change-Me-1` and `Change-Me-2` are examples. In a real network, use your own passwords.
- After this lab, the console asks for a login: user `labadmin`, password `Change-Me-2`.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP03.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Everything from this episode

On **SW1**, tab CLI:

```text
enable
configure terminal
hostname SW1
enable secret Change-Me-1
username labadmin privilege 15 secret Change-Me-2
line console 0
login local
logging synchronous
exit
banner motd # Authorized access only #
interface vlan 1
ip address 10.20.99.2 255.255.255.0
no shutdown
exit
ip default-gateway 10.20.99.1
end
show ip interface brief
            
show running-config | section line
            
copy running-config startup-config

```

**You should see:** 

* `show ip interface brief` shows Vlan1 with 10.20.99.2, status up and protocol up.
* `copy running-config startup-config` ends with `[OK]`.

- [ ] Step 1 done, and my result is the same

### Step 2 - PC1: Test

On **PC1**, Command Prompt:

```text
ping 10.20.99.2
```

**You should see:** 4 of 4 replies. The first ping can be lost.

- [ ] Step 2 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Write a description on port 1.
   <details><summary>Hint</summary>interface Gi1/0/1, then description PC1</details>

2. Delete everything with `write erase` and `reload`, and build it again without this page.
   <details><summary>Hint</summary>Answer no if the switch asks to save</details>

---

Previous: [Episode 02](../../season-1-foundations/ep02-how-data-travels/README.md) | [All labs](../../README.md) | Next: [Episode 04](../../season-1-foundations/ep04-cables-and-ports/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

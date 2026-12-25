# Episode 08: IPv6 and EUI-64

**Season 1: Foundations** | Level: Medium | 6 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 1.4: Troubleshoot IPv6 addresses, prefix sizing, unicast and modified EUI-64

## What you learn

- Give a switch and a PC an IPv6 address
- See how EUI-64 builds an address from the MAC
- Find a wrong digit in an IPv6 address

## Layout

![Layout of the lab, Episode 08](layout.svg)

> The first four groups are the same on both sides.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep08-start.pkt](ep08-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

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

| Device | Address | Prefix | Gateway |
|---|---|---|---|
| **PC1** | 2001:db8:20:10::11 | /64 | fe80::1 |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Vlan1 | 2001:db8:20:10::1/64 |

</details>

### Good to know

- With the fixed link-local address FE80::1, Packet Tracer builds the EUI-64 address as `::1`. This is why step 3 removes it first.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP08.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: IPv6 on the switch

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
ipv6 unicast-routing
interface vlan 1
ipv6 address 2001:db8:20:10::1/64
ipv6 address fe80::1 link-local
ipv6 nd ra suppress
no shutdown
end
show ipv6 interface vlan 1
            
```

**You should see:** Two addresses: the global address 2001:DB8:20:10::1 and the link-local address FE80::1.

- [ ] Step 1 done, and my result is the same

### Step 2 - PC1: Test

On **PC1**, Command Prompt:

```text
ipv6config
ping 2001:db8:20:10::1
```

**You should see:** 4 of 4 replies.

- [ ] Step 2 done, and my result is the same

### Step 3 - SW1: EUI-64: the switch builds the address

On **SW1**, tab CLI:

```text
show ipv6 neighbors
            
configure terminal
interface vlan 1
no ipv6 address fe80::1 link-local
ipv6 address 2001:db8:20:99::/64 eui-64
end
show interfaces vlan 1 | include bia
            
show ipv6 interface vlan 1
            
configure terminal
interface vlan 1
no ipv6 address 2001:db8:20:99::/64 eui-64
ipv6 address fe80::1 link-local
end
```

**You should see:** 

* The EUI-64 address ends with the MAC address, with `FF:FE` in the middle. The second digit of the MAC has changed (00 becomes 02).
* Example: MAC `00d0.9782.dd8a` gives `2001:DB8:20:99:2D0:97FF:FE82:DD8A`.

- [ ] Step 3 done, and my result is the same

### Step 4 - By hand: Fault: one wrong digit

On PC1: Desktop, IP Configuration. Change the IPv6 address to `2001:db8:20:1::11`.

- [ ] Step 4 done

### Step 5 - PC1: See the fault

On **PC1**, Command Prompt:

```text
ping 2001:db8:20:10::1
```

**You should see:** 0 of 4 replies. PC1 is now in the network 2001:db8:20:1, and the switch is in 2001:db8:20:10.

- [ ] Step 5 done, and my result is the same

### Step 6 - By hand: Repair it

Set the IPv6 address of PC1 back to `2001:db8:20:10::11`. The ping works again.

- [ ] Step 6 done

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Calculate the EUI-64 part for the MAC 0200.5e00.5322.
   <details><summary>Hint</summary>What happens with the 02?</details>

2. Shorten 2001:0db8:0020:0030:0000:0000:0a00:0100.
   <details><summary>Hint</summary>Careful with the zeros on the right</details>

---

Previous: [Episode 05](../../season-1-foundations/ep05-switches-mac-and-arp/README.md) | [All labs](../../README.md) | Next: [Episode 09](../../season-1-foundations/ep09-packets-and-ports/README.md)

<sub>Every command was tested in Packet Tracer 9.2.0. Some steps were corrected after the test, and the new order was not run again as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

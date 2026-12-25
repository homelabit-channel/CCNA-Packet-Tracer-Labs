# Episode 31: SLAAC and DHCPv6

**Season 4: Services and security** | Level: Hard | 13 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 1.4: Troubleshoot IPv6 address configuration, assignment and prefix sizing

## What you learn

- Give addresses to PCs in three ways: SLAAC, stateless and stateful DHCPv6
- Read the flags in the router advertisement

## Layout

![Layout of the lab, Episode 31](layout.svg)

> The switch sends the RA. The PCs decide what to do with it.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep31-start.pkt](ep31-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC2** | PC-PT |
| **DEB01** | Server-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/1 | PC1 | Fa0 |
| SW1 | Gi1/0/2 | PC2 | Fa0 |
| SW1 | Gi1/0/10 | DEB01 | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Prefix | Gateway |
|---|---|---|---|
| **PC1** | Automatic (IPv6) | - | - |
| **PC2** | Automatic (IPv6) | - | - |
| **DEB01** | 2001:db8:20:10::70 | /64 | fe80::1 |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Vlan10 | 2001:db8:20:10::1/64 |

</details>

### Good to know

- If a PC gets nothing, do step 3 again. In Packet Tracer, the interface must go down and up once.
- The two faults show only on the switch. In Packet Tracer, the PC keeps its old values.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP31.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare SW1: SLAAC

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
ipv6 unicast-routing
vlan 10
name Staff
exit
interface Gi1/0/1
description PC1
switchport mode access
switchport access vlan 10
exit
interface Gi1/0/2
description PC2
switchport mode access
switchport access vlan 10
exit
interface Gi1/0/10
description DEB01
switchport mode access
switchport access vlan 10
exit
interface vlan 10
ipv6 address 2001:db8:20:10::1/64
ipv6 address fe80::1 link-local
no ipv6 nd ra suppress
ipv6 nd ra dns server 2001:db8:20:10::70
no shutdown
end
show ipv6 interface vlan 10
            
```

**You should see:** Two addresses on Vlan10: the global one and FE80::1.

- [ ] Step 1 done, and my result is the same

### Step 2 - By hand: The PCs

PC1 and PC2: Desktop, IP Configuration, IPv6: **Automatic**.

- [ ] Step 2 done

### Step 3 - SW1: Close and open the interface once

On **SW1**, tab CLI:

```text
configure terminal
interface vlan 10
shutdown
no shutdown
end
```

- [ ] Step 3 done

### Step 4 - By hand: Wait

Wait 20 seconds.

- [ ] Step 4 done

### Step 5 - PC1: What did PC1 get?

On **PC1**, Command Prompt:

```text
ipv6config /all
ping 2001:db8:20:10::1
```

**You should see:** PC1 has an address that is made from its MAC address (EUI-64). The gateway is FE80::1. The ping: 4 of 4.

- [ ] Step 5 done, and my result is the same

### Step 6 - SW1: Stateless DHCPv6

On **SW1**, tab CLI:

```text
configure terminal
ipv6 dhcp pool INFO-ONLY
dns-server 2001:db8:20:10::70
domain-name homelabit.local
exit
interface vlan 10
ipv6 dhcp server INFO-ONLY
ipv6 nd other-config-flag
end
show ipv6 interface vlan 10
            
show ipv6 dhcp pool
            
show ipv6 dhcp binding
            
```

**You should see:** At the end of the output: `Hosts use stateless autoconfig for addresses` and `Hosts use DHCP to obtain other configuration`.

- [ ] Step 6 done, and my result is the same

### Step 7 - By hand: Ask again

On PC1, change IPv6 to **Static**, and then to **Automatic** again.

PC1 can be without an address for **about 3 minutes**. It waits for the next message of the switch, and this comes every 200 seconds. This is normal here.

- [ ] Step 7 done

### Step 8 - PC1: The domain name is new

On **PC1**, Command Prompt:

```text
ipv6config /all
```

**You should see:** The same address as before. The domain name `homelabit.local` is new.

- [ ] Step 8 done, and my result is the same

### Step 9 - SW1: Stateful DHCPv6

On **SW1**, tab CLI:

```text
configure terminal
ipv6 dhcp pool STAFF6
address prefix 2001:db8:20:10::/64
dns-server 2001:db8:20:10::70
exit
interface vlan 10
no ipv6 dhcp server INFO-ONLY
ipv6 dhcp server STAFF6
ipv6 nd managed-config-flag
end
show ipv6 interface vlan 10
            
```

**You should see:** `Hosts use DHCP to obtain routable addresses`.

- [ ] Step 9 done, and my result is the same

### Step 10 - By hand: Ask again

On PC1, change IPv6 to **Static**, and then to **Automatic** again.

PC1 can be without an address for **about 3 minutes**. It waits for the next message of the switch, and this comes every 200 seconds. This is normal here.

- [ ] Step 10 done

### Step 11 - PC1: The address comes from the server

On **PC1**, Command Prompt:

```text
ipv6config /all
```

**You should see:** PC1 has a new address. It comes from the server, not from the MAC address.

- [ ] Step 11 done, and my result is the same

### Step 12 - SW1: Is it in the table? Then fault 1: no router advertisement

On **SW1**, tab CLI:

```text
show ipv6 dhcp binding
            
configure terminal
interface vlan 10
ipv6 nd ra suppress
end
show ipv6 interface vlan 10
            
```

**You should see:** The binding table stays empty in Packet Tracer.

- [ ] Step 12 done, and my result is the same

### Step 13 - SW1: Repair it. Then fault 2: the flags are missing

On **SW1**, tab CLI:

```text
configure terminal
interface vlan 10
no ipv6 nd ra suppress
no ipv6 nd managed-config-flag
no ipv6 nd other-config-flag
end
show ipv6 interface vlan 10
            
show running-config
            
```

**You should see:** `Hosts use stateless autoconfig for addresses` again, without the DHCP line.

- [ ] Step 13 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Go from way 1 to 2 to 3, and write down what changes on the PC.
   <details><summary>Hint</summary>Address, DNS, domain name</details>

2. Which IPv6 way does your phone use?
   <details><summary>Hint</summary>Look at its address: is there ff:fe in the middle?</details>

---

Previous: [Episode 30](../../season-4-services-and-security/ep30-dhcp/README.md) | [All labs](../../README.md) | Next: [Episode 32](../../season-4-services-and-security/ep32-dns-records/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

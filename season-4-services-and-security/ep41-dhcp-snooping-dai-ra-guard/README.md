# Episode 41: DHCP snooping, DAI, RA guard

**Season 4: Services and security** | Level: Hard | 16 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 4.7: Configure layer 2 security: DHCP snooping, DAI, RA guard

## What you learn

- See how a false DHCP server gives a false gateway
- Stop it with DHCP snooping
- Configure ARP inspection and RA guard

## Layout

![Layout of the lab, Episode 41](layout.svg)

> Trust only port 23. All other ports are for users.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep41-start.pkt](ep41-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | C9200L-24T-4G |
| **SW2** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **ROGUE** | Server-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/23 | SW2 | Gi1/0/23 |
| SW2 | Gi1/0/1 | PC1 | Fa0 |
| SW2 | Gi1/0/5 | ROGUE | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | DHCP | - | - |
| **ROGUE** | 10.20.10.66 | 255.255.255.0 | 10.20.10.66 |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Vlan10 | 10.20.10.1/24 |
| SW1 | Vlan20 | 10.20.20.1/24 |

</details>

### Good to know

- **Only in your own lab.** Never connect a false DHCP server to a network of other people.
- ARP inspection and RA guard take the commands, but in our test ARP inspection blocked nothing. Learn the configuration here, and the effect on a real switch.
- After `interface range`, the RA guard policy is only on the first port. Repeat the command on each port.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP41.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare SW1: the true DHCP server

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
vlan 10
name Staff
exit
vlan 20
name Guests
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
switchport trunk allowed vlan 10,20,99
exit
interface vlan 10
ip address 10.20.10.1 255.255.255.0
no shutdown
exit
interface vlan 20
ip address 10.20.20.1 255.255.255.0
no shutdown
exit
ip dhcp excluded-address 10.20.10.1 10.20.10.20
ip dhcp pool STAFF
network 10.20.10.0 255.255.255.0
default-router 10.20.10.1
dns-server 10.20.10.70
end
```

- [ ] Step 1 done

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
vlan 99
name Mgmt
exit
vlan 999
name Native-Unused
exit
interface Gi1/0/23
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,99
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
interface Gi1/0/5
description Desk 5
switchport mode access
switchport access vlan 10
end
```

- [ ] Step 2 done

### Step 3 - By hand: The false DHCP server

On ROGUE, tab Services, **DHCP** on. Change the pool `serverPool`: gateway `10.20.10.66`, DNS `10.20.10.66`, start address `10.20.10.200`, mask `255.255.255.0`. Click **Save**.

- [ ] Step 3 done

### Step 4 - By hand: Wait

Wait 30 seconds.

- [ ] Step 4 done

### Step 5 - PC1: Before the protection: who answers? Type it 3 times

On **PC1**, Command Prompt:

```text
ipconfig /release
ipconfig /renew
```

**You should see:** Look at the gateway. Sometimes it is 10.20.10.1 (true), and sometimes 10.20.10.66 (false). It is by chance.

- [ ] Step 5 done, and my result is the same

### Step 6 - SW2: DHCP snooping

On **SW2**, tab CLI:

```text
configure terminal
interface Gi1/0/23
ip dhcp snooping trust
exit
ip dhcp snooping vlan 10,20
no ip dhcp snooping information option
ip dhcp snooping
interface range Gi1/0/1 - 12
ip dhcp snooping limit rate 10
end
```

- [ ] Step 6 done

### Step 7 - PC1: Now only the true one answers

On **PC1**, Command Prompt:

```text
ipconfig /release
ipconfig /renew
```

**You should see:** The gateway is always 10.20.10.1.

- [ ] Step 7 done, and my result is the same

### Step 8 - SW2: See it

On **SW2**, tab CLI:

```text
show ip dhcp snooping binding
            
show ip dhcp snooping
            
```

**You should see:** PC1 is in the binding table, on Gi1/0/1.

- [ ] Step 8 done, and my result is the same

### Step 9 - SW2: ARP inspection

On **SW2**, tab CLI:

```text
configure terminal
interface Gi1/0/23
ip arp inspection trust
exit
ip arp inspection vlan 10,20
end
show ip arp inspection interfaces
            
show ip arp inspection statistics vlan 10
            
```

**You should see:** Gi1/0/23 is `Trusted`, all other ports are `Untrusted`.

- [ ] Step 9 done, and my result is the same

### Step 10 - By hand: Fix address

On PC1: IP Configuration, **Static**, address `10.20.10.99`, mask `255.255.255.0`.

- [ ] Step 10 done

### Step 11 - PC1: The switch does not know this address

On **PC1**, Command Prompt:

```text
ping 10.20.10.1
```

**You should see:** On a real switch, ARP inspection blocks this PC. In Packet Tracer, the ping still works.

- [ ] Step 11 done, and my result is the same

### Step 12 - SW2: Look at the counters

On **SW2**, tab CLI:

```text
show ip arp inspection statistics vlan 10
            
```

**You should see:** The counters stay 0 in Packet Tracer.

- [ ] Step 12 done, and my result is the same

### Step 13 - SW2: Fault: the uplink is not trusted

On **SW2**, tab CLI:

```text
configure terminal
interface Gi1/0/23
no ip dhcp snooping trust
end
show ip dhcp snooping
            
```

**You should see:** Gi1/0/23 is no longer trusted.

- [ ] Step 13 done, and my result is the same

### Step 14 - By hand: DHCP again

On PC1: IP Configuration, **DHCP**.

**You should see:** `DHCP request failed.` The answer of the true server is thrown away.

- [ ] Step 14 done, and my result is the same

### Step 15 - SW2: Repair it

On **SW2**, tab CLI:

```text
configure terminal
interface Gi1/0/23
ip dhcp snooping trust
exit
ip dhcp snooping database flash:snooping.db
interface Gi1/0/5
ip arp inspection limit rate 50
end
show interfaces status
            
```

**You should see:** Renew on PC1: it gets its address from the true server again.

- [ ] Step 15 done, and my result is the same

### Step 16 - SW2: RA guard

On **SW2**, tab CLI:

```text
configure terminal
ipv6 nd raguard policy HOST
device-role host
exit
ipv6 nd raguard policy ROUTER
device-role router
exit
interface Gi1/0/1
ipv6 nd raguard attach-policy HOST
interface Gi1/0/2
ipv6 nd raguard attach-policy HOST
end
show ipv6 nd raguard policy
            
```

**You should see:** Two policies: HOST and ROUTER.

- [ ] Step 16 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Forget the trust on purpose, and explain what the clients see.
   <details><summary>Hint</summary>ipconfig /renew</details>

2. Make a list of all fixed addresses in your lab.
   <details><summary>Hint</summary>You need it for ARP inspection</details>

---

Previous: [Episode 40](../../season-4-services-and-security/ep40-port-security/README.md) | [All labs](../../README.md) | Next: [Episode 43](../../season-5-operations-and-final-lab/ep43-syslog-and-snmp/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

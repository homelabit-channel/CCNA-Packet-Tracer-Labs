# Episode 48: Final lab

**Season 5: Operations and final lab** | Level: Hard | 34 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** All domains

## What you learn

- Build a complete small company network
- Find nine faults with a fixed method
- Get ready for the troubleshooting questions of the exam

## Layout

![Layout of the lab, Episode 48](layout.svg)

> Office on the left, routing in the middle, server on the right.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep48-start.pkt](ep48-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **R1** | C9200L-24T-4G |
| **R3** | C9200L-24T-4G |
| **SW1** | C9200L-24T-4G |
| **SW2** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC3** | PC-PT |
| **DEB01** | Server-PT |
| **SRV1** | Server-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/1 | PC1 | Fa0 |
| SW1 | Gi1/0/5 | DEB01 | Fa0 |
| SW1 | Gi1/0/23 | SW2 | Gi1/0/23 |
| SW1 | Gi1/0/24 | R1 | Gi1/0/10 |
| R1 | Gi1/0/3 | R3 | Gi1/0/1 |
| R3 | Gi1/0/10 | SRV1 | Fa0 |
| SW2 | Gi1/0/3 | PC3 | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway | DNS |
|---|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | 10.20.10.1 | 10.20.10.70 |
| **PC3** | 10.20.20.13 | 255.255.255.0 | 10.20.20.1 | 10.20.10.70 |
| **DEB01** | 10.20.10.70 | 255.255.255.0 | 10.20.10.1 | - |
| **SRV1** | 10.20.50.80 | 255.255.255.0 | 10.20.50.1 | - |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Vlan10 | 10.20.10.2/24 |
| SW1 | Vlan20 | 10.20.20.1/24 |
| SW1 | Vlan99 | 10.20.99.1/24 |
| SW2 | Vlan99 | 10.20.99.2/24 |
| R1 | Gi1/0/3 | 10.20.255.9/30 |
| R1 | Gi1/0/10 | 10.20.10.1/24 |
| R3 | Gi1/0/1 | 10.20.255.10/30 |
| R3 | Gi1/0/10 | 10.20.50.1/24 |
| R3 | Loopback9 | 9.9.9.9/32 |

</details>

### Good to know

- The video has ten faults. Half duplex cannot be made in Packet Tracer, so this lab has nine, and the numbers are different.
- R1 and R3 are switches of the type C9200L.
- `default-information originate always` does not exist here. So R3 gets a default route to Null0. This is only a trick for the lab, not a good design.
- On R3, `default-information originate` is the last line on purpose. If it comes too early, Packet Tracer accepts it, but R1 gets no default route. Check on R1 with `show ip route | include Gateway`. If it says `not set`, type on R3, inside `router ospf 1`: `no default-information originate`, and then `default-information originate`. Wait 30 seconds.
- Every minute, a message about the native VLAN can appear on SW1 and R1. It is only a message, everything works.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP48.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - By hand: Cables and DNS

Connect the cables from the table. Then on DEB01, tab Services: **DNS** on. Add an A record: `example.com` = `9.9.9.9`.

- [ ] Step 1 done

### Step 2 - SW1: Prepare SW1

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
interface Gi1/0/1
description PC1
switchport mode access
switchport access vlan 10
exit
interface Gi1/0/5
description DEB01
switchport mode access
switchport access vlan 10
exit
interface Gi1/0/24
description R1
switchport mode access
switchport access vlan 10
exit
interface Gi1/0/23
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,99
exit
interface vlan 10
ip address 10.20.10.2 255.255.255.0
no shutdown
exit
interface vlan 20
ip address 10.20.20.1 255.255.255.0
no shutdown
exit
interface vlan 99
ip address 10.20.99.1 255.255.255.0
no shutdown
exit
ip dhcp excluded-address 10.20.10.1 10.20.10.20
ip dhcp pool STAFF
network 10.20.10.0 255.255.255.0
default-router 10.20.10.1
dns-server 10.20.10.70
exit
ip access-list extended GUEST-IN
permit udp any any eq 67
permit udp any host 10.20.10.70 eq 53
permit icmp any host 10.20.20.1
deny ip any 10.20.0.0 0.0.255.255
permit ip any any
exit
interface vlan 20
ip access-group GUEST-IN in
exit
ip route 0.0.0.0 0.0.0.0 10.20.10.1
end
```

- [ ] Step 2 done

### Step 3 - SW2: Prepare SW2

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
interface Gi1/0/3
description PC3
switchport mode access
switchport access vlan 20
exit
interface Gi1/0/23
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,99
exit
interface vlan 99
ip address 10.20.99.2 255.255.255.0
no shutdown
exit
ip default-gateway 10.20.99.1
ip domain name homelabit.local
username labadmin privilege 15 secret LabPass-Change-Me
crypto key generate rsa general-keys modulus 2048

ip ssh version 2
line vty 0 15
transport input ssh
login local
end
```

- [ ] Step 3 done

### Step 4 - R1: Prepare R1

On **R1**, tab CLI:

```text
enable
configure terminal
hostname R1
no ip domain lookup
line console 0
logging synchronous
exec-timeout 0 0
exit
ip routing
interface Gi1/0/3
no switchport
ip address 10.20.255.9 255.255.255.252
no shutdown
exit
interface Gi1/0/10
no switchport
ip address 10.20.10.1 255.255.255.0
no shutdown
exit
router ospf 1
router-id 1.1.1.1
redistribute static subnets
network 10.20.255.9 0.0.0.0 area 0
network 10.20.10.1 0.0.0.0 area 0
exit
interface Gi1/0/3
ip ospf network point-to-point
exit
ip route 10.20.20.0 255.255.255.0 10.20.10.2
ip route 10.20.99.0 255.255.255.0 10.20.10.2
end
```

- [ ] Step 4 done

### Step 5 - R3: Prepare R3

On **R3**, tab CLI:

```text
enable
configure terminal
hostname R3
no ip domain lookup
line console 0
logging synchronous
exec-timeout 0 0
exit
ip routing
interface Gi1/0/1
no switchport
ip address 10.20.255.10 255.255.255.252
no shutdown
exit
interface Gi1/0/10
no switchport
ip address 10.20.50.1 255.255.255.0
no shutdown
exit
interface Loopback9
ip address 9.9.9.9 255.255.255.255
exit
ip route 0.0.0.0 0.0.0.0 Null0
router ospf 1
router-id 3.3.3.3
network 10.20.255.10 0.0.0.0 area 0
network 10.20.50.1 0.0.0.0 area 0
exit
interface Gi1/0/1
ip ospf network point-to-point
exit
router ospf 1
default-information originate
end
```

- [ ] Step 5 done

### Step 6 - By hand: Wait

Wait 60 seconds.

- [ ] Step 6 done

### Step 7 - PC3: Does everything work? First the guest

On **PC3**, Command Prompt:

```text
ping 9.9.9.9
```

**You should see:** 4 of 4, the first one can be lost.

- [ ] Step 7 done, and my result is the same

### Step 8 - PC1: Then the staff

On **PC1**, Command Prompt:

```text
ping 10.20.50.80
ping 9.9.9.9
ping example.com
ssh -l labadmin 10.20.99.2
```

**You should see:** All pings work. SSH: password `LabPass-Change-Me`, you see `SW2#`. Then type `exit`.

- [ ] Step 8 done, and my result is the same

### Step 9 - SW1: Fault 1: PC1 in the wrong VLAN

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/1
switchport access vlan 1
end
show interfaces status
            
```

**You should see:** Port 1 shows VLAN 1. PC1 loses all pings.

- [ ] Step 9 done, and my result is the same

### Step 10 - SW1: Repair 1

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/1
switchport access vlan 10
end
```

- [ ] Step 10 done

### Step 11 - SW2: Fault 2: VLAN 20 is not on the trunk

On **SW2**, tab CLI:

```text
configure terminal
interface Gi1/0/23
switchport trunk allowed vlan 10,99
end
show interfaces trunk
            
```

**You should see:** VLAN 20 is missing in the list of the trunk.

- [ ] Step 11 done, and my result is the same

### Step 12 - PC3: See fault 2

On **PC3**, Command Prompt:

```text
ping 10.20.20.1
```

**You should see:** 0 of 4.

- [ ] Step 12 done, and my result is the same

### Step 13 - SW2: Repair 2

On **SW2**, tab CLI:

```text
configure terminal
interface Gi1/0/23
switchport trunk allowed vlan 10,20,99
end
```

- [ ] Step 13 done

### Step 14 - R1: Fault 3: OSPF timers

On **R1**, tab CLI:

```text
configure terminal
interface Gi1/0/3
ip ospf hello-interval 5
end
show ip ospf interface Gi1/0/3
            
```

**You should see:** Hello 5.

- [ ] Step 14 done, and my result is the same

### Step 15 - By hand: Wait

Wait 60 seconds.

- [ ] Step 15 done

### Step 16 - R3: Compare the two sides

On **R3**, tab CLI:

```text
show ip ospf interface Gi1/0/1
            
show ip ospf neighbor
            
```

**You should see:** Hello 10, and no neighbor.

- [ ] Step 16 done, and my result is the same

### Step 17 - R1: Repair 3

On **R1**, tab CLI:

```text
show ip route
            
configure terminal
interface Gi1/0/3
no ip ospf hello-interval
end
```

**You should see:** No `O` routes in the table before the repair.

- [ ] Step 17 done, and my result is the same

### Step 18 - R3: Fault 4: no default route

On **R3**, tab CLI:

```text
configure terminal
router ospf 1
no default-information originate
end
```

- [ ] Step 18 done

### Step 19 - By hand: Wait

Wait 10 seconds.

- [ ] Step 19 done

### Step 20 - R1: See fault 4

On **R1**, tab CLI:

```text
show ip route | include Gateway
            
```

**You should see:** `Gateway of last resort is not set`.

- [ ] Step 20 done, and my result is the same

### Step 21 - R3: Repair 4

On **R3**, tab CLI:

```text
configure terminal
router ospf 1
default-information originate
end
```

- [ ] Step 21 done

### Step 22 - R1: Fault 5: the way back is missing

On **R1**, tab CLI:

```text
configure terminal
router ospf 1
no network 10.20.10.1 0.0.0.0 area 0
end
ping 10.20.50.80
```

**You should see:** 5 of 5. R1 itself reaches the server, so it looks good.

- [ ] Step 22 done, and my result is the same

### Step 23 - R1: Now from the office network

On **R1**, tab CLI. Type `ping` and press Enter. Then answer the questions:

| Question | Your answer |
|---|---|
| `Protocol [ip]` | only Enter |
| `Target IP address` | `10.20.50.80` |
| `Repeat count [5]` | only Enter |
| `Datagram size [100]` | only Enter |
| `Timeout in seconds [2]` | only Enter |
| `Extended commands [n]` | `y` |
| `Source address or interface` | `10.20.10.1` |

Press Enter at all other questions.

**You should see:** 0 of 5. From the office network it fails: R3 does not know the way back.

- [ ] Step 23 done, and my result is the same

### Step 24 - R1: Repair 5

On **R1**, tab CLI:

```text
configure terminal
router ospf 1
network 10.20.10.1 0.0.0.0 area 0
end
```

- [ ] Step 24 done

### Step 25 - SW1: Fault 6: no address is left, and the repair

On **SW1**, tab CLI:

```text
configure terminal
ip dhcp excluded-address 10.20.10.1 10.20.10.254
end
show ip dhcp pool STAFF
            
configure terminal
no ip dhcp excluded-address 10.20.10.1 10.20.10.254
no ip dhcp pool STAFF
ip dhcp pool STAFF
network 10.20.10.0 255.255.255.0
default-router 10.20.10.1
dns-server 10.20.10.70
end
```

**You should see:** 

* `Excluded addresses: 2`. This is the number of lines, not of addresses.
* A PC with DHCP now gets `DHCP request failed.` For the repair, Packet Tracer needs a new pool, so the pool is deleted and typed again.

- [ ] Step 25 done, and my result is the same

### Step 26 - SW1: Fault 7: DNS is blocked for guests

On **SW1**, tab CLI:

```text
configure terminal
ip access-list extended GUEST-IN
5 deny udp any any
end
show ip access-lists GUEST-IN
            
```

**You should see:** Line 5 is at the top, before the permit for DNS.

- [ ] Step 26 done, and my result is the same

### Step 27 - PC3: See fault 7

On **PC3**, Command Prompt:

```text
ping 9.9.9.9
ping example.com
```

**You should see:** The ping to 9.9.9.9 works, the name does not.

- [ ] Step 27 done, and my result is the same

### Step 28 - SW1: Repair 7

On **SW1**, tab CLI:

```text
configure terminal
ip access-list extended GUEST-IN
no 5
end
```

- [ ] Step 28 done

### Step 29 - SW1: Fault 8: port security

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/1
switchport port-security
switchport port-security mac-address 0000.5e00.5399
end
```

- [ ] Step 29 done

### Step 30 - PC1: See fault 8

On **PC1**, Command Prompt:

```text
ping 10.20.10.70
```

**You should see:** 0 of 4.

- [ ] Step 30 done, and my result is the same

### Step 31 - SW1: Repair 8

On **SW1**, tab CLI:

```text
show interfaces status
            
configure terminal
interface Gi1/0/1
no switchport port-security mac-address 0000.5e00.5399
no switchport port-security
shutdown
no shutdown
end
```

**You should see:** Port 1 is `err-disabled`. After the repair, wait 30 seconds, and the ping works.

- [ ] Step 31 done, and my result is the same

### Step 32 - SW2: Fault 9: the admin is not in the list

On **SW2**, tab CLI:

```text
configure terminal
ip access-list standard ADMIN-ONLY
permit 10.20.99.0 0.0.0.255
exit
line vty 0 15
access-class ADMIN-ONLY in
end
show ip access-lists ADMIN-ONLY
            
```

**You should see:** Only 10.20.99.0 may log in.

- [ ] Step 32 done, and my result is the same

### Step 33 - PC1: See fault 9

On **PC1**, Command Prompt:

```text
ssh -l labadmin 10.20.99.2
```

**You should see:** `% Connection refused by remote host`.

- [ ] Step 33 done, and my result is the same

### Step 34 - SW2: Repair 9

On **SW2**, tab CLI:

```text
configure terminal
ip access-list standard ADMIN-ONLY
5 permit host 10.20.10.11
end
show ip access-lists ADMIN-ONLY
            
```

**You should see:** The host 10.20.10.11 is in the list. The login works again.

- [ ] Step 34 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Do the whole lab again, and let a friend choose the fault.
   <details><summary>Hint</summary>Ten minutes for each fault</details>

2. Build it again without this page.
   <details><summary>Hint</summary>Only with the layout and the address table</details>

---

Previous: [Episode 43](../../season-5-operations-and-final-lab/ep43-syslog-and-snmp/README.md) | [All labs](../../README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

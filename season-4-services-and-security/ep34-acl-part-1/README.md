# Episode 34: ACLs, part 1

**Season 4: Services and security** | Level: Medium | 16 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 4.6: Configure and verify IPv4 ACLs, standard and extended, numbered and named

## What you learn

- Write a standard access list, and put it on the right port
- Protect the SSH login of a switch
- Change one line without deleting the list

## Layout

![Layout of the lab, Episode 34](layout.svg)

> The guard is R1, on port 10, in front of the server.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep34-start.pkt](ep34-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **R1** | C9200L-24T-4G |
| **SW1** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC3** | PC-PT |
| **DEB01** | Server-PT |
| **SRV1** | Server-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/24 | R1 | Gi1/0/24 |
| SW1 | Gi1/0/1 | PC1 | Fa0 |
| SW1 | Gi1/0/3 | PC3 | Fa0 |
| SW1 | Gi1/0/5 | DEB01 | Fa0 |
| R1 | Gi1/0/10 | SRV1 | Fa0 |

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
| SW1 | Vlan10 | 10.20.10.1/24 |
| SW1 | Vlan20 | 10.20.20.1/24 |
| SW1 | Vlan99 | 10.20.99.1/24 |
| SW1 | Gi1/0/24 | 10.20.255.1/30 |
| R1 | Gi1/0/24 | 10.20.255.2/30 |
| R1 | Gi1/0/10 | 10.20.50.1/24 |
| R1 | Loopback9 | 9.9.9.9/32 |

</details>

### Good to know

- The word `log` does not exist in a standard access list in Packet Tracer.
- A list that is not used shows no line numbers here. The numbers still work in the commands.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP34.pkt`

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
interface Gi1/0/1
description PC1
switchport mode access
switchport access vlan 10
exit
interface Gi1/0/3
description PC3
switchport mode access
switchport access vlan 20
exit
interface Gi1/0/5
description DEB01
switchport mode access
switchport access vlan 10
exit
interface vlan 10
ip address 10.20.10.1 255.255.255.0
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
interface Gi1/0/24
no switchport
ip address 10.20.255.1 255.255.255.252
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.20.255.2
ip domain name homelabit.local
username labadmin privilege 15 secret LabPass-Change-Me
crypto key generate rsa general-keys modulus 2048

ip ssh version 2
line vty 0 15
transport input ssh
login local
end
```

- [ ] Step 1 done

### Step 2 - R1: Prepare R1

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
interface Gi1/0/24
no switchport
ip address 10.20.255.2 255.255.255.252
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
ip route 10.20.0.0 255.255.0.0 10.20.255.1
end
```

- [ ] Step 2 done

### Step 3 - By hand: Wait

Wait 30 seconds.

- [ ] Step 3 done

### Step 4 - PC1: Before the ACL: all pings work

On **PC1**, Command Prompt:

```text
ping 10.20.50.80
ping 10.20.20.13
```

**You should see:** All pings work. The first ones can be lost.

- [ ] Step 4 done, and my result is the same

### Step 5 - PC3: Before the ACL (guest)

On **PC3**, Command Prompt:

```text
ping 10.20.50.80
```

**You should see:** 4 of 4.

- [ ] Step 5 done, and my result is the same

### Step 6 - R1: Lab 2: protect the servers

On **R1**, tab CLI:

```text
configure terminal
ip access-list standard SERVERS-ONLY-STAFF
remark Guests must not reach the servers
deny 10.20.20.0 0.0.0.255
permit any
exit
interface Gi1/0/10
ip access-group SERVERS-ONLY-STAFF out
end
```

- [ ] Step 6 done

### Step 7 - PC3: The guest is blocked

On **PC3**, Command Prompt:

```text
ping 10.20.50.80
```

**You should see:** `Destination host unreachable` from 10.20.255.2. This is R1, our guard.

- [ ] Step 7 done, and my result is the same

### Step 8 - PC1: Staff still works

On **PC1**, Command Prompt:

```text
ping 10.20.50.80
```

**You should see:** 4 of 4.

- [ ] Step 8 done, and my result is the same

### Step 9 - R1: Count the hits

On **R1**, tab CLI:

```text
show ip access-lists
            
```

**You should see:** Matches at both lines: deny 10.20.20.0 and permit any.

- [ ] Step 9 done, and my result is the same

### Step 10 - SW1: Lab 3: protect the admin access

On **SW1**, tab CLI:

```text
configure terminal
ip access-list standard ADMIN-ONLY
permit 10.20.99.0 0.0.0.255
permit host 10.20.10.11
deny any
exit
line vty 0 15
access-class ADMIN-ONLY in
end
```

- [ ] Step 10 done

### Step 11 - PC1: The admin may enter (password LabPass-Change-Me, then type exit)

On **PC1**, Command Prompt:

```text
ssh -l labadmin 10.20.10.1
```

**You should see:** You see `SW1#`.

- [ ] Step 11 done, and my result is the same

### Step 12 - PC3: The guest may not

On **PC3**, Command Prompt:

```text
ssh -l labadmin 10.20.20.1
```

**You should see:** `% Connection refused by remote host`.

- [ ] Step 12 done, and my result is the same

### Step 13 - SW1: See it

On **SW1**, tab CLI:

```text
show ip access-lists
            
```

**You should see:** Matches at `permit host 10.20.10.11` and at `deny any`.

- [ ] Step 13 done, and my result is the same

### Step 14 - R1: Numbered list, and change one line

On **R1**, tab CLI:

```text
configure terminal
access-list 17 deny 10.20.20.0 0.0.0.255
access-list 17 permit any
ip access-list standard 17
no 10
10 deny 10.20.30.0 0.0.0.255
end
show ip access-lists 17
            
```

**You should see:** The new line `deny 10.20.30.0` is at the first place.

- [ ] Step 14 done, and my result is the same

### Step 15 - R1: Lab 4: the order is wrong

On **R1**, tab CLI:

```text
configure terminal
ip access-list standard SERVER-IN
deny host 10.20.10.11
permit 10.20.10.0 0.0.0.255
deny host 10.20.10.12
end
show ip access-lists SERVER-IN
            
```

**You should see:** The line `deny host 10.20.10.12` is behind the permit for the whole network. So it never works.

- [ ] Step 15 done, and my result is the same

### Step 16 - R1: Repair it

On **R1**, tab CLI:

```text
configure terminal
ip access-list standard SERVER-IN
no 10
no 30
15 deny host 10.20.10.12
end
show ip access-lists SERVER-IN
            
```

**You should see:** Now the deny line is before the permit line.

- [ ] Step 16 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Play the router: take 10 addresses, and decide permit or deny.
   <details><summary>Hint</summary>On paper, then test it</details>

2. Put a new line between 20 and 30.
   <details><summary>Hint</summary>Without deleting the list</details>

---

Previous: [Episode 33](../../season-4-services-and-security/ep33-nat-and-pat/README.md) | [All labs](../../README.md) | Next: [Episode 35](../../season-4-services-and-security/ep35-acl-part-2/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

# Episode 33: NAT and PAT

**Season 4: Services and security** | Level: Medium | 18 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 4.3: Configure NAT / PAT on IOS XE routers

## What you learn

- Translate one address (static NAT), a pool (dynamic NAT) and many PCs to one address (PAT)
- Read the translation table
- Find two faults: wrong side, missing network

## Layout

![Layout of the lab, Episode 33](layout.svg)

> Left: inside, private. Right: outside, public.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep33-start.pkt](ep33-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **R1** | 4331 |
| **SW1** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC9** | PC-PT |
| **SRV1** | Server-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| R1 | Gi0/0/1 | SW1 | Gi1/0/24 |
| R1 | Gi0/0/0 | PC9 | Fa0 |
| SW1 | Gi1/0/1 | PC1 | Fa0 |
| SW1 | Gi1/0/10 | SRV1 | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | 10.20.10.1 |
| **SRV1** | 10.20.10.80 | 255.255.255.0 | 10.20.10.1 |
| **PC9** | 203.0.113.50 | 255.255.255.0 | no gateway |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| R1 | Gi0/0/1 | 10.20.10.1/24 |
| R1 | Gi0/0/0 | 203.0.113.2/24 |

</details>

### Good to know

- PC9 has **no gateway** on purpose. A host on the internet does not know the way to your private network. Without this, the two faults do not show.
- In the extended ping, type the long port name: `GigabitEthernet0/0/1`.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP33.pkt`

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
interface Gi0/0/1
ip address 10.20.10.1 255.255.255.0
no shutdown
exit
interface Gi0/0/0
ip address 203.0.113.2 255.255.255.0
no shutdown
exit
interface Gi0/0/1
ip nat inside
interface Gi0/0/0
ip nat outside
end
```

- [ ] Step 2 done

### Step 3 - R1: Lab 1: static NAT

On **R1**, tab CLI:

```text
configure terminal
ip nat inside source static 10.20.10.80 203.0.113.10
ip nat inside source static tcp 10.20.10.80 443 203.0.113.2 443
end
show ip nat translations
            
```

**You should see:** Two static lines are in the table.

- [ ] Step 3 done, and my result is the same

### Step 4 - By hand: Wait

Wait 30 seconds.

- [ ] Step 4 done

### Step 5 - PC9: From outside to the server

On **PC9**, Command Prompt:

```text
ping 203.0.113.10
```

**You should see:** 4 of 4, the first one can be lost. PC9 reaches the server with the public address 203.0.113.10.

- [ ] Step 5 done, and my result is the same

### Step 6 - R1: Lab 2: a pool

On **R1**, tab CLI:

```text
configure terminal
ip access-list standard NAT-USERS
permit 10.20.10.0 0.0.0.255
exit
ip nat pool PUBLIC 203.0.113.20 203.0.113.29 netmask 255.255.255.0
ip nat inside source list NAT-USERS pool PUBLIC
end
```

- [ ] Step 6 done

### Step 7 - PC1: Go outside

On **PC1**, Command Prompt:

```text
ping 203.0.113.50
```

**You should see:** 4 of 4.

- [ ] Step 7 done, and my result is the same

### Step 8 - R1: See the pool. Then lab 3: PAT

On **R1**, tab CLI:

```text
show ip nat translations
            
clear ip nat translation *
configure terminal
no ip nat inside source list NAT-USERS pool PUBLIC
ip nat inside source list NAT-USERS interface Gi0/0/0 overload
end
```

**You should see:** PC1 uses 203.0.113.20, the first address of the pool.

- [ ] Step 8 done, and my result is the same

### Step 9 - PC1: Go outside again

On **PC1**, Command Prompt:

```text
ping 203.0.113.50
```

**You should see:** 4 of 4.

- [ ] Step 9 done, and my result is the same

### Step 10 - R1: See PAT

On **R1**, tab CLI:

```text
show ip nat translations
            
show ip nat statistics
            
```

**You should see:** PC1 uses 203.0.113.2 now. This is the address of the router port.

- [ ] Step 10 done, and my result is the same

### Step 11 - R1: Fault 1: inside and outside are exchanged

On **R1**, tab CLI:

```text
configure terminal
interface Gi0/0/1
no ip nat inside
ip nat outside
interface Gi0/0/0
no ip nat outside
ip nat inside
end
clear ip nat translation *
show ip nat statistics
            
```

**You should see:** The table is empty.

- [ ] Step 11 done, and my result is the same

### Step 12 - PC1: See fault 1

On **PC1**, Command Prompt:

```text
ping 203.0.113.50
```

**You should see:** 0 of 4.

- [ ] Step 12 done, and my result is the same

### Step 13 - R1: Repair it. Fault 2: a network is missing in the list

On **R1**, tab CLI:

```text
configure terminal
interface Gi0/0/1
no ip nat outside
ip nat inside
interface Gi0/0/0
no ip nat inside
ip nat outside
exit
ip access-list standard NAT-USERS
no permit 10.20.10.0 0.0.0.255
permit 10.20.99.0 0.0.0.255
end
show ip access-lists NAT-USERS
            
```

**You should see:** The list has only the network 10.20.99.0.

- [ ] Step 13 done, and my result is the same

### Step 14 - PC1: See fault 2

On **PC1**, Command Prompt:

```text
ping 203.0.113.50
```

**You should see:** 0 of 4.

- [ ] Step 14 done, and my result is the same

### Step 15 - R1: Repair it, and look at the table

On **R1**, tab CLI:

```text
configure terminal
ip access-list standard NAT-USERS
permit 10.20.10.0 0.0.0.255
end
show running-config | include ip nat inside source
            
clear ip nat translation *
show ip nat translations
            
```

**You should see:** Only the two static lines, because we emptied the table.

- [ ] Step 15 done, and my result is the same

### Step 16 - PC1: It works again

On **PC1**, Command Prompt:

```text
ping 203.0.113.50
```

**You should see:** 4 of 4.

- [ ] Step 16 done, and my result is the same

### Step 17 - R1: The counters

On **R1**, tab CLI:

```text
show ip nat translations
            
show ip access-lists NAT-USERS
            
```

**You should see:** PC1 with 203.0.113.2 in the table, and matches in the list.

- [ ] Step 17 done, and my result is the same

### Step 18 - R1: Ping from the inside port

On **R1**, tab CLI. Type `ping` and press Enter. Then answer the questions:

| Question | Your answer |
|---|---|
| `Protocol [ip]` | only Enter |
| `Target IP address` | `203.0.113.50` |
| `Repeat count [5]` | only Enter |
| `Datagram size [100]` | only Enter |
| `Timeout in seconds [2]` | only Enter |
| `Extended commands [n]` | `y` |
| `Source address or interface` | `GigabitEthernet0/0/1` |

Press Enter at all other questions.

**You should see:** 5 of 5 from the inside port.

- [ ] Step 18 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Add PC2, and ping from both PCs at the same time.
   <details><summary>Hint</summary>What is different in the table?</details>

2. Explain the four names to a friend: inside local, inside global, outside local, outside global.
   <details><summary>Hint</summary>With your own drawing</details>

---

Previous: [Episode 32](../../season-4-services-and-security/ep32-dns-records/README.md) | [All labs](../../README.md) | Next: [Episode 34](../../season-4-services-and-security/ep34-acl-part-1/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

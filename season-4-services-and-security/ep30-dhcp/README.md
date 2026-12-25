# Episode 30: DHCP

**Season 4: Services and security** | Level: Medium | 20 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 1.7: Troubleshoot DHCPv4 client, server and relay on IOS devices

## What you learn

- Make DHCP pools on a switch
- Use a relay to a DHCP server in another network
- Make a router a DHCP client
- Find three faults: wrong gateway, empty pool, wrong VLAN

## Layout

![Layout of the lab, Episode 30](layout.svg)

> Left: SW1 is the server. Right: R1 is the client.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep30-start.pkt](ep30-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **R1** | 4331 |
| **ISP** | 4331 |
| **SW1** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC3** | PC-PT |
| **SRV1** | Server-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/1 | PC1 | Fa0 |
| SW1 | Gi1/0/3 | PC3 | Fa0 |
| SW1 | Gi1/0/10 | SRV1 | Fa0 |
| R1 | Gi0/0/0 | ISP | Gi0/0/0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | DHCP | - | - |
| **PC3** | DHCP | - | - |
| **SRV1** | 10.20.50.80 | 255.255.255.0 | 10.20.50.1 |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Vlan10 | 10.20.10.1/24 |
| SW1 | Vlan20 | 10.20.20.1/24 |
| SW1 | Vlan50 | 10.20.50.1/24 |
| ISP | Gi0/0/0 | 203.0.113.1/24 |
| R1 | Gi0/0/0 | DHCP |

</details>

### Good to know

- After a full pool, delete the pool and make it new. In Packet Tracer, removing the excluded line alone is not enough.
- At the end, the relay is still on in VLAN 20. So PC3 gets its address from SRV1.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP30.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare SW1 with two pools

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
vlan 50
name Servers
exit
vlan 10
name Staff
exit
vlan 20
name Guests
exit
interface Gi1/0/1
description Staff PC
switchport mode access
switchport access vlan 10
exit
interface Gi1/0/3
description Guest PC
switchport mode access
switchport access vlan 20
exit
interface Gi1/0/10
description SRV1
switchport mode access
switchport access vlan 50
exit
interface vlan 10
ip address 10.20.10.1 255.255.255.0
no shutdown
exit
interface vlan 20
ip address 10.20.20.1 255.255.255.0
no shutdown
exit
interface vlan 50
ip address 10.20.50.1 255.255.255.0
no shutdown
exit
ip dhcp excluded-address 10.20.10.1 10.20.10.20
ip dhcp excluded-address 10.20.20.1 10.20.20.20
ip dhcp pool STAFF
network 10.20.10.0 255.255.255.0
default-router 10.20.10.1
dns-server 10.20.10.70
domain-name homelabit.local
lease 1
exit
ip dhcp pool GUEST
network 10.20.20.0 255.255.255.0
default-router 10.20.20.1
dns-server 9.9.9.9
lease 0 4
end
```

- [ ] Step 1 done

### Step 2 - By hand: Wait

Wait 30 seconds.

- [ ] Step 2 done

### Step 3 - PC1: Ask for an address

On **PC1**, Command Prompt:

```text
ipconfig /renew
ipconfig /all
```

**You should see:** PC1 gets 10.20.10.21, gateway 10.20.10.1, DNS 10.20.10.70.

- [ ] Step 3 done, and my result is the same

### Step 4 - PC3: Ask for an address

On **PC3**, Command Prompt:

```text
ipconfig /renew
```

**You should see:** PC3 gets 10.20.20.21.

- [ ] Step 4 done, and my result is the same

### Step 5 - SW1: Look at the server

On **SW1**, tab CLI:

```text
show ip dhcp binding
            
show ip dhcp pool STAFF
            
show ip dhcp pool
            
show ip dhcp conflict
            
```

**You should see:** Two entries: 10.20.10.21 and 10.20.20.21.

- [ ] Step 5 done, and my result is the same

### Step 6 - By hand: A DHCP server on SRV1

On SRV1, tab Services, **DHCP** on. Add two pools:

| Pool | Gateway | DNS | Start address | Mask | Users |
|---|---|---|---|---|---|
| STAFF | 10.20.10.1 | 10.20.10.70 | 10.20.10.100 | 255.255.255.0 | 50 |
| GUEST | 10.20.20.1 | 9.9.9.9 | 10.20.20.100 | 255.255.255.0 | 50 |

- [ ] Step 6 done

### Step 7 - SW1: Relay

On **SW1**, tab CLI:

```text
configure terminal
no ip dhcp pool STAFF
no ip dhcp pool GUEST
interface vlan 10
ip helper-address 10.20.50.80
interface vlan 20
ip helper-address 10.20.50.80
end
show ip interface vlan 10 | include elper
            
ping 10.20.50.80
```

**You should see:** `Helper address is 10.20.50.80`. The ping to the server works, the first one can be lost.

- [ ] Step 7 done, and my result is the same

### Step 8 - PC1: The address comes from far away

On **PC1**, Command Prompt:

```text
ipconfig /release
ipconfig /renew
```

**You should see:** PC1 gets 10.20.10.100. This address comes from SRV1, over the relay.

- [ ] Step 8 done, and my result is the same

### Step 9 - ISP: The provider

On **ISP**, tab CLI:

```text
enable
configure terminal
hostname ISP
no ip domain lookup
line console 0
logging synchronous
exec-timeout 0 0
exit
interface Gi0/0/0
ip address 203.0.113.1 255.255.255.0
no shutdown
exit
ip dhcp excluded-address 203.0.113.1 203.0.113.19
ip dhcp pool WAN
network 203.0.113.0 255.255.255.0
default-router 203.0.113.1
end
```

- [ ] Step 9 done

### Step 10 - R1: A router as a client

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
interface Gi0/0/0
ip address dhcp
no shutdown
end
```

- [ ] Step 10 done

### Step 11 - By hand: Wait

Wait 20 seconds.

- [ ] Step 11 done

### Step 12 - R1: Did it get an address?

On **R1**, tab CLI:

```text
show ip interface brief
            
show ip route
            
```

**You should see:** R1 has 203.0.113.20 with the method `DHCP`, and a default route `S*`.

- [ ] Step 12 done, and my result is the same

### Step 13 - SW1: Fault 1: wrong gateway in the pool

On **SW1**, tab CLI:

```text
configure terminal
interface vlan 10
no ip helper-address 10.20.50.80
exit
ip dhcp pool STAFF
network 10.20.10.0 255.255.255.0
default-router 10.20.10.254
end
show running-config | section dhcp
            
```

- [ ] Step 13 done

### Step 14 - PC1: See fault 1

On **PC1**, Command Prompt:

```text
ipconfig /release
ipconfig /renew
ping 10.20.20.1
```

**You should see:** PC1 gets the wrong gateway 10.20.10.254. The ping: 0 of 4.

- [ ] Step 14 done, and my result is the same

### Step 15 - SW1: Repair it. Fault 2: no address is left

On **SW1**, tab CLI:

```text
configure terminal
ip dhcp pool STAFF
default-router 10.20.10.1
exit
ip dhcp excluded-address 10.20.10.1 10.20.10.254
end
```

- [ ] Step 15 done

### Step 16 - PC1: See fault 2

On **PC1**, Command Prompt:

```text
ipconfig /release
ipconfig /renew
```

**You should see:** `DHCP request failed.`

- [ ] Step 16 done, and my result is the same

### Step 17 - SW1: Repair it. Fault 3: wrong VLAN

On **SW1**, tab CLI:

```text
show ip dhcp pool STAFF
            
configure terminal
no ip dhcp excluded-address 10.20.10.1 10.20.10.254
no ip dhcp pool STAFF
ip dhcp pool STAFF
network 10.20.10.0 255.255.255.0
default-router 10.20.10.1
dns-server 10.20.10.70
exit
interface Gi1/0/3
switchport access vlan 10
end
show interfaces status
            
```

**You should see:** 

* `Excluded addresses` counts the lines, not the addresses. So a full pool is hard to see here.
* Port 3 is in VLAN 10 now.

- [ ] Step 17 done, and my result is the same

### Step 18 - By hand: Wait

Wait 30 seconds.

- [ ] Step 18 done

### Step 19 - PC3: See fault 3

On **PC3**, Command Prompt:

```text
ipconfig /release
ipconfig /renew
```

**You should see:** PC3 gets an address that starts with 10.20.10: the wrong network.

- [ ] Step 19 done, and my result is the same

### Step 20 - SW1: Repair it

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/3
switchport access vlan 20
exit
ip dhcp pool GUEST
network 10.20.20.0 255.255.255.0
default-router 10.20.20.1
end
```

**You should see:** Wait 30 seconds, and renew on PC3. It gets an address that starts with 10.20.20 again.

- [ ] Step 20 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Make a pool for VLAN 30, for the phones.
   <details><summary>Hint</summary>Leave .1 to .20 free</details>

2. Forget excluded-address on purpose.
   <details><summary>Hint</summary>What happens after a renew?</details>

---

Previous: [Episode 29](../../season-3-ip-routing/ep29-hsrp-and-vrrp/README.md) | [All labs](../../README.md) | Next: [Episode 31](../../season-4-services-and-security/ep31-slaac-and-dhcpv6/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

# Episode 35: ACLs, part 2

**Season 4: Services and security** | Level: Hard | 13 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 4.6: Configure and verify IPv4 ACLs, standard and extended, numbered and named

## What you learn

- Write extended access lists with ports
- Give guests DHCP, DNS and the internet, and nothing else
- Open only one door to a server

## Layout

![Layout of the lab, Episode 35](layout.svg)

> Guests: SW1 is the guard. Server: R1 is the guard.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep35-start.pkt](ep35-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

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
| **PC3** | DHCP | - | - | - |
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

- Packet Tracer writes `bootps` for port 67 and `domain` for port 53.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP35.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare SW1 with DHCP for guests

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
configure terminal
ip dhcp excluded-address 10.20.20.1 10.20.20.12
ip dhcp pool GUEST
network 10.20.20.0 255.255.255.0
default-router 10.20.20.1
dns-server 10.20.10.70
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

### Step 3 - By hand: The servers

- DEB01, tab Services: **DNS** on. Add an A record: `example.com` = `9.9.9.9`.
- SRV1, tab Services: **HTTP** on, **HTTPS** on.

- [ ] Step 3 done

### Step 4 - SW1: Lab 2: guests may use only the internet

On **SW1**, tab CLI:

```text
configure terminal
ip access-list extended GUEST-IN
remark 1 DHCP, 2 DNS, 3 no internal, 4 internet
permit udp any any eq 67
permit udp 10.20.20.0 0.0.0.255 host 10.20.10.70 eq 53
permit tcp 10.20.20.0 0.0.0.255 host 10.20.10.70 eq 53
deny ip any 10.20.0.0 0.0.255.255 log
permit ip 10.20.20.0 0.0.0.255 any
exit
interface vlan 20
ip access-group GUEST-IN in
end
show ip access-lists GUEST-IN
            
```

- [ ] Step 4 done

### Step 5 - By hand: Wait

Wait 30 seconds.

- [ ] Step 5 done

### Step 6 - PC3: Test as a guest

On **PC3**, Command Prompt:

```text
ipconfig /renew
nslookup example.com
ping 9.9.9.9
ping 10.20.10.11
ssh -l labadmin 10.20.20.1
```

**You should see:** 

* PC3 gets 10.20.20.13. The name works, and the ping to 9.9.9.9 works (the first one can be lost).
* The ping to 10.20.10.11 fails: `Destination host unreachable`. SSH fails too: `Connection timed out`.

- [ ] Step 6 done, and my result is the same

### Step 7 - SW1: Count the hits

On **SW1**, tab CLI:

```text
show ip access-lists GUEST-IN
            
```

**You should see:** Matches at the deny line. This is the guest who tried to go inside.

- [ ] Step 7 done, and my result is the same

### Step 8 - R1: Lab 3: only one port to the server

On **R1**, tab CLI:

```text
configure terminal
ip access-list extended TO-SERVER
permit tcp 10.20.0.0 0.0.255.255 host 10.20.50.80 eq 443
permit tcp 10.20.99.0 0.0.0.255 host 10.20.50.80 eq 22
permit icmp 10.20.0.0 0.0.255.255 host 10.20.50.80 echo
exit
ip access-list extended FROM-SERVER
permit tcp host 10.20.50.80 any established
permit icmp host 10.20.50.80 any echo-reply
exit
interface Gi1/0/10
ip access-group TO-SERVER out
ip access-group FROM-SERVER in
end
```

- [ ] Step 8 done

### Step 9 - PC1: Test as staff

On **PC1**, Command Prompt:

```text
ping 10.20.50.80
```

**You should see:** 4 of 4, the first one can be lost.

- [ ] Step 9 done, and my result is the same

### Step 10 - By hand: The browser on PC1

On PC1: Desktop, Web Browser.

1. `https://10.20.50.80` should open.
2. `http://10.20.50.80` should not open.

**You should see:** HTTPS opens the page. HTTP shows nothing.

- [ ] Step 10 done, and my result is the same

### Step 11 - SW1: Fault: DNS over UDP is forgotten

On **SW1**, tab CLI:

```text
configure terminal
ip access-list extended GUEST-IN
no permit udp 10.20.20.0 0.0.0.255 host 10.20.10.70 eq 53
end
show ip access-lists GUEST-IN
            
```

- [ ] Step 11 done

### Step 12 - PC3: See the fault

On **PC3**, Command Prompt:

```text
nslookup example.com
ping 9.9.9.9
```

**You should see:** `DNS request timed out`, but the ping to 9.9.9.9 works. The guest says: "the internet is down". It is only DNS.

- [ ] Step 12 done, and my result is the same

### Step 13 - SW1: Repair it

On **SW1**, tab CLI:

```text
configure terminal
ip access-list extended GUEST-IN
15 permit udp 10.20.20.0 0.0.0.255 host 10.20.10.70 eq 53
end
show ip access-lists GUEST-IN
            
```

**You should see:** The line is back at the right place. The name works again on PC3.

- [ ] Step 13 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Write a list for the phones, VLAN 30.
   <details><summary>Hint</summary>Only DHCP, DNS and the phone server</details>

2. Read three lines aloud, in normal English.
   <details><summary>Hint</summary>"The guests may ..."</details>

---

Previous: [Episode 34](../../season-4-services-and-security/ep34-acl-part-1/README.md) | [All labs](../../README.md) | Next: [Episode 36](../../season-4-services-and-security/ep36-ssh-and-aaa/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

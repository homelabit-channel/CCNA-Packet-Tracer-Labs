# Episode 10: My PC has no network

**Season 1: Foundations** | Level: Easy | 9 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 1.6: Troubleshoot wired and wireless client connectivity: Windows, macOS, Linux

## What you learn

- Use five checks in a fixed order: address, gateway, internet, name, website
- Recognize a wrong DNS server
- Recognize a wrong gateway

## Layout

![Layout of the lab, Episode 10](layout.svg)

> Test from the left to the right: PC, gateway, internet, name.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep10-start.pkt](ep10-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **R1** | 4331 |
| **SW1** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **DEB01** | Server-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/1 | PC1 | Fa0 |
| SW1 | Gi1/0/2 | DEB01 | Fa0 |
| SW1 | Gi1/0/24 | R1 | Gi0/0/0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | DHCP | - | - |
| **DEB01** | 10.20.10.70 | 255.255.255.0 | 10.20.10.1 |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Vlan1 | 10.20.10.1/24 |
| SW1 | Gi1/0/24 | 203.0.113.2/24 |
| R1 | Gi0/0/0 | 203.0.113.1/24 |
| R1 | Loopback9 | 9.9.9.9/32 |

</details>

### Good to know

- 9.9.9.9 is only a loopback address on R1 in this lab. It is not the real internet.
- On PC1 with the wrong DNS server, `nslookup` waits a long time before it stops.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP10.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Gateway and DHCP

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
interface vlan 1
ip address 10.20.10.1 255.255.255.0
no shutdown
exit
interface Gi1/0/24
no switchport
ip address 203.0.113.2 255.255.255.0
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip dhcp excluded-address 10.20.10.1 10.20.10.20
ip dhcp excluded-address 10.20.10.70
ip dhcp pool LAB
network 10.20.10.0 255.255.255.0
default-router 10.20.10.1
dns-server 10.20.10.70
end
```

- [ ] Step 1 done

### Step 2 - R1: The internet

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
ip address 203.0.113.1 255.255.255.0
no shutdown
exit
interface Loopback9
ip address 9.9.9.9 255.255.255.255
exit
ip route 10.20.10.0 255.255.255.0 203.0.113.2
end
```

- [ ] Step 2 done

### Step 3 - By hand: DNS on DEB01

On DEB01, tab Services: **DNS** on. Add an A record: `example.com` = `9.9.9.9`.

- [ ] Step 3 done

### Step 4 - PC1: The five checks

On **PC1**, Command Prompt:

```text
ipconfig /release
ipconfig /renew
ipconfig /all
ping 10.20.10.1
ping 9.9.9.9
tracert 9.9.9.9
nslookup example.com
ping example.com
```

**You should see:** 

* PC1 gets 10.20.10.21, gateway 10.20.10.1, DNS 10.20.10.70. All five checks work.
* `tracert` shows 2 lines: 10.20.10.1 and 9.9.9.9. The first ping to 9.9.9.9 can be lost.

- [ ] Step 4 done, and my result is the same

### Step 5 - By hand: Fault 1: wrong DNS server

On PC1: Desktop, IP Configuration, **Static**. Address `10.20.10.11`, mask `255.255.255.0`, gateway `10.20.10.1`, DNS `10.20.10.250`.

- [ ] Step 5 done

### Step 6 - PC1: See fault 1

On **PC1**, Command Prompt:

```text
ping 9.9.9.9
ping example.com
```

**You should see:** 

* The ping to 9.9.9.9 works. The ping to the name fails: `Ping request could not find host example.com`.
* So the network is fine, and only the name is the problem.

- [ ] Step 6 done, and my result is the same

### Step 7 - By hand: Fault 2: wrong gateway

Change the gateway of PC1 to `10.20.10.99`.

- [ ] Step 7 done

### Step 8 - PC1: See fault 2

On **PC1**, Command Prompt:

```text
ping 10.20.10.1
ping 9.9.9.9
```

**You should see:** The ping to 10.20.10.1 works, because it is in the same network. The ping to 9.9.9.9 fails, 0 of 4.

- [ ] Step 8 done, and my result is the same

### Step 9 - By hand: Repair it

Set PC1 to DHCP again. All five checks work.

- [ ] Step 9 done

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Ask a friend to break one setting on PC1.
   <details><summary>Hint</summary>Find it with the five checks, and take the time</details>

2. Write your own checklist on one page.
   <details><summary>Hint</summary>Five checks, with the commands for your system</details>

---

Previous: [Episode 09](../../season-1-foundations/ep09-packets-and-ports/README.md) | [All labs](../../README.md) | Next: [Episode 11](../../season-1-foundations/ep11-troubleshooting-toolkit/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

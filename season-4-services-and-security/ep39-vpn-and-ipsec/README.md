# Episode 39: VPN and IPsec

**Season 4: Services and security** | Level: Hard | 11 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 4.5: Describe IPsec for remote access and site-to-site VPN

## What you learn

- Switch on the security license of a router
- Build a site-to-site VPN with IPsec
- Read the tunnel, and find the ESP header

## Layout

![Layout of the lab, Episode 39](layout.svg)

> The tunnel protects only the line between R1 and R2.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep39-start.pkt](ep39-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **R1** | 4331 |
| **R2** | 4331 |
| **PC1** | PC-PT |
| **PC2** | PC-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| R1 | Gi0/0/0 | R2 | Gi0/0/0 |
| R1 | Gi0/0/1 | PC1 | Fa0 |
| R2 | Gi0/0/1 | PC2 | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | 10.20.10.1 |
| **PC2** | 10.20.40.11 | 255.255.255.0 | 10.20.40.1 |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| R1 | Gi0/0/0 | 203.0.113.2/24 |
| R1 | Gi0/0/1 | 10.20.10.1/24 |
| R2 | Gi0/0/0 | 203.0.113.3/24 |
| R2 | Gi0/0/1 | 10.20.40.1/24 |

</details>

### Good to know

- **Only for learning.** Packet Tracer knows only the old way: IKEv1, SHA-1 and group 5. In a real network, use IKEv2 and SHA-256 or better.
- `LabKey-Change-Me` is an example key.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP39.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - R1: Prepare R1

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
ip address 203.0.113.2 255.255.255.0
no shutdown
exit
interface Gi0/0/1
ip address 10.20.10.1 255.255.255.0
no shutdown
end
```

- [ ] Step 1 done

### Step 2 - R2: Prepare R2

On **R2**, tab CLI:

```text
enable
configure terminal
hostname R2
no ip domain lookup
line console 0
logging synchronous
exec-timeout 0 0
exit
interface Gi0/0/0
ip address 203.0.113.3 255.255.255.0
no shutdown
exit
interface Gi0/0/1
ip address 10.20.40.1 255.255.255.0
no shutdown
end
```

- [ ] Step 2 done

### Step 3 - R1: Security license on R1

On **R1**, tab CLI:

```text
configure terminal
license boot level securityk9
```

**You should see:** No question comes. The license is active after the restart.

- [ ] Step 3 done, and my result is the same

### Step 4 - By hand: Restart R1

On R1, type these lines. Press Enter at the questions.

```text
end
copy running-config startup-config
reload
```
The restart takes about 20 seconds.

- [ ] Step 4 done

### Step 5 - R2: Security license on R2

On **R2**, tab CLI:

```text
configure terminal
license boot level securityk9
```

- [ ] Step 5 done

### Step 6 - By hand: Restart R2

Do the same on R2.

```text
end
copy running-config startup-config
reload
```

- [ ] Step 6 done

### Step 7 - R1: The VPN on R1

On **R1**, tab CLI:

```text
configure terminal
crypto isakmp policy 10
encryption aes 256
hash sha
authentication pre-share
group 5
exit
crypto isakmp key LabKey-Change-Me address 203.0.113.3
crypto ipsec transform-set OLD esp-aes 256 esp-sha-hmac
ip access-list extended VPN-NETS
permit ip 10.20.10.0 0.0.0.255 10.20.40.0 0.0.0.255
exit
crypto map MAP 10 ipsec-isakmp
set peer 203.0.113.3
set transform-set OLD
match address VPN-NETS
exit
interface Gi0/0/0
crypto map MAP
exit
ip route 10.20.40.0 255.255.255.0 203.0.113.3
end
```

- [ ] Step 7 done

### Step 8 - R2: The VPN on R2

On **R2**, tab CLI:

```text
configure terminal
crypto isakmp policy 10
encryption aes 256
hash sha
authentication pre-share
group 5
exit
crypto isakmp key LabKey-Change-Me address 203.0.113.2
crypto ipsec transform-set OLD esp-aes 256 esp-sha-hmac
ip access-list extended VPN-NETS
permit ip 10.20.40.0 0.0.0.255 10.20.10.0 0.0.0.255
exit
crypto map MAP 10 ipsec-isakmp
set peer 203.0.113.2
set transform-set OLD
match address VPN-NETS
exit
interface Gi0/0/0
crypto map MAP
exit
ip route 10.20.10.0 255.255.255.0 203.0.113.2
end
```

- [ ] Step 8 done

### Step 9 - PC1: Send something. The first 3 pings can be lost

On **PC1**, Command Prompt:

```text
ping 10.20.40.11
tracert 10.20.40.11
```

**You should see:** The first 3 pings can be lost, while the tunnel starts. Type the ping again: 4 of 4.

- [ ] Step 9 done, and my result is the same

### Step 10 - R1: Read the tunnel

On **R1**, tab CLI:

```text
show crypto isakmp sa
            
show crypto ipsec sa
            
```

**You should see:** `QM_IDLE` and `ACTIVE`. The counters encaps and decaps are not zero.

- [ ] Step 10 done, and my result is the same

### Step 11 - By hand: Look inside

1. Click **Simulation**. Leave all filters on.
2. Ping from PC1 to PC2.
3. Open the packet between R1 and R2: protocol 50, ESP.

**You should see:** Outside: 203.0.113.2 and 203.0.113.3. The addresses 10.20.10.11 and 10.20.40.11 are inside.

- [ ] Step 11 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Draw a packet in tunnel mode and in transport mode.
   <details><summary>Hint</summary>Where is the old address?</details>

2. Change the key on R2 only, save, and restart both routers.
   <details><summary>Hint</summary>What does show crypto isakmp sa say?</details>

---

Previous: [Episode 36](../../season-4-services-and-security/ep36-ssh-and-aaa/README.md) | [All labs](../../README.md) | Next: [Episode 40](../../season-4-services-and-security/ep40-port-security/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

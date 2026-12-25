# Episode 11: Troubleshooting toolkit

**Season 1: Foundations** | Level: Medium | 9 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 2.4: show commands and logs, ping, extended ping, traceroute, packet captures

## What you learn

- Use show, logs, ping, traceroute and a capture port
- Use the extended ping with its questions
- Read what the switch already knows

## Layout

![Layout of the lab, Episode 11](layout.svg)

> SW1 is in the middle. Start there.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep11-start.pkt](ep11-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **R1** | 4331 |
| **SW1** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC2** | PC-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/1 | PC1 | Fa0 |
| SW1 | Gi1/0/24 | PC2 | Fa0 |
| SW1 | Gi1/0/23 | R1 | Gi0/0/1 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | 10.20.10.1 |
| **PC2** | 10.20.10.12 | 255.255.255.0 | 10.20.10.1 |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Vlan1 | 10.20.10.1/24 |
| SW1 | Gi1/0/23 | 203.0.113.2/24 |
| R1 | Gi0/0/1 | 203.0.113.1/24 |
| R1 | Loopback9 | 9.9.9.9/32 |

</details>

### Good to know

- The extended ping works only with the questions. `ping ... source ... repeat ...` in one line does not exist here.
- The DF bit is not supported in Packet Tracer.
- The uptime and the CRC counters are not real values.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP11.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare the switch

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
interface Gi1/0/1
description PC1
interface Gi1/0/24
description PC2 capture
exit
interface vlan 1
ip address 10.20.10.1 255.255.255.0
no shutdown
exit
interface Gi1/0/23
no switchport
ip address 203.0.113.2 255.255.255.0
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 203.0.113.1
logging buffered 64000
service timestamps log datetime msec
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
interface Gi0/0/1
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

### Step 3 - SW1: Tool 1: show

On **SW1**, tab CLI:

```text
show interfaces status
            
show ip interface brief | include Vlan
            
show cdp neighbors
            
show version | include uptime
            
```

**You should see:** `show cdp neighbors` shows R1 with the platform ISR4300.

- [ ] Step 3 done, and my result is the same

### Step 4 - SW1: Tool 2: the logs

On **SW1**, tab CLI:

```text
terminal monitor
configure terminal
interface Gi1/0/1
shutdown
no shutdown
end
show logging | include GigabitEthernet1/0/1
            
```

**You should see:** The log shows port 1 down and up again.

- [ ] Step 4 done, and my result is the same

### Step 5 - SW1: Tool 3: ping

On **SW1**, tab CLI:

```text
ping 10.20.10.11
```

**You should see:** 4 of 5, the first one can be lost (`.!!!!`). Wait 30 seconds first, because step 4 closed the port.

- [ ] Step 5 done, and my result is the same

### Step 6 - SW1: Tool 3: the extended ping, with questions

On **SW1**, tab CLI. Type `ping` and press Enter. Then answer the questions:

| Question | Your answer |
|---|---|
| `Protocol [ip]` | only Enter |
| `Target IP address` | `10.20.10.11` |
| `Repeat count [5]` | `100` |
| `Datagram size [100]` | only Enter |
| `Timeout in seconds [2]` | only Enter |
| `Extended commands [n]` | `y` |
| `Source address or interface` | `10.20.10.1` |

Press Enter at all other questions.

**You should see:** 100 of 100.

- [ ] Step 6 done, and my result is the same

### Step 7 - SW1: Tool 3: big packets

On **SW1**, tab CLI. Type `ping` and press Enter. Then answer the questions:

| Question | Your answer |
|---|---|
| `Protocol [ip]` | only Enter |
| `Target IP address` | `10.20.10.11` |
| `Repeat count [5]` | only Enter |
| `Datagram size [100]` | `1500` |
| `Timeout in seconds [2]` | only Enter |
| `Extended commands [n]` | only Enter |

Press Enter at all other questions.

**You should see:** 5 of 5 with 1500 bytes.

- [ ] Step 7 done, and my result is the same

### Step 8 - PC1: Tool 4: traceroute

On **PC1**, Command Prompt:

```text
tracert 9.9.9.9
```

**You should see:** 2 lines: 10.20.10.1 and 9.9.9.9.

- [ ] Step 8 done, and my result is the same

### Step 9 - SW1: Tool 5: capture

On **SW1**, tab CLI:

```text
configure terminal
monitor session 1 source interface Gi1/0/1 both
monitor session 1 destination interface Gi1/0/24
end
show monitor session 1
            
configure terminal
no monitor session 1
end
show interfaces Gi1/0/1 | include CRC
            
```

**You should see:** Source port Gi1/0/1, destination port Gi1/0/24.

- [ ] Step 9 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Write your own list: the first five commands on an unknown switch.
   <details><summary>Hint</summary>Then use it on SW1, in one minute</details>

2. Let somebody change one cable.
   <details><summary>Hint</summary>Find it only with show and log</details>

---

Previous: [Episode 10](../../season-1-foundations/ep10-my-pc-has-no-network/README.md) | [All labs](../../README.md) | Next: [Episode 12](../../season-2-switching-and-wifi/ep12-vlans-and-access-ports/README.md)

<sub>Every command was tested in Packet Tracer 9.2.0. Some steps were corrected after the test, and the new order was not run again as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

# Episode 24: Floating routes and faults

**Season 3: IP routing** | Level: Hard | 18 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 3.2 and 3.2.d: Troubleshoot static routing, floating static route

## What you learn

- Make a backup route with a higher distance
- Break the main way, and watch the backup
- Find a wrong next hop, a wrong summary and a routing loop

## Layout

![Layout of the lab, Episode 24](layout.svg)

> Main way: R1 to R3. Spare way: over R2.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep24-start.pkt](ep24-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **R1** | C9200L-24T-4G |
| **R2** | C9200L-24T-4G |
| **R3** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC2** | PC-PT |
| **SRV1** | Server-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| R1 | Gi1/0/2 | R2 | Gi1/0/1 |
| R2 | Gi1/0/3 | R3 | Gi1/0/2 |
| R1 | Gi1/0/3 | R3 | Gi1/0/1 |
| R1 | Gi1/0/10 | PC1 | Fa0 |
| R2 | Gi1/0/10 | PC2 | Fa0 |
| R3 | Gi1/0/10 | SRV1 | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | 10.20.10.1 |
| **PC2** | 10.20.40.11 | 255.255.255.0 | 10.20.40.1 |
| **SRV1** | 10.20.50.80 | 255.255.255.0 | 10.20.50.1 |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| R1 | Gi1/0/2 | 10.20.255.1/30 |
| R1 | Gi1/0/3 | 10.20.255.9/30 |
| R1 | Gi1/0/10 | 10.20.10.1/24 |
| R2 | Gi1/0/1 | 10.20.255.2/30 |
| R2 | Gi1/0/3 | 10.20.255.5/30 |
| R2 | Gi1/0/10 | 10.20.40.1/24 |
| R3 | Gi1/0/1 | 10.20.255.10/30 |
| R3 | Gi1/0/2 | 10.20.255.6/30 |
| R3 | Gi1/0/10 | 10.20.50.1/24 |

</details>

### Good to know

- The port number is the number of the neighbor: R1 uses port 2 to reach R2, and port 3 to reach R3. Port 10 is always the local network.
- R1, R2 and R3 are switches of the type C9200L. With `ip routing` and `no switchport`, they work as routers.
- The spare route is typed without the port name. Port, next hop and distance together do not work in Packet Tracer.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP24.pkt`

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
ip routing
interface Gi1/0/2
no switchport
ip address 10.20.255.1 255.255.255.252
no shutdown
exit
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
ip route 10.20.50.0 255.255.255.0 Gi1/0/3 10.20.255.10
ip route 10.20.40.0 255.255.255.0 Gi1/0/2 10.20.255.2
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
ip routing
interface Gi1/0/1
no switchport
ip address 10.20.255.2 255.255.255.252
no shutdown
exit
interface Gi1/0/3
no switchport
ip address 10.20.255.5 255.255.255.252
no shutdown
exit
interface Gi1/0/10
no switchport
ip address 10.20.40.1 255.255.255.0
no shutdown
exit
ip route 10.20.10.0 255.255.255.0 Gi1/0/1 10.20.255.1
ip route 10.20.50.0 255.255.255.0 Gi1/0/3 10.20.255.6
end
```

- [ ] Step 2 done

### Step 3 - R3: Prepare R3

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
interface Gi1/0/2
no switchport
ip address 10.20.255.6 255.255.255.252
no shutdown
exit
interface Gi1/0/10
no switchport
ip address 10.20.50.1 255.255.255.0
no shutdown
exit
ip route 10.20.10.0 255.255.255.0 Gi1/0/1 10.20.255.9
ip route 10.20.40.0 255.255.255.0 Gi1/0/2 10.20.255.5
end
```

- [ ] Step 3 done

### Step 4 - By hand: Wait

Wait 30 seconds.

- [ ] Step 4 done

### Step 5 - PC1: Does it work before we start?

On **PC1**, Command Prompt:

```text
ping 10.20.50.80
tracert 10.20.50.80
```

**You should see:** It works. The first pings can be lost. `tracert`: 10.20.10.1, 10.20.255.10, 10.20.50.80.

- [ ] Step 5 done, and my result is the same

### Step 6 - R1: Spare route on R1

On **R1**, tab CLI:

```text
configure terminal
ip route 10.20.50.0 255.255.255.0 10.20.255.2 5
end
show ip route 10.20.50.0
            
show running-config | include ip route
            
```

**You should see:** The table shows only the main route. The spare route with distance 5 is only in the configuration: it waits.

- [ ] Step 6 done, and my result is the same

### Step 7 - R3: Spare route on R3

On **R3**, tab CLI:

```text
configure terminal
ip route 10.20.10.0 255.255.255.0 10.20.255.5 5
end
show running-config | include ip route
            
```

- [ ] Step 7 done

### Step 8 - PC1: Start this ping, and let it run

On **PC1**, Command Prompt:

```text
ping -t 10.20.50.80
```

**You should see:** Replies, one after the other.

- [ ] Step 8 done, and my result is the same

### Step 9 - R1: Break the main way

On **R1**, tab CLI:

```text
configure terminal
interface Gi1/0/3
shutdown
end
show ip route static
            
```

**You should see:** Now the spare route is in the table: `S 10.20.50.0/24 [5/0] via 10.20.255.2`.

- [ ] Step 9 done, and my result is the same

### Step 10 - By hand: Wait

Wait 30 seconds.

- [ ] Step 10 done

### Step 11 - PC1: Stop the ping with Ctrl+C. Look at the new way

On **PC1**, Command Prompt:

```text
tracert 10.20.50.80
```

**You should see:** The new way: 10.20.10.1, 10.20.255.2, 10.20.255.6, 10.20.50.80.

- [ ] Step 11 done, and my result is the same

### Step 12 - R1: Bring it back. Fault 1: wrong next hop

On **R1**, tab CLI:

```text
configure terminal
interface Gi1/0/3
no shutdown
exit
no ip route 10.20.50.0 255.255.255.0 Gi1/0/3 10.20.255.10
ip route 10.20.50.0 255.255.255.0 Gi1/0/3 10.20.255.11
end
show ip route static
            
```

**You should see:** The table says `via 10.20.255.11`. Look at the subnet 10.20.255.8/30: the number 11 is the broadcast address, not R3.

- [ ] Step 12 done, and my result is the same

### Step 13 - PC1: See fault 1

On **PC1**, Command Prompt:

```text
ping 10.20.50.80
```

**You should see:** In Packet Tracer, the first two pings are lost and then it works, probably because R3 also listens to the broadcast address. Do not expect this on a real router.

- [ ] Step 13 done, and my result is the same

### Step 14 - R1: Repair it. Fault 2: the wrong summary

On **R1**, tab CLI:

```text
configure terminal
no ip route 10.20.50.0 255.255.255.0 Gi1/0/3 10.20.255.11
ip route 10.20.50.0 255.255.255.0 Gi1/0/3 10.20.255.10
ip route 10.20.0.0 255.255.0.0 Gi1/0/2 10.20.255.2
end
show ip route static
            
```

**You should see:** A route to 10.20.0.0/16 is in the table. It catches much more than it should.

- [ ] Step 14 done, and my result is the same

### Step 15 - R1: Repair it. Fault 3: the loop (R1)

On **R1**, tab CLI:

```text
configure terminal
no ip route 10.20.0.0 255.255.0.0 Gi1/0/2 10.20.255.2
ip route 0.0.0.0 0.0.0.0 10.20.255.10
end
show running-config | include 0.0.0.0 0.0.0.0
            
```

- [ ] Step 15 done

### Step 16 - R3: Fault 3: the loop (R3)

On **R3**, tab CLI:

```text
configure terminal
ip route 0.0.0.0 0.0.0.0 10.20.255.9
end
show running-config | include 0.0.0.0 0.0.0.0
            
```

- [ ] Step 16 done

### Step 17 - PC1: See the loop (stop with Ctrl+C after 8 lines)

On **PC1**, Command Prompt:

```text
tracert 10.20.60.5
```

**You should see:** 10.20.10.1 and 10.20.255.10, again and again. This is a loop.

- [ ] Step 17 done, and my result is the same

### Step 18 - R3: Repair it

On **R3**, tab CLI:

```text
configure terminal
no ip route 0.0.0.0 0.0.0.0 10.20.255.9
end
```

- [ ] Step 18 done

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Make a floating default route on R1.
   <details><summary>Hint</summary>Main way R3, spare way R2</details>

2. Ask somebody to break one route.
   <details><summary>Hint</summary>Find it with traceroute and show ip route</details>

---

Previous: [Episode 23](../../season-3-ip-routing/ep23-static-and-default-routes/README.md) | [All labs](../../README.md) | Next: [Episode 25](../../season-3-ip-routing/ep25-ospf-explained/README.md)

<sub>Every command was tested in Packet Tracer 9.2.0. Some steps were corrected after the test, and the new order was not run again as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

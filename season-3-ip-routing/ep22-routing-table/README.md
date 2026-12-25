# Episode 22: Routing table

**Season 3: IP routing** | Level: Medium | 7 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 3.1: Interpret a routing table: prefix, distance, metric, default route, next hop

## What you learn

- Read every column of a routing table
- Find the next hop for an address
- Use the longest match rule

## Layout

![Layout of the lab, Episode 22](layout.svg)

> The port number is the number of the neighbor. Port 10 is the local network.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep22-start.pkt](ep22-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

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
- `ip ospf 1 area 0` on an interface does not exist on this switch in Packet Tracer. So we use the `network` lines.
- The table has no `L` lines in Packet Tracer.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP22.pkt`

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
router ospf 1
router-id 1.1.1.1
network 10.20.255.1 0.0.0.0 area 0
network 10.20.255.9 0.0.0.0 area 0
network 10.20.10.1 0.0.0.0 area 0
exit
interface Gi1/0/2
ip ospf network point-to-point
exit
interface Gi1/0/3
ip ospf network point-to-point
exit
ip route 0.0.0.0 0.0.0.0 Gi1/0/3 10.20.255.10
ip route 10.20.50.128 255.255.255.128 10.20.255.2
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
router ospf 1
router-id 2.2.2.2
network 10.20.255.2 0.0.0.0 area 0
network 10.20.255.5 0.0.0.0 area 0
network 10.20.40.1 0.0.0.0 area 0
exit
interface Gi1/0/1
ip ospf network point-to-point
exit
interface Gi1/0/3
ip ospf network point-to-point
exit
ip route 10.20.50.128 255.255.255.128 10.20.255.6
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
router ospf 1
router-id 3.3.3.3
network 10.20.255.10 0.0.0.0 area 0
network 10.20.255.6 0.0.0.0 area 0
network 10.20.50.1 0.0.0.0 area 0
exit
interface Gi1/0/1
ip ospf network point-to-point
exit
interface Gi1/0/2
ip ospf network point-to-point
end
```

- [ ] Step 3 done

### Step 4 - By hand: Wait

Wait one minute for the neighbors.

- [ ] Step 4 done

### Step 5 - R1: Read the table on R1

On **R1**, tab CLI:

```text
show ip route
            
show ip route static
            
show ip route 10.20.50.80
            
show ip route 10.20.50.200
            
traceroute 10.20.50.80
```

**You should see:** 

* Three types of routes: `C` connected, `O` OSPF, `S` static. The gateway of last resort is 10.20.255.10.
* For 10.20.50.80 the router uses the OSPF route (/24, metric 2). For 10.20.50.200 it uses the static route (/25), because the longer match wins.

- [ ] Step 5 done, and my result is the same

### Step 6 - R2: The table on R2

On **R2**, tab CLI:

```text
show ip route
            
```

**You should see:** R2 has its own static route to 10.20.50.128/25, over 10.20.255.6.

- [ ] Step 6 done, and my result is the same

### Step 7 - R3: The table on R3

On **R3**, tab CLI:

```text
show ip route
            
```

**You should see:** R3 is connected to 10.20.50.0/24, so it needs no static route.

- [ ] Step 7 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Write 5 addresses on paper, and find the next hop on R1 for each one.
   <details><summary>Hint</summary>Then check with show ip route and the address</details>

2. Look at the routing table of your own computer.
   <details><summary>Hint</summary>route print, or ip route</details>

---

Previous: [Episode 21](../../season-2-switching-and-wifi/ep21-wifi-security-and-clients/README.md) | [All labs](../../README.md) | Next: [Episode 23](../../season-3-ip-routing/ep23-static-and-default-routes/README.md)

<sub>Every command was tested in Packet Tracer 9.2.0. Some steps were corrected after the test, and the new order was not run again as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

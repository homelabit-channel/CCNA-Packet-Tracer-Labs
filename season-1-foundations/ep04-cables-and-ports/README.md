# Episode 04: Cables and ports

**Season 1: Foundations** | Level: Easy | 8 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 1.1: Diagnose interface and cable issues, copper and fiber

## What you learn

- Read the state of all ports with one command
- Test a cable from the switch (TDR)
- Find out why a port is err-disabled, and open it again

## Layout

![Layout of the lab, Episode 04](layout.svg)

> Port 1 is healthy. On port 2, we make the faults.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep04-start.pkt](ep04-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC2** | PC-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/1 | PC1 | Fa0 |
| SW1 | Gi1/0/2 | PC2 | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | - |
| **PC2** | 10.20.10.12 | 255.255.255.0 | - |

### Good to know

- A duplex mismatch cannot be made here: the C9200L in Packet Tracer has no `duplex` command. On a real switch, the link stays up, and late collisions and CRC errors grow.
- The error counters in `show interfaces` are not real in Packet Tracer. Every port shows the same numbers.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP04.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare, then look at all ports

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
interface Gi1/0/1
description PC1
interface Gi1/0/2
description PC2
interface Gi1/0/4
shutdown
end
show interfaces status
            
show interfaces Gi1/0/1
            
show interfaces Gi1/0/1 | include CRC
            
```

**You should see:** Gi1/0/1 and Gi1/0/2 are `connected`, Gi1/0/3 is `notconnect`, Gi1/0/4 is `disabled`.

- [ ] Step 1 done, and my result is the same

### Step 2 - SW1: Set a fixed speed, and look at the port

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/2
speed 100
end
show interfaces status
            
show interfaces Gi1/0/2 | include duplex
            
```

**You should see:** The port stays connected. Speed is 100, duplex is `a-full` (automatic, full).

- [ ] Step 2 done, and my result is the same

### Step 3 - PC1: Does it still work?

On **PC1**, Command Prompt:

```text
ping 10.20.10.12
```

**You should see:** 4 of 4 replies.

- [ ] Step 3 done, and my result is the same

### Step 4 - SW1: Back to automatic, then test the cable

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/2
speed auto
end
test cable-diagnostics tdr interface Gi1/0/2
show cable-diagnostics tdr interface Gi1/0/2
            
```

**You should see:** The pairs A to D are `Normal`. The length is an example value from Packet Tracer.

- [ ] Step 4 done, and my result is the same

### Step 5 - SW1: A port that is err-disabled

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/2
switchport mode access
switchport port-security
switchport port-security mac-address 0000.5e00.5399
end
```

**You should see:** No message yet. The switch now allows only the MAC address 0000.5e00.5399 on port 2, and PC2 has another one.

- [ ] Step 5 done, and my result is the same

### Step 6 - PC1: Send something, so the port closes

On **PC1**, Command Prompt:

```text
ping 10.20.10.12
```

**You should see:** 0 of 4 replies. The answer of PC2 closes the port: the log says `PSECURE_VIOLATION`.

- [ ] Step 6 done, and my result is the same

### Step 7 - By hand: PC2 must talk too

On PC2, Command Prompt, type `ping 10.20.10.11`.

**You should see:** 0 of 4 replies.

- [ ] Step 7 done, and my result is the same

### Step 8 - SW1: Read the reason, and repair

On **SW1**, tab CLI:

```text
show interfaces status
            
configure terminal
interface Gi1/0/2
no switchport port-security
no switchport port-security mac-address 0000.5e00.5399
shutdown
no shutdown
end
show interfaces status
            
```

**You should see:** First Gi1/0/2 is `err-disabled`. After the repair it is `connected` again, and the ping from PC1 works.

- [ ] Step 8 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Unplug the cable of PC1 and read the status.
   <details><summary>Hint</summary>notconnect: look at the cable first</details>

2. Write a description on every used port.
   <details><summary>Hint</summary>show interfaces status must be readable</details>

---

Previous: [Episode 03](../../season-1-foundations/ep03-first-steps-in-ios/README.md) | [All labs](../../README.md) | Next: [Episode 05](../../season-1-foundations/ep05-switches-mac-and-arp/README.md)

<sub>Every command was tested in Packet Tracer 9.2.0. Some steps were corrected after the test, and the new order was not run again as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

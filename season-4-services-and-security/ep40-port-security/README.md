# Episode 40: Port security

**Season 4: Services and security** | Level: Medium | 9 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 4.7: Configure layer 2 security: port security, storm control

## What you learn

- Allow only one known computer on a port
- See what happens with a stranger
- Open the port again
- Limit broadcasts with storm control

## Layout

![Layout of the lab, Episode 40](layout.svg)

> PC2 comes to the port of PC1. The switch sees it.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep40-start.pkt](ep40-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **PC2** | PC-PT |

### Cables

| From | Port | To | Port | Remark |
|---|---|---|---|---|
| SW1 | Gi1/0/1 | PC1 | Fa0 | - |
| SW1 | Gi1/0/1 | PC2 | Fa0 | Later, in the step "The stranger" |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | - |
| **PC2** | 10.20.10.12 | 255.255.255.0 | - |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Vlan10 | 10.20.10.1/24 |

</details>

### Good to know

- `errdisable recovery` does not exist in Packet Tracer.
- Storm control works only with percent here, not with packets per second.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports (without the ones for later)
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP40.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare SW1 with port security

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
vlan 10
name Staff
exit
interface Gi1/0/1
description PC1
switchport mode access
switchport access vlan 10
exit
interface vlan 10
ip address 10.20.10.1 255.255.255.0
no shutdown
exit
interface Gi1/0/1
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
switchport port-security
end
```

- [ ] Step 1 done

### Step 2 - PC1: PC1 talks, so the switch learns it

On **PC1**, Command Prompt:

```text
ping 10.20.10.1
```

**You should see:** 4 of 4, the first one can be lost.

- [ ] Step 2 done, and my result is the same

### Step 3 - SW1: The switch knows PC1

On **SW1**, tab CLI:

```text
show running-config
            
show port-security interface Gi1/0/1
            
show port-security address
            
```

**You should see:** The MAC address of PC1 is saved as `SecureSticky`. Status: `Secure-up`.

- [ ] Step 3 done, and my result is the same

### Step 4 - By hand: The stranger

Delete the cable of PC1. Connect PC2 to SW1 Gi1/0/1. Wait 30 seconds.

- [ ] Step 4 done

### Step 5 - PC2: The stranger talks

On **PC2**, Command Prompt:

```text
ping 10.20.10.1
```

**You should see:** 0 of 4.

- [ ] Step 5 done, and my result is the same

### Step 6 - SW1: The port is closed

On **SW1**, tab CLI:

```text
show interfaces status
            
show port-security
            
show port-security interface Gi1/0/1
            
show interfaces status
            
show logging | include PSECURE
            
```

**You should see:** The port is `err-disabled`, and `Secure-shutdown` in the port security output. Violation count: 1. The log shows `PSECURE_VIOLATION`.

- [ ] Step 6 done, and my result is the same

### Step 7 - By hand: Bring PC1 back

Delete the cable of PC2. Connect PC1 to SW1 Gi1/0/1 again.

- [ ] Step 7 done

### Step 8 - SW1: Open the port

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/1
shutdown
no shutdown
end
show interfaces status
            
```

**You should see:** The port is `connected`. After 30 seconds, PC1 works again.

- [ ] Step 8 done, and my result is the same

### Step 9 - SW1: Storm control

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/1
storm-control broadcast level 5.00
storm-control multicast level 1.00
storm-control action trap
end
show storm-control
            
show storm-control broadcast
            
show interfaces Gi1/0/1 | include broadcasts
            
```

**You should see:** Broadcast 5 percent, multicast 1 percent.

- [ ] Step 9 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Test the modes protect and restrict too, and make a table.
   <details><summary>Hint</summary>Log? Counter? Does PC1 work?</details>

2. Connect a small switch with two PCs.
   <details><summary>Hint</summary>Set the maximum to 2</details>

---

Previous: [Episode 39](../../season-4-services-and-security/ep39-vpn-and-ipsec/README.md) | [All labs](../../README.md) | Next: [Episode 41](../../season-4-services-and-security/ep41-dhcp-snooping-dai-ra-guard/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

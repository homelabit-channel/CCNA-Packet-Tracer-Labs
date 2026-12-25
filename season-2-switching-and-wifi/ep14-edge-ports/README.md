# Episode 14: Edge ports

**Season 2: Switching and Wi-Fi** | Level: Medium | 5 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 2.2: Layer 2 port attributes for edge hosts: VLAN, PoE, port channel, LACP

## What you learn

- Write port templates for a phone, a camera, an access point and a server
- Give a phone power and a voice VLAN
- Read the PoE table

## Layout

![Layout of the lab, Episode 14](layout.svg)

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep14-start.pkt](ep14-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | 3650-24PS |
| **AP1** | AccessPoint-PT |
| **PHONE** | IP Phone 7960 |
| **CAM** | PC-PT (it plays the camera) |
| **PVE01** | Server-PT (it plays the server) |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/5 | PHONE | Switch |
| SW1 | Gi1/0/12 | AP1 | Port 0 |
| SW1 | Gi1/0/15 | CAM | Fa0 |
| SW1 | Gi1/0/20 | PVE01 | Fa0 |

### Good to know

- Use the switch **3650-24PS** in this lab. The C9200L-24T has no PoE. The port names are the same.
- Before the start: tab Physical, put one power supply (AC-POWER-SUPPLY) into the 3650. If it asks the setup question, answer `no`.
- The access point has its own power in Packet Tracer, so port 12 stays `off` in the PoE table.
- Do not connect a power adapter to the phone. Then you see that the switch gives the power.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The file is saved as `CCNA_EP14.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare. Use the 3650-24PS here (PoE)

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
vlan 20
name Guests
exit
vlan 30
name Voice
exit
vlan 40
name Camera
exit
vlan 99
name Mgmt
exit
vlan 999
name Native-Unused
end
```

- [ ] Step 1 done

### Step 2 - SW1: Templates: PC, camera, phone

On **SW1**, tab CLI:

```text
configure terminal
interface range Gi1/0/1 - 10
switchport mode access
switchport access vlan 10
spanning-tree portfast
spanning-tree bpduguard enable
exit
interface Gi1/0/15
description Camera entrance
switchport mode access
switchport access vlan 40
spanning-tree portfast
exit
lldp run
interface Gi1/0/5
switchport voice vlan 30
end
show interfaces Gi1/0/5 switchport
            
```

**You should see:** 

* Gi1/0/5 shows `Access Mode VLAN: 10` and `Voice VLAN: 30`.
* The long PortFast warning is normal.

- [ ] Step 2 done, and my result is the same

### Step 3 - SW1: PoE

On **SW1**, tab CLI:

```text
show power inline
            
configure terminal
interface Gi1/0/12
power inline never
power inline auto
end
show power inline
            
```

**You should see:** The phone on Gi1/0/5 gets power: `IP Phone 7960`, 10.0 watts.

- [ ] Step 3 done, and my result is the same

### Step 4 - SW1: Templates: access point, controller, hypervisor

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/12
description AP1
switchport mode trunk
switchport trunk native vlan 99
switchport trunk allowed vlan 10,20,99
spanning-tree portfast trunk
exit
interface Gi1/0/14
switchport mode access
switchport access vlan 99
spanning-tree portfast
exit
interface Gi1/0/20
description PVE01
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,99
switchport nonegotiate
spanning-tree portfast trunk
end
show interfaces trunk
            
```

**You should see:** Two trunks: Gi1/0/12 with native VLAN 99 and Gi1/0/20 with native VLAN 999. Allowed: 10,20,99.

- [ ] Step 4 done, and my result is the same

### Step 5 - SW1: Two cables to one host

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/21
switchport mode trunk
switchport nonegotiate
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,99
exit
interface range Gi1/0/20 - 21
channel-group 5 mode active
end
show etherchannel summary
            
```

**You should see:** Port-channel 5 stays down: `Po5(SD)`. This is correct here, because the server does not speak LACP and port 21 has no cable.

- [ ] Step 5 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Calculate the PoE budget for 10 phones and 6 access points.
   <details><summary>Hint</summary>7 W and 26 W each</details>

2. Write your templates into one text file.
   <details><summary>Hint</summary>Copy and paste is allowed in this job</details>

---

Previous: [Episode 13](../../season-2-switching-and-wifi/ep13-trunks/README.md) | [All labs](../../README.md) | Next: [Episode 15](../../season-2-switching-and-wifi/ep15-inter-vlan-routing/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

# Episode 43: Syslog and SNMP

**Season 5: Operations and final lab** | Level: Medium | 7 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topics 5.4: SNMP in network operations, 5.6: Syslog content, severity, facility

## What you learn

- Send log messages to a server, with the correct time
- Read a message: facility, severity, name, text
- Make an SNMP version 3 user

## Layout

![Layout of the lab, Episode 43](layout.svg)

> SW1 sends the messages. DEB01 keeps them.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep43-start.pkt](ep43-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | C9200L-24T-4G |
| **PC1** | PC-PT |
| **DEB01** | Server-PT |

### Cables

| From | Port | To | Port |
|---|---|---|---|
| SW1 | Gi1/0/1 | PC1 | Fa0 |
| SW1 | Gi1/0/10 | DEB01 | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | 10.20.10.1 |
| **DEB01** | 10.20.99.70 | 255.255.255.0 | 10.20.99.1 |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Vlan10 | 10.20.10.1/24 |
| SW1 | Vlan99 | 10.20.99.1/24 |

</details>

### Good to know

- Before the clock is synchronized, the messages have the date 1 March 1993.
- Packet Tracer takes the time of your computer as UTC. With the time zone line, the switch can show some hours too much. Change `clock timezone` for your country.
- `LabAuth123` and `LabPriv123` are example passwords.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP43.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - By hand: Services on DEB01

On DEB01, tab Services:

1. **SYSLOG** on.
2. **NTP** on. Check the date and the time.

- [ ] Step 1 done

### Step 2 - SW1: Prepare SW1 with time and syslog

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
vlan 99
name Mgmt
exit
interface Gi1/0/1
description PC1
switchport mode access
switchport access vlan 10
exit
interface Gi1/0/10
description DEB01
switchport mode access
switchport access vlan 99
exit
interface vlan 10
ip address 10.20.10.1 255.255.255.0
no shutdown
exit
interface vlan 99
ip address 10.20.99.1 255.255.255.0
no shutdown
exit
clock timezone ICT 7
ntp server 10.20.99.70
service timestamps log datetime msec
logging buffered 64000
logging host 10.20.99.70
logging trap informational
logging facility local6
logging on
end
```

- [ ] Step 2 done

### Step 3 - By hand: Wait

Wait 5 minutes. The clock needs this time. **Fast Forward Time** helps.

- [ ] Step 3 done

### Step 4 - SW1: Is the time correct?

On **SW1**, tab CLI:

```text
show clock
            
show ntp status
            
```

**You should see:** `Clock is synchronized`, reference 10.20.99.70. If not, wait some more minutes.

- [ ] Step 4 done, and my result is the same

### Step 5 - SW1: Make some messages

On **SW1**, tab CLI:

```text
configure terminal
interface Gi1/0/1
shutdown
no shutdown
end
show logging
            
```

**You should see:** Messages with level 3 and level 5 for port 1. At the top: `Logging to 10.20.99.70`.

- [ ] Step 5 done, and my result is the same

### Step 6 - By hand: Read them on the log server

On DEB01, tab Services, **SYSLOG**: read the messages.

**You should see:** The same messages, all from 10.20.99.1.

- [ ] Step 6 done, and my result is the same

### Step 7 - SW1: SNMP version 3

On **SW1**, tab CLI:

```text
configure terminal
snmp-server group MONITOR v3 priv
snmp-server user nms MONITOR v3 auth sha LabAuth123 priv aes 128 LabPriv123
end
show snmp user
            
```

**You should see:** The user `nms` in the group MONITOR, with SHA and AES128.

- [ ] Step 7 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Take ten log lines, and cut them into parts.
   <details><summary>Hint</summary>Facility, severity, name, text</details>

2. Say the eight severity levels from memory.
   <details><summary>Hint</summary>And backwards</details>

---

Previous: [Episode 41](../../season-4-services-and-security/ep41-dhcp-snooping-dai-ra-guard/README.md) | [All labs](../../README.md) | Next: [Episode 48](../../season-5-operations-and-final-lab/ep48-final-lab/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

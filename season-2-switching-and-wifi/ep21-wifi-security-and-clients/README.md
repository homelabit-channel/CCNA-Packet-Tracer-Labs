# Episode 21: Wi-Fi security and clients

**Season 2: Switching and Wi-Fi** | Level: Medium | 7 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topics 1.5.c and 1.6: Wireless security protocols, client security settings

## What you learn

- Connect a laptop with WPA2
- See how a wrong password looks for the user
- Check the VLAN behind the access point

## Layout

![Layout of the lab, Episode 21](layout.svg)

> Three places for a fault: the air, the password, the cable.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep21-start.pkt](ep21-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

### Devices

| Name | Take this device |
|---|---|
| **SW1** | C9200L-24T-4G |
| **AP1** | AccessPoint-PT |
| **AP2** | AccessPoint-PT |
| **LAPTOP** | Laptop-PT |

### Cables

| From | Port | To | Port | Remark |
|---|---|---|---|---|
| SW1 | Gi1/0/12 | AP1 | Port 0 | - |
| SW1 | Gi1/0/13 | AP2 | Port 0 | - |
| LAPTOP | Wi-Fi | AP1 | Wi-Fi | By radio, no cable |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway |
|---|---|---|---|
| **LAPTOP** | DHCP | - | - |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Vlan10 | 10.20.10.1/24 |
| SW1 | Vlan20 | 10.20.20.1/24 |

</details>

### Good to know

- Packet Tracer 9.2.0 has no WPA3 on the access point.
- In this small lab, the guests are on their own cable (AP2, port 13). So fault 2 shows only in `show interfaces trunk`.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP21.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare SW1 with DHCP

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
vlan 99
name Mgmt
exit
ip routing
interface vlan 10
ip address 10.20.10.1 255.255.255.0
no shutdown
exit
interface vlan 20
ip address 10.20.20.1 255.255.255.0
no shutdown
exit
interface Gi1/0/13
description AP2 Guest
switchport mode access
switchport access vlan 20
exit
interface Gi1/0/12
description AP1 Staff
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,99
exit
ip dhcp pool STAFF
network 10.20.10.0 255.255.255.0
default-router 10.20.10.1
ip dhcp pool GUEST
network 10.20.20.0 255.255.255.0
default-router 10.20.20.1
end
```

- [ ] Step 1 done

### Step 2 - By hand: The two access points

Use the access point **AccessPoint-PT**, tab Config, Port 1:

- AP1: SSID `HomeLab-Staff`, WPA2-PSK, pass phrase `LabPass-2026`, AES
- AP2: SSID `HomeLab-Guest`, WPA2-PSK, pass phrase `LabPass-2026`, AES

- [ ] Step 2 done

### Step 3 - By hand: The laptop

1. Tab Physical: switch the laptop off, take out the network module, put in **WPC300N**, switch it on.
2. Desktop, **PC Wireless**, tab Connect: `HomeLab-Staff`, WPA2-Personal, `LabPass-2026`.
3. Desktop, IP Configuration: **DHCP**.

- [ ] Step 3 done

### Step 4 - LAPTOP: Test

On **LAPTOP**, Command Prompt:

```text
ipconfig /renew
ipconfig
ping 10.20.10.1
```

**You should see:** The laptop gets 10.20.10.2, gateway 10.20.10.1. The ping: 4 of 4.

- [ ] Step 4 done, and my result is the same

### Step 5 - By hand: Fault 1: wrong password

In **PC Wireless**, connect again with a wrong pass phrase. Look at the tab Link Information.

**You should see:** 

* `No association with access point`, and `Adapter is Inactive`.
* The window does not say that the password is wrong. This is also true in many real tickets.

- [ ] Step 5 done, and my result is the same

### Step 6 - By hand: Repair it

Connect again with the correct pass phrase `LabPass-2026`.

- [ ] Step 6 done

### Step 7 - SW1: Fault 2: the VLAN is not on the trunk

On **SW1**, tab CLI:

```text
show interfaces trunk
            
configure terminal
interface Gi1/0/12
switchport trunk allowed vlan add 20
end
show interfaces trunk
            
```

**You should see:** First only VLAN 10 and 99 are on the trunk. After the repair, VLAN 20 is there too.

- [ ] Step 7 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Connect a second laptop to HomeLab-Guest.
   <details><summary>Hint</summary>Which address does it get?</details>

2. Check the security type of your Wi-Fi at home.
   <details><summary>Hint</summary>WPA2-AES or WPA3? Change it, if not</details>

---

Previous: [Episode 19](../../season-2-switching-and-wifi/ep19-cdp-and-lldp/README.md) | [All labs](../../README.md) | Next: [Episode 22](../../season-3-ip-routing/ep22-routing-table/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

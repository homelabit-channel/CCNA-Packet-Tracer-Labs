# Episode 36: SSH and AAA

**Season 4: Services and security** | Level: Hard | 13 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 4.1: Configure remote access: local users, AAA client with TACACS+ / RADIUS

## What you learn

- Secure the admin access with SSH and local users
- Log in with a central server: TACACS+ and RADIUS
- Understand when the local password helps

## Layout

![Layout of the lab, Episode 36](layout.svg)

> PC1 asks SW1. SW1 asks DEB01.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep36-start.pkt](ep36-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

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

- Keep the console window of SW1 open. A wrong AAA line can lock you out.
- `aaa group server` and `test aaa` do not exist in Packet Tracer. We use the short form `group tacacs+`.
- After three wrong logins in one minute, the switch blocks new logins for two minutes. This is `login block-for`.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP36.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - SW1: Prepare SW1 with SSH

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
ip domain name homelabit.local
username labadmin privilege 15 secret LabPass-Change-Me
crypto key generate rsa general-keys modulus 2048

ip ssh version 2
line vty 0 15
transport input ssh
login local
exit
line vty 0 15
exec-timeout 10 0
end
show ip ssh
            
```

**You should see:** `SSH Enabled - version 2.0`.

- [ ] Step 1 done, and my result is the same

### Step 2 - PC1: Log in, and stay connected

On **PC1**, Command Prompt:

```text
ssh -l labadmin 10.20.99.1
```

**You should see:** Password `LabPass-Change-Me`. You see `SW1#`.

- [ ] Step 2 done, and my result is the same

### Step 3 - SW1: Who is here? Then more users and brakes

On **SW1**, tab CLI:

```text
show users
            
configure terminal
username helpdesk privilege 1 secret Other-Pass-Change-Me
login block-for 120 attempts 3 within 60
login on-failure log
login on-success log
end
```

**You should see:** labadmin is connected on vty 0.

- [ ] Step 3 done, and my result is the same

### Step 4 - By hand: Low rights

On PC1, type `exit`. Then log in with `ssh -l helpdesk 10.20.99.1`, password `Other-Pass-Change-Me`. Type `configure terminal`.

**You should see:** You see `SW1>`, and `configure terminal` gives an error: this user has only level 1.

- [ ] Step 4 done, and my result is the same

### Step 5 - By hand: AAA on DEB01

On DEB01, tab Services, **AAA** on. Set the Radius Port to `1812`.

| What | Values |
|---|---|
| Client 1 | SW1, 10.20.99.1, key `LabKey-Change-Me`, type Tacacs |
| Client 2 | SW1, 10.20.99.1, key `LabKey-Change-Me`, type Radius |
| User | `netadmin`, password `LabPass-Change-Me` |

- [ ] Step 5 done

### Step 6 - SW1: TACACS+. Keep this console open

On **SW1**, tab CLI:

```text
configure terminal
aaa new-model
tacacs server DEB01-TAC
address ipv4 10.20.99.70
key LabKey-Change-Me
exit
aaa authentication login default group tacacs+ local
aaa accounting exec default start-stop group tacacs+
line vty 0 15
login authentication default
end
```

- [ ] Step 6 done

### Step 7 - PC1: Log in as netadmin (password LabPass-Change-Me)

On **PC1**, Command Prompt:

```text
ssh -l netadmin 10.20.99.1
```

**You should see:** You see `SW1>`. The password was checked by DEB01.

- [ ] Step 7 done, and my result is the same

### Step 8 - SW1: RADIUS

On **SW1**, tab CLI:

```text
configure terminal
radius server DEB01-RAD
address ipv4 10.20.99.70 auth-port 1812 acct-port 1813
key LabKey-Change-Me
exit
aaa authentication login default group radius local
end
```

- [ ] Step 8 done

### Step 9 - PC1: Log in as netadmin again

On **PC1**, Command Prompt:

```text
ssh -l netadmin 10.20.99.1
```

**You should see:** It works again, now over RADIUS.

- [ ] Step 9 done, and my result is the same

### Step 10 - PC1: The server says no: labadmin is only in the switch

On **PC1**, Command Prompt:

```text
ssh -l labadmin 10.20.99.1
```

**You should see:** The login fails. The server answers, and it does not know labadmin. So the switch does not ask its own list.

- [ ] Step 10 done, and my result is the same

### Step 11 - By hand: The server is silent

1. On DEB01, switch **AAA** off.
2. On PC1, log in with `ssh -l labadmin 10.20.99.1`, password `LabPass-Change-Me`.
3. Switch AAA on again.

**You should see:** Now labadmin can log in, and you see `SW1>`. The word `local` helps only when the server is silent.

- [ ] Step 11 done, and my result is the same

### Step 12 - SW1: See what happens in the background

On **SW1**, tab CLI:

```text
debug aaa authentication
```

**You should see:** Log in from PC1 again, and read the messages on the switch.

- [ ] Step 12 done, and my result is the same

### Step 13 - SW1: Stop it

On **SW1**, tab CLI:

```text
undebug all
```

- [ ] Step 13 done

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Stop the server, and log in.
   <details><summary>Hint</summary>How many seconds does it take?</details>

2. Make a console list with only local.
   <details><summary>Hint</summary>aaa authentication login CONSOLE local</details>

---

Previous: [Episode 35](../../season-4-services-and-security/ep35-acl-part-2/README.md) | [All labs](../../README.md) | Next: [Episode 39](../../season-4-services-and-security/ep39-vpn-and-ipsec/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

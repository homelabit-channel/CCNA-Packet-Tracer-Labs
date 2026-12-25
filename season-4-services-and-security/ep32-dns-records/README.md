# Episode 32: DNS records

**Season 4: Services and security** | Level: Easy | 4 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 4.4: Diagnose DNS record issues: A, AAAA, CNAME, MX, NS, PTR

## What you learn

- Make A and CNAME records
- Ask the DNS server with nslookup
- Stop the wait after a typing mistake on a switch

## Layout

![Layout of the lab, Episode 32](layout.svg)

> All questions go to DEB01: 10.20.10.70.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep32-start.pkt](ep32-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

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

| Device | Address | Mask | Gateway | DNS |
|---|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | 10.20.10.1 | 10.20.10.70 |
| **DEB01** | 10.20.10.70 | 255.255.255.0 | 10.20.10.1 | - |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Vlan1 | 10.20.10.1/24 |

</details>

### Good to know

- `nslookup` in Packet Tracer shows no MX records.
- The short name `srv01` alone does not work on the switch here. Type the full name.
- If the ping in step 2 fails, wait 30 seconds and type it again.

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP32.pkt`

## Lab steps

New here? Read [Before you start](../../docs/before-you-start.md) first. All commands in one file: [commands.txt](commands.txt).

### Step 1 - By hand: DNS on DEB01

On DEB01, tab Services, **DNS** on. Add these records:

| Type | Name | Value |
|---|---|---|
| A | www.lab.homelabit.local | 10.20.50.80 |
| A | srv01.lab.homelabit.local | 10.20.10.70 |
| A | mail1.lab.homelabit.local | 10.20.50.25 |
| CNAME | wiki.lab.homelabit.local | www.lab.homelabit.local |

- [ ] Step 1 done

### Step 2 - SW1: DNS on the switch

On **SW1**, tab CLI:

```text
enable
configure terminal
hostname SW1
line console 0
logging synchronous
exec-timeout 0 0
exit
interface vlan 1
ip address 10.20.10.1 255.255.255.0
no shutdown
end
configure terminal
ip domain lookup
ip name-server 10.20.10.70
ip domain name lab.homelabit.local
end
ping srv01.lab.homelabit.local
show hosts
            
shwo
```

**You should see:** 

* The ping to the name works. `show hosts` shows the name with 10.20.10.70.
* `shwo` is a typing mistake on purpose: `Translating "shwo"...domain server (10.20.10.70)`. The switch asks the DNS server for this word.

- [ ] Step 2 done, and my result is the same

### Step 3 - PC1: Ask the server

On **PC1**, Command Prompt:

```text
nslookup www.lab.homelabit.local
nslookup wiki.lab.homelabit.local
nslookup mail1.lab.homelabit.local 10.20.10.70
nslookup 10.20.50.25 10.20.10.70
```

**You should see:** 

* `www` gives 10.20.50.80. `wiki` gives the real name `www` and the same address. `mail1` gives 10.20.50.25.
* The question backwards (10.20.50.25) fails, because there is no PTR record.

- [ ] Step 3 done, and my result is the same

### Step 4 - SW1: Switch the question off

On **SW1**, tab CLI:

```text
configure terminal
no ip domain lookup
end
shwo
```

**You should see:** The switch says that it does not know the word, and it does not ask the DNS server any more.

- [ ] Step 4 done, and my result is the same

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Add an A record for your own server, and test it from the switch and from the PC.
   <details><summary>Hint</summary>Full name</details>

2. Ask for the records of a real domain on your own computer.
   <details><summary>Hint</summary>nslookup -type=mx example.com</details>

---

Previous: [Episode 31](../../season-4-services-and-security/ep31-slaac-and-dhcpv6/README.md) | [All labs](../../README.md) | Next: [Episode 33](../../season-4-services-and-security/ep33-nat-and-pat/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

# Episode 09: Packets and ports

**Season 1: Foundations** | Level: Easy | 6 steps | Video: [Home Lab IT Channel](https://www.youtube.com/@HomeLabIT)

**Exam v2.0:** Topic 2.4: Troubleshoot with packet captures. You also need ports for ACLs and NAT.

## What you learn

- Watch the TCP handshake: SYN, SYN+ACK, ACK
- Compare TCP with UDP (DNS)
- Tell the difference: server down, or only the service off

## Layout

![Layout of the lab, Episode 09](layout.svg)

> The client asks. The server answers on port 80.

## Build it in Packet Tracer

**Short of time?** Open the ready file [ep09-start.pkt](ep09-start.pkt). It has the devices, the cables and the PC addresses, but no commands. Then go to the lab steps. **Better for learning:** build it yourself with these tables.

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
| SW1 | Gi1/0/2 | DEB01 | Fa0 |

### Addresses of the PCs and servers

Desktop, IP Configuration.

| Device | Address | Mask | Gateway | DNS |
|---|---|---|---|---|
| **PC1** | 10.20.10.11 | 255.255.255.0 | 10.20.10.1 | 10.20.10.70 |
| **DEB01** | 10.20.10.70 | 255.255.255.0 | - | - |

<details>
<summary>Addresses of the switches and routers (the commands set them)</summary>

| Device | Port | Address |
|---|---|---|
| SW1 | Vlan1 | 10.20.10.1/24 |

</details>

### Build checklist

- [ ] All devices are in place, with the right names
- [ ] All cables are in the right ports
- [ ] The PCs and servers have their addresses
- [ ] The file is saved as `CCNA_EP09.pkt`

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
interface vlan 1
ip address 10.20.10.1 255.255.255.0
no shutdown
end
```

- [ ] Step 1 done

### Step 2 - By hand: Services on DEB01

On DEB01, tab Services:

1. **HTTP** on, **HTTPS** on.
2. **DNS** on. Add an A record: `example.com` = `10.20.10.70`.

- [ ] Step 2 done

### Step 3 - PC1: Test the services

On **PC1**, Command Prompt:

```text
ping 10.20.10.70
nslookup example.com
netstat
```

**You should see:** The ping works. `nslookup` answers with 10.20.10.70. `netstat` is empty, because no connection is open yet.

- [ ] Step 3 done, and my result is the same

### Step 4 - By hand: The TCP handshake in Simulation Mode

1. Click **Simulation**. In **Edit Filters**, leave only **TCP**, **HTTP** and **DNS** on.
2. On PC1: Desktop, Web Browser, open `http://10.20.10.70`.
3. Click the packets, and read the flags in the tab Outbound PDU Details.
4. Now open `http://example.com`, and compare.

**You should see:** 

* Three packets before the first data: SYN, SYN+ACK, ACK.
* With the name: first one DNS question and one answer (UDP, port 53), then TCP to port 80.

- [ ] Step 4 done, and my result is the same

### Step 5 - By hand: Fault: the service is off

1. On DEB01, switch **HTTP** off.
2. On PC1, open `http://10.20.10.70` again.
3. Ping 10.20.10.70 from PC1.

**You should see:** 

* The browser says `Server Reset Connection`. The server answers the SYN with RST+ACK.
* The ping still works: the server is alive, only the service is off.

- [ ] Step 5 done, and my result is the same

### Step 6 - By hand: Repair it

Switch HTTP on again on DEB01. The page opens.

- [ ] Step 6 done

## Your turn

No solution here. Try it first, and use the hint only if you need it.

1. Open https://10.20.10.70 while HTTP is off.
   <details><summary>Hint</summary>Which port is this?</details>

2. Make cards for 15 ports.
   <details><summary>Hint</summary>Name in front, number and TCP or UDP behind</details>

---

Previous: [Episode 08](../../season-1-foundations/ep08-ipv6-and-eui-64/README.md) | [All labs](../../README.md) | Next: [Episode 10](../../season-1-foundations/ep10-my-pc-has-no-network/README.md)

<sub>Tested in Packet Tracer 9.2.0 as one complete lab. Independent training by Home Lab IT. Not affiliated with or endorsed by Cisco. CCNA, Cisco and Packet Tracer are trademarks of Cisco Systems, Inc.</sub>

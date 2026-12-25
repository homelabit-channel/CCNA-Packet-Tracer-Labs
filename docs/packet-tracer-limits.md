# What Packet Tracer cannot do

You will find these commands in books and videos. In Packet Tracer 9.2.0, they do not exist, or they do nothing. So the guides use another way. This list comes from our own tests with the C9200L (IOS XE 17.12.5) and the router 4331. Another version can be different.

## Commands that do not exist

| Topic | Not possible | Use this |
|---|---|---|
| Ports | `duplex`, `clear counters`, `show interfaces description` | `show interfaces status` |
| Ports | `show interfaces status err-disabled` | `show interfaces status` |
| Ports | `errdisable recovery` | `shutdown` and `no shutdown` on the port |
| Ping | `ping ... source ... repeat ...` in one line | `ping`, then answer the questions |
| Ping | The DF bit | - |
| Spanning tree | `show spanning-tree root`, `show spanning-tree inconsistentports` | `show spanning-tree vlan 10` |
| LLDP | `lldp transmit`, `lldp receive` on a port | `lldp run` for the whole switch |
| ARP | `show ip arp` with an address | `show ip arp` |
| OSPF | `ip ospf 1 area 0` on a port | `network ... area 0` in `router ospf 1` |
| OSPF | `default-information originate always` | Without the word `always`, with a default route |
| OSPFv3 | `router ospfv3` | `ipv6 router ospf 1` |
| Static routes | Port, next hop and distance together | Next hop and distance only |
| HSRP | Another tracking step than 10 | `standby 10 track GigabitEthernet1/0/24` |
| VRRP | Version 3 | `vrrp 10 ip` and `vrrp 10 priority` |
| ACL | `log` in a standard list | It works in an extended list |
| ACL | `ip access-list resequence` | Put a line between with a free number |
| AAA | `aaa group server`, `test aaa` | `aaa authentication login default group tacacs+ local` |
| IPsec | IKEv2, SHA-256 | IKEv1 with SHA-1, only for learning |
| Storm control | Packets per second | Percent, for example `level 5.00` |
| DHCP snooping | `show ip dhcp snooping statistics` | `show ip dhcp snooping binding` |
| DNS | MX records | A and CNAME records |
| SNMP | `snmp-server view` | A group and a user without a view |
| Wi-Fi | WPA3 on the access point | WPA2-PSK with AES |

## Results that are not real

- **Error counters** in `show interfaces`: every port shows the same numbers. Do not use them to learn about CRC errors.
- **Uptime** in `show version`: it is a fixed value.
- **`Nbrs F/C`** in `show ip ospf interface brief`: always `0/0`.
- **ARP inspection**: it takes the commands, but in our test it blocked nothing.
- **MTU**: OSPF does not check it.
- **Excluded addresses** in `show ip dhcp pool`: it counts the lines, not the addresses.

## Small differences

- The ports are written `Gig1/0/1` in the output, not `Gi1/0/1`.
- As the source of a ping, type the long name: `GigabitEthernet1/0/10`.
- New C9200L switches use Rapid PVST+ from the start.
- The access point has its own power. It does not take PoE.

Found something else? Please open an issue.

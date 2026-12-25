# Before you start

Read this page once. It answers the questions that most people have in the first lab.

## 1. What you need

- [ ] A computer with **Cisco Packet Tracer**. The labs were tested with version **9.2.0**. You get the program with a free account of the Cisco Networking Academy.
- [ ] About one hour for one lab.
- [ ] Paper and a pencil. Draw the layout yourself. You learn it faster.

## 2. Which devices to take

| In the guide | In Packet Tracer | Used for |
|---|---|---|
| C9200L-24T-4G | Network Devices, Switches, **9200L** (C9200L-24T-4G) | Most switches. With `ip routing`, it also plays a router |
| 3650-24PS | Network Devices, Switches, **3650-24PS** | Only Episode 14, because it has PoE |
| 2960-24TT | Network Devices, Switches, **2960** | The "forbidden" switch in Episodes 17 and 19 |
| 4331 | Network Devices, Routers, **ISR4331** | Real routers |
| PC-PT, Laptop-PT, Server-PT | End Devices | PC1, LAPTOP, DEB01, SRV1 |
| IP Phone 7960 | End Devices, **7960** | Only Episode 14 |
| AccessPoint-PT | Network Devices, Wireless Devices, **AP-PT** | Episodes 14 and 21 |

Every lab starts with new, empty devices. Each lab folder also has a **start file** (`epXX-start.pkt`) with the devices, cables and PC addresses, but without commands. It needs Packet Tracer 9.2.0 or newer.

If you build it yourself, change the name of each device in Packet Tracer (tab Config, Global Settings, Display Name), so it is the same as in the layout.

## 3. Cables

- Click the orange lightning (**Connections**). The first symbol chooses the cable for you, but it also chooses the port. So better take a copper cable and choose the port from the table.
- PC, server or router to a switch: **copper straight-through**. Switch to switch, router to router, or PC directly to a router: **copper cross-over**.
- `Gi1/0/1` in the guide is `GigabitEthernet1/0/1` in the menu. `Fa0` is `FastEthernet0`.
- Orange light: wait about 30 seconds. The switch checks for loops first. **Fast Forward Time** (bottom left) makes it faster.

## 4. How to paste the commands

1. Click the device, tab **CLI**. Press **Enter** one time, until you see `Switch>` or `Router>`.
2. If it asks `Would you like to enter the initial configuration dialog?`, type `no`.
3. Copy one block from the guide, and click **Paste** in the CLI window.
4. PCs and laptops: tab **Desktop**, **Command Prompt**.

**One block at a time.** Read what the switch says before you paste the next one.

### Why is there an empty line after `show`?

A long output stops with `--More--`, and waits for a key. The line after each `show` has 12 spaces. They answer `--More--` for you. If you type by hand, press the space bar until the prompt is back. If you forget this, the first letter of the next command is lost.

### The first lines are always the same

```text
no ip domain lookup
line console 0
logging synchronous
exec-timeout 0 0
exit
```

They stop the long wait after a typing mistake, keep messages out of your command, and keep the console open. `exec-timeout 0 0` is only for a lab.

## 5. How to read a guide

| Part | What you do |
|---|---|
| Layout, devices, cables, addresses | Build the lab. Then tick the build checklist |
| Lab steps | Paste, look, compare with "You should see" |
| Fault | We break something on purpose. **Stop here for one minute**, and think about the reason before you read on |
| Your turn | Two small tasks without a solution |

The boxes `- [ ]` cannot be clicked in this view. Use the [progress list](progress.md), or print the page.

## 6. When it does not work

| You see | Try this |
|---|---|
| The first ping is lost, the others work | This is normal. The device asks for the MAC address first (ARP) |
| All pings are lost right after a change | Wait 30 seconds, and ping again |
| The light at the cable is red | Is the port `shutdown`? Is the cable in the right port? |
| `% Invalid input detected at '^' marker.` | Look at the `^`. Is the first letter missing? Are you in the right mode? |
| `% Incomplete command.` | Something is missing at the end |
| The command does not exist | Look at [What Packet Tracer cannot do](packet-tracer-limits.md) |
| A PC has the address 169.254.x.x | It got no answer from DHCP. Wait, then `ipconfig /renew` |
| Nothing helps | Close without saving, open your saved file, and do the step again |

**Save before each fault.** Then you can come back in one second.

## 7. Ready?

Start with [Episode 02](../season-1-foundations/ep02-how-data-travels/README.md), or go back to [all labs](../README.md).

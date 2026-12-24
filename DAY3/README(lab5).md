# Day 06 – Analyzing Ethernet Switching | CCNA Lab

## Overview

This Cisco Packet Tracer lab explores how Layer 2 switches forward Ethernet frames, discover MAC addresses, and build dynamic MAC address tables. ARP and ICMP traffic are examined in Simulation Mode to understand how devices communicate within a local area network (LAN).

## Lab Objectives

- Analyze ARP requests and replies.
- Observe broadcast and unicast Ethernet traffic.
- Understand how switches learn source MAC addresses.
- Verify connectivity using ICMP ping.
- Inspect and clear dynamic MAC address tables.

## Network Topology

```text
PC1 ---- Fa0/1                      Fa0/1 ---- PC3
               SW1 --- Gi0/1 : Gi0/1 --- SW2
PC2 ---- Fa0/2                      Fa0/2 ---- PC4
```

Two Cisco 2960 switches connect four PCs in the same subnet, 192.168.1.0/24. The switches are interconnected through their Gigabit Ethernet interfaces.

| Device | IP Address | Subnet Mask | Switch Interface |
|---|---|---|---|
| PC1 | 192.168.1.1 | 255.255.255.0 | SW1 Fa0/1 |
| PC2 | 192.168.1.2 | 255.255.255.0 | SW1 Fa0/2 |
| PC3 | 192.168.1.3 | 255.255.255.0 | SW2 Fa0/1 |
| PC4 | 192.168.1.4 | 255.255.255.0 | SW2 Fa0/2 |

All PCs are in the same LAN and VLAN. A router or default gateway is not required for communication between these hosts.

## Lab Procedure

### Step 1: Predict the traffic between PC1 and PC3

Initially, assume that both switches have no learned host MAC addresses and the PCs have empty ARP caches.

When PC1 tries to reach PC3, it must resolve PC3's IP address to a MAC address before sending the ICMP traffic.

| Message | Source | Destination | Forwarding |
|---|---|---|---|
| ARP request | PC1 | Broadcast | Flooded across the LAN |
| ARP reply | PC3 | PC1 | Unicast |
| ICMP echo request | PC1 | PC3 | Unicast |
| ICMP echo reply | PC3 | PC1 | Unicast |

The initial ARP request uses the broadcast MAC address `FFFF.FFFF.FFFF`. SW1 forwards it toward PC2 and SW2. SW2 forwards it toward PC3 and PC4. Only PC3 owns the requested IP address and responds.

Both switches learn MAC addresses by examining the **source MAC address** of incoming frames and recording the ingress interface.

### Step 2: Observe ARP and ICMP in Simulation Mode

1. Open the Packet Tracer lab.
2. Switch from **Realtime** to **Simulation** mode.
3. In **Edit Filters**, select ARP and ICMP.
4. Open **PC1 → Desktop → Command Prompt**.
5. Execute:

```text
ping 192.168.1.3
```

6. Use **Capture/Forward** to follow the traffic one event at a time.
7. Click the packet envelopes to inspect the source and destination addresses.

Expected message flow:

```text
ARP request:       PC1 → SW1 → PC2
                   PC1 → SW1 → SW2 → PC3
                   PC1 → SW1 → SW2 → PC4

ARP reply:         PC3 → SW2 → SW1 → PC1

ICMP echo request: PC1 → SW1 → SW2 → PC3

ICMP echo reply:   PC3 → SW2 → SW1 → PC1
```

Once the destination MAC address is known, the switches can forward the ping frames toward the intended destination instead of flooding them.

### Step 3: Generate traffic from all four PCs

Return to **Realtime** mode. Send pings from PC1 and PC2 so that both switches observe traffic from every host.

**PC1:**

```text
ping 192.168.1.3
```

**PC2:**

```text
ping 192.168.1.4
```

The expected result is successful communication. If the initial ping times out during ARP resolution, repeat the command and verify connectivity.

Optional: Display a PC's ARP cache using:

```text
arp -a
```

### Step 4: Examine the MAC address table

Open the CLI of both switches and enter privileged EXEC mode.

**SW1:**

```text
SW1> enable
SW1# show mac address-table
```

**SW2:**

```text
SW2> enable
SW2# show mac address-table
```

Expected dynamic MAC address mappings after successful pings:

| Host MAC Address | SW1 Port | SW2 Port |
|---|---|---|
| PC1 MAC | Fa0/1 | Gi0/1 |
| PC2 MAC | Fa0/2 | Gi0/1 |
| PC3 MAC | Gi0/1 | Fa0/1 |
| PC4 MAC | Gi0/1 | Fa0/2 |

The actual hexadecimal MAC addresses depend on the Packet Tracer devices. Use each switch's output to identify them.

SW1 knows that PC3 and PC4 are reachable through the uplink to SW2. Similarly, SW2 learns PC1 and PC2 through its uplink to SW1. A switch can associate multiple MAC addresses with the same interface.

### Step 5: Clear dynamic MAC addresses

Run the following commands on both switches.

**SW1:**

```text
SW1# clear mac address-table dynamic
SW1# show mac address-table
```

**SW2:**

```text
SW2# clear mac address-table dynamic
SW2# show mac address-table
```

The learned dynamic host entries should disappear until new traffic causes them to be learned again. Static or system entries may remain.

Clearing a switch's MAC address table does **not** clear the ARP table on a PC. If a PC already knows the destination MAC address and the switch has forgotten it, an unknown unicast frame may be flooded until the switch relearns the required addresses.

## Important Networking Concepts

| Concept | Description |
|---|---|
| Ethernet | A family of networking standards commonly used in wired LANs |
| MAC address | A Layer 2 hardware address, typically 48 bits |
| ARP | Resolves an IPv4 address to a MAC address on the local link |
| Broadcast | Traffic delivered to all hosts in the same broadcast domain |
| Unicast | Traffic addressed to one destination |
| Unknown unicast | A unicast frame whose destination MAC is absent from the switch's forwarding table |
| Flooding | Forwarding a frame through eligible ports in the VLAN, excluding its ingress port |
| MAC address table | Maps MAC addresses and VLANs to switch interfaces |
| ICMP | Internet Control Message Protocol, used by ping to test reachability |
| Dynamic entry | A MAC address learned automatically from incoming frames |

## ARP Table vs MAC Address Table

| Feature | ARP Table | MAC Address Table |
|---|---|---|
| Mapping | IPv4 address → MAC address | MAC address and VLAN → interface |
| Maintained by | IP-capable devices, including PCs and routers | Ethernet switches |
| Purpose | Resolve local next-hop hardware address | Forward Ethernet frames |

## Key Commands

| Command | Device | Purpose |
|---|---|---|
| `ping 192.168.1.3` | PC1 | Test connectivity to PC3 |
| `ping 192.168.1.4` | PC2 | Test connectivity to PC4 |
| `arp -a` | PC | Display ARP cache |
| `enable` | Switch | Enter privileged EXEC mode |
| `show mac address-table` | Switch | View learned MAC addresses |
| `clear mac address-table dynamic` | Switch | Remove dynamic MAC address entries |

## Verification Checklist

- [ ] Observe ARP broadcast and unicast reply in Simulation Mode.
- [ ] Verify ICMP connectivity between PC1 and PC3.
- [ ] Verify ICMP connectivity between PC2 and PC4.
- [ ] Identify all four host MAC addresses in both switch tables.
- [ ] Confirm remote hosts are learned through Gi0/1.
- [ ] Clear dynamic MAC entries on both switches.
- [ ] Verify that dynamic entries have been removed or relearned only after fresh traffic.

## Key Learnings

- A Layer 2 switch learns from source MAC addresses and forwards based on destination MAC addresses.
- ARP discovers the destination MAC address for communication within the same IPv4 subnet.
- Broadcast and unknown unicast frames are flooded within their VLAN.
- Known unicast frames are forwarded toward the appropriate interface.
- Dynamic MAC address entries can be cleared and automatically relearned as traffic flows.

The verification checklist is intended for recording actual Packet Tracer results; the results described above are expected outcomes.

## References

- [Jeremy's IT Lab – Day 6 Lab: Analyzing Ethernet Switching](https://www.youtube.com/watch?v=Ig0dSaOQDI8)
- [Jeremy's IT Lab – Ethernet LAN Switching (Part 2)](https://www.youtube.com/watch?v=5q1pqdmdPjo)

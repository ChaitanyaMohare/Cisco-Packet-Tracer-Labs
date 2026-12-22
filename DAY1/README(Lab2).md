# CCNA Day 02 | Connecting Network Devices

**Course:** CCNA 200-301 — Jeremy's IT Lab  
**Tool:** Cisco Packet Tracer  
**Topic:** Ethernet Interfaces, Copper Cabling and Fiber-Optic Connections

## Overview

This lab demonstrates how to construct a multi-router network by selecting the correct physical transmission media for each connection. Cable selection depends on the network interfaces, the devices being connected, and the distance between them.

## Objectives

- Connect end devices, switches and routers using suitable cables.
- Understand straight-through and crossover Ethernet wiring.
- Choose copper or fiber-optic media based on distance.
- Differentiate single-mode and multimode fiber.
- Apply traditional cable selection rules with Auto-MDI/MDIX assumed unavailable.

## Device Inventory

| Device | Labels | Quantity |
| --- | --- | ---: |
| Router | R1–R4 | 4 |
| Switch | SW1–SW8 | 8 |
| PC | PC1–PC3 | 3 |
| Server | SRV1 | 1 |

## Network Topology

```mermaid
flowchart TD
    R1["R1"] ---|3 km · SMF| R3["R3"]
    R1 -.-|50 m · Crossover| R2["R2"]
    R3 ---|250 m · MMF| R4["R4"]

    subgraph LAN1["LAN 1"]
        SW1["SW1"] -.- SW2["SW2"]
        SW1 -.- SW3["SW3"]
        SW2 -.- SW4["SW4"]
        SW3 --- PC1["PC1"]
        SW4 --- PC2["PC2"]
    end

    subgraph LAN2["LAN 2"]
        SW5["SW5"] -.- SW6["SW6"]
        SW5 -.- SW7["SW7"]
        SW6 -.- SW8["SW8"]
        SW7 --- PC3["PC3"]
        SW8 --- SRV1["SRV1"]
    end

    R2 --- SW1
    R2 --- SW2
    R4 --- SW5
    R4 --- SW6
```

**Legend:** Solid lines represent copper straight-through or labeled fiber links. Dashed lines represent copper crossover links. SMF = single-mode fiber; MMF = multimode fiber.

## Cable Selection and Connections

### 1. End Devices to Switches

Use copper straight-through cables because legacy PC/server and switch Ethernet interfaces have complementary transmit and receive pin assignments.

| End Device | Switch | Cable Type |
| --- | --- | --- |
| PC1 | SW3 | Straight-through |
| PC2 | SW4 | Straight-through |
| PC3 | SW7 | Straight-through |
| SRV1 | SW8 | Straight-through |

### 2. Switch to Switch

Use copper crossover cables to exchange the transmit and receive pairs under the lab's legacy cabling assumptions.

| Source | Destination | Cable Type |
| --- | --- | --- |
| SW3 | SW1 | Crossover |
| SW1 | SW2 | Crossover |
| SW4 | SW2 | Crossover |
| SW7 | SW5 | Crossover |
| SW5 | SW6 | Crossover |
| SW8 | SW6 | Crossover |

### 3. Switch to Router

| Switch | Router | Cable Type |
| --- | --- | --- |
| SW1 | R2 | Straight-through |
| SW2 | R2 | Straight-through |
| SW5 | R4 | Straight-through |
| SW6 | R4 | Straight-through |

### 4. Router to Router

| Source | Destination | Distance | Selected Cable | Reason |
| --- | --- | ---: | --- | --- |
| R1 | R2 | 50 m | Copper crossover | Within the standard 100 m copper Ethernet limit |
| R1 | R3 | 3 km | Single-mode fiber | Long-distance optical connection |
| R3 | R4 | 250 m | Multimode fiber | Beyond copper reach; suitable multimode optics can support this distance |

The original lab uses the Packet Tracer fiber connection option for both optical links. Select compatible optical interfaces in the simulator; actual deployments require matching transceivers, fiber type, speed and optical reach.

## Key Networking Concepts

### Ethernet Pin Assignments

For traditional 10BASE-T and 100BASE-TX interfaces:

| Device | Transmit (TX) Pins | Receive (RX) Pins |
| --- | --- | --- |
| PC / Server | 1, 2 | 3, 6 |
| Router | 1, 2 | 3, 6 |
| Switch | 3, 6 | 1, 2 |

A straight-through cable preserves pin numbering. A crossover cable exchanges the transmit and receive wire pairs. Gigabit copper Ethernet uses all four pairs, so its signaling differs from this simplified 10/100 Mbps example.

### Auto-MDI/MDIX

Modern supported Ethernet ports can automatically adapt to either copper cable wiring. This lab deliberately uses traditional cable selection rules to reinforce the underlying concepts.

### Copper vs. Fiber

| Feature | Copper Ethernet | Multimode Fiber | Single-mode Fiber |
| --- | --- | --- | --- |
| Signal | Electrical | Optical | Optical |
| Typical Application | Local network | Building and data center links | Long-distance WAN and telecom |
| Common Reach | Up to 100 m | Hundreds of metres with suitable optics | Kilometres with suitable optics |
| Electromagnetic Interference | Susceptible | Immune | Immune |

## Lab Procedure

1. Open the Day 02 lab topology in Cisco Packet Tracer.
2. Select the connection tool and manually choose the cable types.
3. Connect the PCs and server to their assigned switches.
4. Interconnect the switches using crossover cables.
5. Attach the router-facing switch links using straight-through cables.
6. Connect the routers using the distance-based cable choices above.
7. Check the 17 physical links against the topology and save the lab file.

## Validation Checklist

- [ ] 8 straight-through links
- [ ] 7 crossover links
- [ ] 2 fiber-optic links
- [ ] All devices use compatible interfaces.
- [ ] The completed Packet Tracer project is saved.

**Expected outcome:** A correctly cabled physical network topology using 17 links.

**Scope:** The exercise demonstrates physical connectivity and cable selection. IP addressing, routing, interface activation and successful end-to-end traffic tests are not established by cabling alone. Those results are outside this lab and have not been verified here.

## References

- [Jeremy's IT Lab — Day 02 Lab: Connecting Devices](https://www.youtube.com/watch?v=K6Qt23sY68Y)
- [Jeremy's IT Lab — Day 02 Lecture: Interfaces and Cables](https://www.youtube.com/watch?v=ieTH5lVhNaY)
- [Cisco Packet Tracer — Connection Types](https://tutorials.ptnetacad.net/help/default/connectionsLinks.htm)

The lab scenario is credited to Jeremy's IT Lab. This README is an independently written learning summary.

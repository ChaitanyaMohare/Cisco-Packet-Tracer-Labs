# CCNA Day 01 | Introduction to Cisco Packet Tracer

A foundational networking lab that models two enterprise branch networks connected through a simulated Internet. The lab introduces network devices, logical topology design, and physical connectivity using Cisco Packet Tracer.

**Course:** CCNA 200-301 — Jeremy's IT Lab  
**Lab:** Day 01 — Packet Tracer Introduction

## Objectives

- Identify the roles of routers, switches, firewalls, clients, and servers.
- Build a multi-site network topology in Cisco Packet Tracer.
- Select appropriate device models and connect their interfaces.
- Understand the difference between local network connectivity and connectivity between networks.
- Recognize the purpose of firewalls at different points in an enterprise network.

## Network Topology

```mermaid
flowchart TD
    INET(("Internet"))
    LAP["External laptop"]
    subgraph NY["New York Branch"]
        FW1["FW1 · ASA 5505"]
        R1["R1 · Cisco 2911"]
        SW1["SW1 · Cisco 2960"]
        PC1["PC1"]
        PC2["PC2"]
        FW1 --- R1 --- SW1
        SW1 --- PC1
        SW1 --- PC2
    end
    subgraph TK["Tokyo Branch"]
        R2["R2 · Cisco 2911"]
        FW2["FW2 · ASA 5505"]
        SW2["SW2 · Cisco 2960"]
        SRV1["SRV1"]
        SRV2["SRV2"]
        R2 --- FW2 --- SW2
        SW2 --- SRV1
        SW2 --- SRV2
    end
    INET --- FW1
    INET --- R2
    INET --- LAP
```

The New York branch represents an employee network, while the Tokyo branch represents a server network. The external laptop represents a potentially untrusted Internet device in this educational scenario.

## Device Inventory

| Device | Model | Quantity | Role |
| --- | --- | ---: | --- |
| Router | Cisco 2911 | 2 | Forwards IP packets between networks |
| Switch | Cisco 2960 | 2 | Connects local devices and forwards Ethernet frames |
| Firewall | Cisco ASA 5505 | 2 | Enforces configured traffic filtering policies |
| PC | PC-PT | 2 | Represents client workstations |
| Server | Server-PT | 2 | Represents hosts that provide network services |
| Laptop | Laptop-PT | 1 | Represents an external, untrusted host |
| Internet | Provided lab network | 1 | Represents inter-site connectivity |

## Lab Procedure

1. Open Cisco Packet Tracer and load the Day 01 starter lab.
2. Add two Cisco 2911 routers, two Cisco 2960 switches, and two ASA 5505 firewalls from **Network Devices**.
3. Add two PCs, two servers, and one laptop from **End Devices**.
4. Arrange the devices into the New York and Tokyo branches, following the topology above.
5. Open **Connections** and select **Automatically Choose Connection Type** (the lightning-bolt option).
6. Connect the devices according to the link inventory below.
7. Inspect the topology and save the project as a `.pkt` file.

### Link Inventory

| Device A | Device B |
| --- | --- |
| PC1 | SW1 |
| PC2 | SW1 |
| SW1 | R1 |
| R1 | FW1 |
| FW1 | Internet |
| Internet | R2 |
| R2 | FW2 |
| FW2 | SW2 |
| SW2 | SRV1 |
| SW2 | SRV2 |
| External laptop | Internet |

The automatic connection tool selects a compatible cable and available interfaces. Manual interface numbering and cable selection are not required in this introductory lab.

## Cabling Concepts

| Cable | Typical Use |
| --- | --- |
| Copper straight-through | PC to switch, server to switch, switch to router |
| Copper crossover | Traditionally used for similar Ethernet interfaces, such as switch to switch |
| Console | Local management and configuration of a router or switch |
| Fiber optic | Optical links between compatible interfaces |
| Serial | Traditional router-to-router WAN links |

Modern Ethernet interfaces that support Auto-MDI/MDIX can often work with either copper Ethernet cable type. This table is supplementary background; the video uses automatic cable selection.

## Intended Traffic Flow

If the New York PC needs to access a Tokyo server, the intended path is:

```text
PC1 -> SW1 -> R1 -> FW1 -> Internet -> R2 -> FW2 -> SW2 -> SRV1
```

- The local switch forwards frames within the employee LAN.
- Routers forward packets between different IP networks.
- Firewalls apply the security policies required to permit or deny traffic.
- The destination switch delivers frames to the server's network interface.

## Key Networking Concepts

| Concept | Description |
| --- | --- |
| LAN | A local network connecting nearby devices |
| WAN | Connectivity across geographically separated networks |
| MAC address | An identifier used for Ethernet frame forwarding |
| IP address | A logical address used for IP communication |
| Network interface | A physical or logical port used for network connectivity |
| Network topology | The arrangement of devices and their links |

## Validation Checklist

- [ ] All required devices are present and labeled.
- [ ] The New York and Tokyo branches match the topology.
- [ ] All eleven connections in the link inventory are present.
- [ ] The Packet Tracer project is saved.

**Lab scope:** This exercise covers topology construction and cabling only. IP addressing, routing, firewall rules, and successful ping tests are not configured or verified by this introductory exercise. A physical connection alone does not establish end-to-end communication.

## References

- [Jeremy's IT Lab — CCNA Day 01: Packet Tracer Introduction](https://www.youtube.com/watch?v=a1Im6GYaSno)
- [Jeremy's IT Lab — CCNA Day 01: Network Devices](https://www.youtube.com/watch?v=H8W9oMNSuwo)
- [Cisco Packet Tracer — Connection Types](https://tutorials.ptnetacad.net/help/default/connectionsLinks.htm)

The lab scenario and course credit belong to Jeremy's IT Lab. This README is an independently written learning summary.

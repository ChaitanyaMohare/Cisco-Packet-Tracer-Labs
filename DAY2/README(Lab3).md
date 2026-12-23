# Day 03 – OSI Model & TCP/IP

## Overview
This CCNA lab explores how network devices communicate using the OSI and TCP/IP models. Cisco Packet Tracer's Simulation Mode is used to inspect network traffic, understand protocol data units (PDUs), and observe DHCP communication.

## Tools Used
- Cisco Packet Tracer
- 2 Cisco 2911 routers (R1, R2)
- 2 Cisco 2960-24TT switches (SW1, SW2)
- 1 PC (PC1)
- 1 server (SRV1)

## Network Topology

```mermaid
flowchart LR
    SRV1["SRV1<br/>192.168.1.100"] --- SW1["SW1"]
    PC1["PC1<br/>DHCP Client"] --- SW2["SW2"]
    SW2 --- SW1
    SW1 --- R1["R1"]
    R1 --- R2["R2"]
```

### IP Addressing

| Device | Interface | IP Address | Subnet Mask |
| --- | --- | --- | --- |
| SRV1 | FastEthernet0 | 192.168.1.100 | 255.255.255.0 |
| R1 | G0/0 | 192.168.1.1 | 255.255.255.0 |
| R1 | G0/1 | 10.0.0.1 | 255.255.255.0 |
| R2 | G0/0 | 10.0.0.2 | 255.255.255.0 |
| PC1 | FastEthernet0 | Assigned via DHCP | Assigned via DHCP |

## OSI Model

| Layer | Name | Main Function | PDU |
| --- | --- | --- | --- |
| 7 | Application | Network services | Data |
| 6 | Presentation | Data representation | Data |
| 5 | Session | Session management | Data |
| 4 | Transport | Application-to-application communication | TCP segment / UDP datagram |
| 3 | Network | IP addressing and routing | Packet |
| 2 | Data Link | Local network delivery using MAC addresses | Frame |
| 1 | Physical | Signal transmission | Bits |

## Lab Procedure

### Task 1: Analyze Network Traffic

1. Open the Day 03 Packet Tracer lab.
2. Switch from **Realtime** to **Simulation** mode.
3. Use **Capture/Forward** to inspect individual events.
4. Select a PDU envelope or event and open its **OSI Model** tab.
5. Examine incoming and outgoing PDU details to identify the layers and protocols in use.

A red cross on a PDU can indicate that a device discarded traffic that it does not need to process. This does not necessarily mean that the network is down.

### Task 2: Release and Renew PC1's IP Address

Open **PC1 → Desktop → Command Prompt** and run:

```bash
ipconfig /release
ipconfig /renew
ipconfig
```

Use Simulation Mode and filter for DHCP to observe the address assignment process.

### DHCP DORA Process

| Step | Message | Description |
| --- | --- | --- |
| 1 | Discover | Client searches for DHCP servers. |
| 2 | Offer | Server offers an IP address. |
| 3 | Request | Client requests the offered address. |
| 4 | Acknowledge | Server confirms the address lease. |

DHCP operates at the application layer and uses UDP ports 67 (server) and 68 (client).

### Task 3: Verify Connectivity

```bash
ping 192.168.1.100
ping 192.168.1.1
```

Successful replies from SRV1 and R1 confirm local network connectivity.

## Key Concepts

- **Encapsulation:** Protocol headers and, at Layer 2, a trailer are added to data before transmission.
- **Decapsulation:** Protocol information is processed and removed as data moves up the receiving device's network stack.
- **Layer 2:** Switches forward Ethernet frames using MAC addresses.
- **Layer 3:** Routers forward IP packets between networks.
- **Layer 4:** TCP and UDP use port numbers to identify applications.
- **Layer 7:** Protocols such as DHCP and DNS provide application-layer services.

```text
Data → Segment/Datagram → Packet → Frame → Bits
```

## Lab Observations

- The topology shows active link indicators.
- Simulation events are visible between network devices.
- DHCP renewal and ping results should be verified to confirm successful operation.

## Learning Outcomes

- Understand the seven layers of the OSI model.
- Identify the role of each networking layer.
- Analyze network traffic through Packet Tracer Simulation Mode.
- Understand encapsulation and decapsulation.
- Identify DHCP messages and their role in IP address allocation.
- Develop fundamental network troubleshooting skills.

## Learning Resource

[Jeremy's IT Lab – How the TCP/IP Model Actually Works (Day 03)](https://www.youtube.com/watch?v=yM-XNq9ADlI)

[Jeremy's IT Lab – Day 03 OSI Model Lab](https://www.youtube.com/watch?v=7nmYoL0t2tU)

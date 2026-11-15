# 01 - Topology, Devices, and Connections
The following section will describe the design of the network, incliding tiers, devices used, and how they are connected
<br>
## Introduction
My Lab Simulates a Mid-Size single site enterprise network
## Proposed Architecture

The design uses a collapsed core/distribution layer. Two proposed Layer 3 switches provide routing and gateway redundancy; three access switches connect end devices and services. pfSense sits between the internal network and the simulated external network.

## Device Inventory

| Device name | Proposed role | Platform/image | Status / notes |
|---|---|---|---|
| L3-Multilayer-SW1 | Core/distribution, VLAN gateways, routing | Cisco image — confirm Layer 3 feature support | Planned |
| L3-Multilayer-SW2 | Redundant core/distribution | Cisco image — confirm Layer 3 feature support | Planned |
| Access-SW1 | User access | Cisco IOSvL2 | Planned |
| Access-SW2 | Server or user access | Cisco IOSvL2 | Planned |
| Access-SW3 | Management/admin access | Cisco IOSvL2 | Planned |
| pfSense | Perimeter firewall and NAT | pfSense CE | Planned |
| Ubuntu-Server | DHCP, DNS, NTP, HTTP, logging/monitoring as supported | Ubuntu Server | Planned |
| Ubuntu-Admin-PC | Management workstation | Ubuntu desktop or suitable endpoint | Planned |
| GNS3 NAT node | Simulated external connectivity | GNS3 built-in node | Planned |

## Topology Diagram
<img src="../images/SMB-Topology-View.png" alt="Project Screenshot" width="750"/>

## Design Rationale

- **Collapsed core/distribution:** reduces complexity for a single-site lab while retaining a redundant Layer 3 design.
- **Separate access layer:** groups endpoint connectivity and applies access-port controls.
- **Perimeter firewall:** establishes a policy boundary between internal networks and external connectivity.
- **Dedicated management network:** separates administrative access from ordinary user traffic.
## Single Link Connections

This table documents the physical connections in the GNS3 SMB enterprise network topology.

| Device | Interface | Connected to | Purpose |
|---|---|---|---|
| Simulated ISP (NAT) | `nat0` | `em0` — pfSense-Firewall | WAN link to edge firewall |
| pfSense-Firewall | `em0` | `nat0` — Simulated ISP | WAN link to ISP |
| pfSense-Firewall | `em1` | `Gi0/0` — HQ-Core-L3SW1 | Uplink to core switch 1 |
| pfSense-Firewall | `em2` | `Gi0/0` — HQ-Core-L3SW2 | Uplink to core switch 2 |
| HQ-Core-L3SW1 | `Gi0/1` | `Gi0/1` — HQ-Core-L3SW2 | Core-to-core link; intended EtherChannel member |
| HQ-Core-L3SW1 | `Gi1/1` | `Gi1/1` — HQ-Core-L3SW2 | Core-to-core link; intended EtherChannel member |
| HQ-Core-L3SW1 | `Gi0/2` | `Gi0/0` — Access-SW1 | Access switch uplink |
| HQ-Core-L3SW1 | `Gi0/3` | `Gi0/0` — Access-SW2 | Access switch uplink |
| HQ-Core-L3SW1 | `Gi1/0` | `Gi0/0` — Access-SW3 | Access switch uplink |
| HQ-Core-L3SW2 | `Gi0/1` | `Gi0/1` — HQ-Core-L3SW1 | Core-to-core link; intended EtherChannel member |
| HQ-Core-L3SW2 | `Gi1/1` | `Gi1/1` — HQ-Core-L3SW1 | Core-to-core link; intended EtherChannel member |
| HQ-Core-L3SW2 | `Gi0/2` | `Gi0/1` — Access-SW1 | Redundant access switch uplink |
| HQ-Core-L3SW2 | `Gi0/3` | `Gi0/1` — Access-SW2 | Redundant access switch uplink |
| HQ-Core-L3SW2 | `Gi1/0` | `Gi0/1` — Access-SW3 | Redundant access switch uplink |
| Access-SW1 | `Gi0/2` | `Eth0` — Management-PC | Management workstation access port |
| Access-SW1 | `Gi0/3` | `Eth0` — HR-PC | HR workstation access port |
| Access-SW1 | `Gi1/0` | `Eth0` — Sales-PC | Sales workstation access port |
| Access-SW1 | `Gi1/1` | `Eth0` — Finance-PC | Finance workstation access port |
| Access-SW2 | `Gi0/2` | `Eth0` — Ubuntu-Server | Infrastructure server access port |
| Access-SW3 | `Gi0/2` | `Eth0` — Ubuntu-Admin-PC | Administrative workstation access port |

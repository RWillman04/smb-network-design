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
<img src="./images/SMB-Topology-View.png" alt="Project Screenshot" width="750"/>
## Interface and Link Map

## Design Rationale

- **Collapsed core/distribution:** reduces complexity for a single-site lab while retaining a redundant Layer 3 design.
- **Separate access layer:** groups endpoint connectivity and applies access-port controls.
- **Perimeter firewall:** establishes a policy boundary between internal networks and external connectivity.
- **Dedicated management network:** separates administrative access from ordinary user traffic.

## Validation Checklist

- [ ] Every device in the diagram exists in GNS3.
- [ ] Every link has both endpoint interface IDs documented.
- [ ] Trunks and routed links are clearly distinguished.
- [ ] The selected core image supports the Layer 3 functions required by the design.
- [ ] Diagram matches the saved GNS3 project.

# Small-to-Medium Business Network Design

**Status:** In progress — design and implementation are not yet fully validated  
**Author:** Ryan Willman  
**Platform:** GNS3  
**Primary technologies:** Cisco switching and routing concepts, pfSense, Ubuntu Server

## Project Overview

This project designs and implements a simulated network for a fictional small-to-medium business. The proposed design separates departments into VLANs, provides Layer 3 routing between approved networks, protects the network edge with a firewall, and centralizes selected infrastructure services.

The project is intended to demonstrate practical networking skills through configuration, verification, failure testing, and clear technical documentation.

> **Project status:** Features described as planned are not claims of successful implementation. Verification results will be added after each feature is configured and tested.

## Goals

- Segment departmental, server, guest, and management traffic.
- Implement VLANs, 802.1Q trunks, and inter-VLAN routing.
- Use OSPF for dynamic route exchange where supported by the selected images.
- Configure gateway redundancy using HSRP where supported.
- Configure an edge firewall and outbound NAT.
- Provide selected infrastructure services on Ubuntu Server.
- Restrict management access and document access-control decisions.
- Test normal operation and selected failure scenarios.

## Proposed Architecture

The current design uses a collapsed core/distribution layer with two proposed Layer 3 switches, three access switches, a pfSense perimeter firewall, an external/NAT network, and an Ubuntu infrastructure server.

Add the final diagram at `docs/topology-diagram.png` when the device list, interfaces, and links have been confirmed.

## Repository Guide

| Path | Purpose |
|---|---|
| `docs/` | Design decisions, addressing, configuration notes, and subsystem documentation |
| `configs/` | Sanitized text configuration exports; no licensed device images or secrets |
| `images/` | Topology images and selected evidence screenshots |
| `testing/` | Test cases, observed results, and troubleshooting notes |
| `EcorpLab-Fresh.gns3` | GNS3 project file, if included and safe to publish |

## Implementation Sequence

1. Confirm platform compatibility and finalize the device/interface inventory.
2. Finalize the topology, VLANs, subnets, and gateway addresses.
3. Apply base device configuration.
4. Configure VLANs, trunks, access-port security, EtherChannel, and spanning tree.
5. Configure inter-VLAN routing and OSPF.
6. Configure and test HSRP.
7. Configure pfSense and outbound connectivity.
8. Configure DHCP and infrastructure services.
9. Apply and test management restrictions and traffic policies.
10. Record verification results and publish sanitized configuration examples.

## Documentation

- [Topology, devices, and connections](main/01-topology-devices-and-connections.md)
- [IP addressing, subnetting, and VLANs](docs/02-ip-addressing-subnetting-and-vlans.md)
- [Basic device configuration](docs/03-basic-device-config.md)
- [VLAN configuration and port security](docs/04-vlan-configuration-and-port-security.md)
- [EtherChannel and spanning tree](docs/05-etherchannel-and-spanning-tree.md)
- [Inter-VLAN routing and OSPF](docs/06-inter-vlan-routing-and-ospf.md)
- [HSRP configuration](docs/07-hsrp-configuration.md)
- [pfSense configuration](docs/08-pfsense-configuration.md)
- [DHCP configuration](docs/09-dhcp-configuration.md)
- [Infrastructure services](docs/10-infrastructure-services-configuration.md)
- [SNMP and syslog](docs/11-snmp-and-syslog-configuration.md)
- [Firewall and ACL rules](docs/12-firewall-and-acl-rules.md)
- [Open design questions](docs/open-design-questions.md)
- [Verification log](testing/verification-log.md)

## Scope and Limitations

This is a simulated lab, not a production deployment. Results depend on the selected GNS3 appliances, software versions, and available host resources. Any feature that is unsupported by an appliance will be documented as a limitation or implemented with a suitable alternative.

## Security and Publishing Notes

- Do not publish licensed Cisco images, appliance binaries, passwords, private keys, tokens, or other secrets.
- Replace real credentials and sensitive values in configuration exports with placeholders.
- Choose and add a suitable repository license before describing the code or documentation as open source. A public GitHub repository without a license does not automatically grant others permission to reuse its contents.
- Copyright ownership and the permissions granted by a license are separate matters.

## Progress

- [ ] Confirm appliance and image capabilities
- [ ] Finalize topology and interface map
- [ ] Finalize VLAN and IP addressing plan
- [ ] Configure and validate Layer 2 switching
- [ ] Configure and validate Layer 3 routing and gateway redundancy
- [ ] Configure firewall and infrastructure services
- [ ] Complete test evidence
- [ ] Review repository for secrets and licensed files

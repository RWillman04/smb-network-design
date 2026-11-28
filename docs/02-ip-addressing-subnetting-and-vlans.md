### 02 - IP Addressing, Subnetting, and VLANs

#### Overview
This section defines the complete Variable Length Subnet Mask (VLSM) addressing scheme and Virtual Local Area Network (VLAN) allocations. The design utilizes three distinct RFC 1918 private address ranges to provide immediate visual identification of traffic origins:
* `192.168.0.0/16`: User departmental subnets (`/24`) and management (`/24`).
* `172.16.0.0/12`: Server farm infrastructure subnets (`/25`).
* `10.0.0.0/8`: Point-to-point transit routed links between pfSense and the core switches (`/30`).

---

#### IP Addressing Master Table
| VLAN ID | VLAN Name | Network ID | Subnet Mask | HSRP Virtual IP (Gateway) | HQ-Core-L3SW1 SVI | HQ-Core-L3SW2 SVI | Assignment Method |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | HR | `192.168.0.0` | `255.255.255.0` (`/24`) | `192.168.0.1` | `192.168.0.2` | `192.168.0.3` | DHCP |
| **20** | Sales | `192.168.1.0` | `255.255.255.0` (`/24`) | `192.168.1.1` | `192.168.1.2` | `192.168.1.3` | DHCP |
| **30** | Finance | `192.168.2.0` | `255.255.255.0` (`/24`) | `192.168.2.1` | `192.168.2.2` | `192.168.2.3` | DHCP |
| **40** | IT | `192.168.3.0` | `255.255.255.0` (`/24`) | `192.168.3.1` | `192.168.3.2` | `192.168.3.3` | DHCP |
| **50** | Infrastructure | `172.16.0.0` | `255.255.255.128` (`/25`) | `172.16.0.1` | `172.16.0.2` | `172.16.0.3` | Static |
| **60** | Monitoring | `172.16.0.128` | `255.255.255.128` (`/25`) | `172.16.0.129` | `172.16.0.130` | `172.16.0.131` | Static |
| **99** | Management | `192.168.99.0` | `255.255.255.0` (`/24`) | `192.168.99.1` | `192.168.99.2` | `192.168.99.3` | Static |
| **666** | Native VLAN | N/A | N/A | None | None | None | 802.1Q Native Only |
| **999** | Black Hole | N/A | N/A | None | None | None | Unused Ports (Down) |

> **Note on Gateways:** All endpoints and servers must point to the **HSRP Virtual IP (VIP)** as their default gateway. The physical switch SVI addresses are used exclusively for inter-switch routing, OSPF adjacency, and direct SSH device management.

---

#### HSRP Active Gateway Load Balancing
Workloads are balanced symmetrically across both core switches:
| Device Name | HSRP Active VLANs (Priority 110 + Preempt) | HSRP Standby VLANs (Priority 100) |
| :--- | :--- | :--- |
| **HQ-Core-L3SW1** | VLAN 10, 20, 30, 99 | VLAN 40, 50, 60 |
| **HQ-Core-L3SW2** | VLAN 40, 50, 60 | VLAN 10, 20, 30, 99 |

---

#### Static Device Addressing Table
| Device Name | Interface | VLAN | IP Address | Subnet Mask | Default Gateway | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Ubuntu-Server** | `ens3` / `eth0` | 50 | `172.16.0.5` | `255.255.255.128` | `172.16.0.1` | DHCP, DNS, NTP, HTTP |
| **Ubuntu-Mon-Server** | `ens3` / `eth0` | 60 | `172.16.0.135` | `255.255.255.128` | `172.16.0.129` | Rsyslog, SNMP Telemetry |
| **Ubuntu-Admin-PC** | `ens3` / `eth0` | 99 | `192.168.99.10` | `255.255.255.0` | `192.168.99.1` | Secure Management Station |
| **Access-SW1** | `Vlan99` | 99 | `192.168.99.4` | `255.255.255.0` | `192.168.99.1` | Switch Management |
| **Access-SW2** | `Vlan99` | 99 | `192.168.99.5` | `255.255.255.0` | `192.168.99.1` | Switch Management |
| **Access-SW3** | `Vlan99` | 99 | `192.168.99.6` | `255.255.255.0` | `192.168.99.1` | Switch Management |

---

#### Point-to-Point Routed Uplinks
The point-to-point links between pfSense and the core switches use `/30` subnets:
| Local Device | Local Interface | IP Address | Remote Device | Remote Interface | Remote IP Address | Subnet Network |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **pfSense-Firewall** | `em1` | `10.0.0.1/30` | **HQ-Core-L3SW1** | `Gi0/0` | `10.0.0.2/30` | `10.0.0.0/30` |
| **pfSense-Firewall** | `em2` | `10.0.0.5/30` | **HQ-Core-L3SW2** | `Gi0/0` | `10.0.0.6/30` | `10.0.0.4/30` |

---

#### Verification & Screenshots
![Addressing Plan Verification](images/02-addressing-plan.png)

> **Screenshot Instructions:**  
> Capture your subnetting calculation worksheet or a verified ping sweep from the core switches to all static devices. Save to `images/02-addressing-plan.png`.

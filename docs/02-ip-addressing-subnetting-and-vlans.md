# 02 - IP Addressing, Subnetting, and VLAN Plan

> **Phase 2 Implementation**  
> *Defines the RFC 1918 VLSM scheme, VLAN segmentation, HSRP default gateways, and transit links.*

---

### 📋 Template Customization Parameters
If you choose to modify the baseline IP schema, update the tokens below:
* **Department Base Network:** `[YOUR_DEPT_SUPERNET]` *(Default: 192.168.0.0/16)*
* **Server Farm Base Network:** `[YOUR_SERVER_SUPERNET]` *(Default: 172.16.0.0/24)*
* **Transit Link Base Network:** `[YOUR_TRANSIT_SUPERNET]` *(Default: 10.0.0.0/24)*
* **Management VLAN ID:** `[YOUR_MGMT_VLAN]` *(Default: 99)*

---

### 1. Architectural Addressing Strategy
This network uses three distinct RFC 1918 private address ranges to provide immediate visual identification of traffic origins and functional tiers:
1. **192.168.0.0/16 (with /24 subnets):** Assigned to departmental user access tiers and management.
2. **172.16.0.0/12 (with /25 subnets):** Assigned to the server farm (Infrastructure and Monitoring).
3. **10.0.0.0/8 (with /30 subnets):** Assigned to point-to-point routed transit links connecting the core switches to pfSense.

Every VLAN utilizes **three Layer 3 addresses** at the core:
* Switch SVI on `L3-Multilayer-SW1`
* Switch SVI on `L3-Multilayer-SW2`
* **HSRP Virtual IP (VIP):** Serves as the actual default gateway configured on all workstations, servers, and DHCP pools.

---

### 2. IP Addressing & VLAN Table

| VLAN | Name | Network ID | Subnet Mask | HSRP Virtual IP (Gateway) | L3-SW1 SVI | L3-SW2 SVI | Assignment Type |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | HR | 192.168.0.0 | 255.255.255.0 (/24) | 192.168.0.1 | 192.168.0.2 | 192.168.0.3 | Dynamic (DHCP) |
| **20** | Sales | 192.168.1.0 | 255.255.255.0 (/24) | 192.168.1.1 | 192.168.1.2 | 192.168.1.3 | Dynamic (DHCP) |
| **30** | Finance | 192.168.2.0 | 255.255.255.0 (/24) | 192.168.2.1 | 192.168.2.2 | 192.168.2.3 | Dynamic (DHCP) |
| **40** | IT | 192.168.3.0 | 255.255.255.0 (/24) | 192.168.3.1 | 192.168.3.2 | 192.168.3.3 | Dynamic (DHCP) |
| **50** | Infrastructure | 172.16.0.0 | 255.255.255.128 (/25) | 172.16.0.1 | 172.16.0.2 | 172.16.0.3 | Static |
| **60** | Monitoring | 172.16.0.128 | 255.255.255.128 (/25) | 172.16.0.129 | 172.16.0.130 | 172.16.0.131 | Static |
| **99** | Management | 192.168.99.0 | 255.255.255.0 (/24) | 192.168.99.1 | 192.168.99.2 | 192.168.99.3 | Static |
| **666**| Native / Parking | Unrouted | N/A | None | None | None | 802.1Q Native Trunk |
| **999**| Black Hole | Unrouted | N/A | None | None | None | Unused Ports (Down) |

---

### 3. HSRP Active Gateway Load Balancing Plan

| Core Device | HSRP Active VLANs (Priority 110 + Preempt) | HSRP Standby VLANs (Priority 100) |
| :--- | :--- | :--- |
| **L3-Multilayer-SW1** | VLAN 10 (HR), 20 (Sales), 30 (Finance), 99 (Management) | VLAN 40 (IT), 50 (Infra), 60 (Monitoring) |
| **L3-Multilayer-SW2** | VLAN 40 (IT), 50 (Infra), 60 (Monitoring) | VLAN 10 (HR), 20 (Sales), 30 (Finance), 99 (Management) |

---

### 4. Static Infrastructure Device IP Table

| Device | Interface | VLAN | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Ubuntu-Infra-Server** | ens3 | 50 | 172.16.0.5 | 255.255.255.128 | 172.16.0.1 |
| **Ubuntu-Mon-Server** | ens3 | 60 | 172.16.0.135 | 255.255.255.128 | 172.16.0.129 |
| **Ubuntu-Admin-PC** | ens3 | 99 | 192.168.99.10 | 255.255.255.0 | 192.168.99.1 |
| **L2-SW1** | Vlan99 | 99 | 192.168.99.4 | 255.255.255.0 | 192.168.99.1 |
| **L2-SW2** | Vlan99 | 99 | 192.168.99.5 | 255.255.255.0 | 192.168.99.1 |
| **L2-SW3** | Vlan99 | 99 | 192.168.99.6 | 255.255.255.0 | 192.168.99.1 |

*Note: Access switches run `no ip routing` and point their `ip default-gateway` to the VLAN 99 HSRP VIP (`192.168.99.1`).*

---

### 5. Point-to-Point Routed Link Addressing (/30)

| Endpoint A Device | Interface A | IP Address A | Endpoint B Device | Interface B | IP Address B | Subnet |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **pfSense-Firewall** | em3 | 10.0.0.1 | **L3-Multilayer-SW1** | Gi3/3 | 10.0.0.2 | 10.0.0.0/30 |
| **pfSense-Firewall** | em2 | 10.0.0.5 | **L3-Multilayer-SW2** | Gi3/2 | 10.0.0.6 | 10.0.0.4/30 |

*Note: The inter-core switch link (Po1) is an 802.1Q Layer 2 trunk carrying all VLANs; OSPF adjacency between the core switches forms dynamically over the VLAN 99 SVI.*

> 📸 **Screenshot Placeholder:**
> `![Addressing Plan Spreadsheet](images/02-addressing-plan.png)`  
> *Insert visual overview of your IP schema or subnet calculation spreadsheet.*

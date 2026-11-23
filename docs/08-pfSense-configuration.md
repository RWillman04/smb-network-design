# 08 - pfSense Firewall & Edge Routing Configuration

> **Phase 1 & 4.5 Implementation**  
> *Configures pfSense CE 2.7.2, FRR OSPF default route redistribution, and Outbound Hybrid NAT.*

---

### 📋 Template Customization Parameters
* **Cloud Node Adapter:** VMware VMnet8 *(Check `ipconfig` on host machine)*
* **pfSense WebGUI IP:** `[YOUR_VMNET8_SUBNET].2` *(Default: `192.168.245.2`)*
* **pfSense Admin Password:** `[YOUR_PFSENSE_PASS]` *(Default: `pfsense`)*
* **FRR Router ID:** `3.3.3.3`

---

### 1. Interface Assignment & Initial Setup
1. **em0 (WAN):** Connected to GNS3 NAT Node. Configured via DHCP.
2. **em1 (LAN):** Connected to GNS3 Cloud Node (eth1/VMnet8). Set static IP `192.168.245.2/24`.
3. **em2 (OPT1 / L3-SW2 Link):** Set static IP `10.0.0.5/30`.
4. **em3 (OPT2 / L3-SW1 Link):** Set static IP `10.0.0.1/30`.

---

### 2. Free Range Routing (FRR) OSPF Configuration
1. Install **FRR** via **System -> Package Manager -> Available Packages**.
2. **Services -> FRR Global/Zebra:** Enable FRR, set Router ID to `3.3.3.3`.
3. **Services -> FRR OSPF:**
   * Enable OSPF Routing.
   * Enable **Redistribute Default**.
   * Router ID: `3.3.3.3`.
4. **FRR OSPF Interfaces:**
   * Add `OPT1` (em2): Point-to-Point, Area `0.0.0.0`, Ignore MTU enabled.
   * Add `OPT2` (em3): Point-to-Point, Area `0.0.0.0`, Ignore MTU enabled.
   * Add `LAN` (em1): Passive Interface, Area `0.0.0.0`.

---

### 3. Outbound NAT Configuration
Navigate to **Firewall -> NAT -> Outbound**:
1. Select **Hybrid Outbound NAT rule generation**.
2. Add Mapping 1: Interface `WAN`, Source `192.168.0.0/16`, Description `Internal VLANs NAT`.
3. Add Mapping 2: Interface `WAN`, Source `172.16.0.0/25`, Description `Infra Server NAT`.
4. Add Mapping 3: Interface `WAN`, Source `172.16.0.128/25`, Description `Monitoring Server NAT`.

---

### 4. Verification Commands & Checks
* In pfSense WebGUI: Check **Status -> FRR -> OSPF** (Both core switches show as FULL neighbors).
* On Core Switches: Execute `show ip route ospf` and verify default route `0.0.0.0/0`.
* On Workstations: Test internet access by pinging `8.8.8.8`.

> 📸 **Screenshot Placeholder:**
> `![pfSense OSPF Status](images/08-pfsense-ospf.png)`  
> *Insert screenshot of pfSense FRR status showing OSPF neighbors.*

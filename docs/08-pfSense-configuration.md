### 08 - pfSense Firewall and NAT Configuration

#### Overview
This section outlines the deployment of the **pfSense CE 2.7.2** perimeter firewall. pfSense acts as the boundary between internal campus subnets and external simulated internet connectivity (GNS3 NAT node).

Key objectives:
1. Assigning firewall interfaces (`em0` WAN, `em1` P2P Core 1, `em2` P2P Core 2).
2. Installing and configuring the **Free Range Routing (FRR)** OSPF package.
3. Originating an OSPF default route (`0.0.0.0/0`) into Area 0.
4. Configuring Outbound Hybrid NAT for internal RFC 1918 subnets.

---

#### Step 1: Physical Interface Assignments in pfSense

From the pfSense console menu or webConfigurator:
* **WAN (`em0`):** Connects to Simulated ISP (GNS3 NAT Node). IPv4 Configuration: `DHCP`.
* **OPT1 (`em1`):** Connects to `HQ-Core-L3SW1` (`Gi0/0`).
  * IPv4 Configuration: Static IPv4
  * IPv4 Address: `10.0.0.1/30`
* **OPT2 (`em2`):** Connects to `HQ-Core-L3SW2` (`Gi0/0`).
  * IPv4 Configuration: Static IPv4
  * IPv4 Address: `10.0.0.5/30`

---

#### Step 2: Install and Configure FRR OSPF

1. In pfSense webConfigurator, navigate to **System > Package Manager > Available Packages**.
2. Search for and install **frr**.
3. Navigate to **Services > FRR OSPF > Global Settings**:
   * Enable FRR OSPF: `Checked`
   * Router ID: `3.3.3.3`
4. Navigate to **Services > FRR OSPF > OSPF**:
   * Default Metric: `10`
   * Redistribute: Check **Default Route** (originate default route into Area 0).
5. Navigate to **Services > FRR OSPF > Interfaces**:
   * Add interface for `em1` (OPT1):
     * Area: `0.0.0.0`
     * Network Type: `Point-to-Point`
   * Add interface for `em2` (OPT2):
     * Area: `0.0.0.0`
     * Network Type: `Point-to-Point`
6. Click **Save** and **Apply Changes**.

---

#### Step 3: Configure Outbound Hybrid NAT

Internal subnets (`192.168.0.0/16` and `172.16.0.0/12`) require NAT translation to exit via the WAN interface (`em0`):

1. Navigate to **Firewall > NAT > Outbound**.
2. Select **Hybrid Outbound NAT rule generation** and click **Save**.
3. Add a Mapping:
   * Interface: `WAN`
   * Address Family: `IPv4`
   * Source: `Network` | `192.168.0.0/16`
   * Translation: `Interface Address`
   * Description: `NAT Department Workstations to WAN`
4. Add a second Mapping:
   * Interface: `WAN`
   * Address Family: `IPv4`
   * Source: `Network` | `172.16.0.0/12`
   * Translation: `Interface Address`
   * Description: `NAT Server Farm to WAN`
5. Click **Save** and **Apply Changes**.

---

#### Verification & Screenshots
Verify OSPF neighbor state in pfSense via **Status > FRR**:
Both core switches (`1.1.1.1` and `2.2.2.2`) should report status `Full/ -`.

On `HQ-Core-L3SW1`, verify default route acquisition:
```cisco
show ip route ospf | include 0.0.0.0/0
```

![pfSense OSPF and NAT Status](images/08-pfsense-status.png)

> **Screenshot Instructions:**  
> Capture the pfSense FRR Status page showing OSPF neighbors and the Cisco routing table containing `O*E2 0.0.0.0/0 [110/1] via 10.0.0.1`. Save to `images/08-pfsense-status.png`.

### 08 - pfSense Firewall and NAT Configuration

#### Overview
This section outlines the deployment of the **pfSense CE 2.7.2** perimeter firewall. pfSense acts as the boundary between internal campus subnets and external simulated internet connectivity (GNS3 NAT node).

Key objectives:
1. Assigning firewall interfaces (`em0` WAN, `em1` P2P Core 1, `em2` P2P Core 2).
2. Installing and configuring the **Free Range Routing (FRR)** OSPF package.
3. Originating an OSPF default route (`0.0.0.0/0`) into Area 0.
4. Configuring Outbound Hybrid NAT for internal RFC 1918 subnets.

---
## Setting up a Cloud Node for webConfigurator Access

The GNS3 cloud node will allow your host machine to directly access the GNS3 network to allow you to access the pfSense webConfigurator from a browser on your host machine.

### Step 1: Check Your Host Machines VMware adapter IP Address

The pfSense interface connecting to the cloud node needs to be configured on the same subnet as the host machines VMware adapter. First we need to see what subnet that adapter is on.

On your host machine open the Command Prompt and run:
```
ipconfig
```
Look for the IP address that is on **VMware Network Adapter VMnet8**. Note this IPv4 address down. The interface to the cloud node (we will be using em1) must be configured with an IP address on this same subnet. **Example: My VMware Network Adapter VMnet8 shows an IPv4 address of 192.168.245.1. This means the em1 interface to the cloud node must be configured with an IP address of 192.168.245.2.**

### Step 2: Add a Cloud Node to the GNS3 Topology

In GNS3:

- Drag a Cloud Node above the pfSense-Firewall
- Choose the GNS3 VM server
- Right click the cloud node and click configure
- Select eth1 from the available interfaces and click Add then OK
- Connect a cable from the **eth1** interface of the Cloud Node to the **em1** interface of the pfSense-Firewall

**Note:** Yours may be eth0 and not eth1. If eth1 does not work repeat the steps with eth0.

The new topology should look like this:

![](images/addcloudnodetopology.PNG)

### Step 3: Install pfSense

- Click the pfSense node to start the install for pfSense.
- Press enter when Install pfSense is highlighted
- Then select the Auto (UFS) option and press enter
- Press enter on the Entire Disk option
- Highlight the GPT GUID Partition Table and press enter
- Select the Auto option and press enter
- Press enter on Finish
- Press enter on Commit
- When it loads press enter on reboot

### Step 4: Assign pfSense Interfaces in the pfSense Console Menu

After loading up pfSense, select option 1: Assign Interfaces
```
Should VLANs be set up now?: n
Enter WAN interface name: em0
Enter LAN interface name: em1
Enter optional interface 1: em2
Enter optional interface 2: em3
Enter optional interface 3: (skip by pressing enter)
Do you want to proceed?: y
```

### Step 5: Set WAN and LAN IP addresses in the pfSense Console Menu

**WAN interface (em0) connecting to NAT node:**

From the console menu, select Option 2: Set interface(s) IP address
```
Enter the number of the interface you wish to configure: 1 
Configure IPv4 address WAN interface via DHCP?: y
Configure IPv6 address WAN interface via DHCP6?: n
Enter the new WAN IPv6 address: (press enter for none)
Do you want to revert to HTTP as the webConfigurator protocol?: y
```
The WAN interface will now have an IP address received from DHCP via the NAT node

**LAN interface (em1) connecting to Cloud node:**

From the console menu, select option 2: Set interface(s) IP address

!!!**THE IP ADDRESS CONFIGURED MUST BE ON THE SAME SUBNET AS THE ADDRESS FOUND IN STEP 1**!!!
```
Enter the number of the interface you wish to configure: 2
Configure IPv4 address LAN interface via DHCP?: n
Enter the new LAN IPv4 address: [one address above the IP address found in step 1]
Enter the new LAN IPv4 subnet bit count: 24
Enter the new LAN IPv4 upstream gateway address: (press enter for none)
Configure IPv6 address LAN interface via DHCP6?: n
Enter the new LAN IPv6 address: (press enter for none)
Do you want to enable the DHCP server on LAN?: n
```

<br>

You can now open a browser on your host machine and enter the em1 IPv4 address to open the pfSense webConfigurator. It is displayed in the main console menu on pfSense.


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

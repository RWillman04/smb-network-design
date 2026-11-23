# 06 - Inter-VLAN Routing and OSPF Dynamic Routing

> **Phase 4.3 Implementation**  
> *Enables hardware IP routing, switch SVIs, routed pfSense uplinks, and OSPF Area 0.*

---

### 📋 Template Customization Parameters
* **OSPF Process ID:** `1`
* **OSPF Area:** `0` (Single Backbone Area)
* **L3-SW1 Router ID:** `1.1.1.1`
* **L3-SW2 Router ID:** `2.2.2.2`
* **pfSense Router ID:** `3.3.3.3`

---

### 1. Enable IP Routing & Routed Uplinks

```cisco
! Execute on both Core Switches:
configure terminal
ip routing
exit

! L3-Multilayer-SW1 Gi3/3 to pfSense em3:
interface Gi3/3
 no switchport
 ip address 10.0.0.2 255.255.255.252
 description Link to pfSense-Firewall em3
 no shutdown
exit

! L3-Multilayer-SW2 Gi3/2 to pfSense em2:
interface Gi3/2
 no switchport
 ip address 10.0.0.6 255.255.255.252
 description Link to pfSense-Firewall em2
 no shutdown
exit
```

---

### 2. Core Switched Virtual Interfaces (SVIs)

```cisco
! Apply to L3-Multilayer-SW1:
interface Vlan10
 description HR Gateway
 ip address 192.168.0.2 255.255.255.0
 no shutdown
exit
interface Vlan20
 description Sales Gateway
 ip address 192.168.1.2 255.255.255.0
 no shutdown
exit
interface Vlan30
 description Finance Gateway
 ip address 192.168.2.2 255.255.255.0
 no shutdown
exit
interface Vlan40
 description IT Gateway
 ip address 192.168.3.2 255.255.255.0
 no shutdown
exit
interface Vlan50
 description Infrastructure Server Gateway
 ip address 172.16.0.2 255.255.255.128
 no shutdown
exit
interface Vlan60
 description Monitoring Server Gateway
 ip address 172.16.0.130 255.255.255.128
 no shutdown
exit
interface Vlan99
 description Management Gateway
 ip address 192.168.99.2 255.255.255.0
 no shutdown
exit

! Apply matching .3 addresses to L3-Multilayer-SW2:
! (Refer to Section 02 Addressing Table for full IP list)
```

#### Layer 2 Access Switch Management SVIs:
```cisco
! On L2-SW1 (.4), L2-SW2 (.5), L2-SW3 (.6):
interface Vlan99
 ip address 192.168.99.[4|5|6] 255.255.255.0
 no shutdown
exit
no ip routing
ip default-gateway 192.168.99.1
```

---

### 3. OSPF Area 0 Dynamic Routing Configuration

```cisco
! On L3-Multilayer-SW1:
router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.3 area 0
 network 192.168.0.0 0.0.0.255 area 0
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
 network 192.168.3.0 0.0.0.255 area 0
 network 172.16.0.0 0.0.0.127 area 0
 network 172.16.0.128 0.0.0.127 area 0
 network 192.168.99.0 0.0.0.255 area 0
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 passive-interface Vlan40
 passive-interface Vlan50
 passive-interface Vlan60
exit
interface Gi3/3
 ip ospf network point-to-point
exit

! On L3-Multilayer-SW2:
router ospf 1
 router-id 2.2.2.2
 network 10.0.0.4 0.0.0.3 area 0
 network 192.168.0.0 0.0.0.255 area 0
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
 network 192.168.3.0 0.0.0.255 area 0
 network 172.16.0.0 0.0.0.127 area 0
 network 172.16.0.128 0.0.0.127 area 0
 network 192.168.99.0 0.0.0.255 area 0
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 passive-interface Vlan40
 passive-interface Vlan50
 passive-interface Vlan60
exit
interface Gi3/2
 ip ospf network point-to-point
exit
```

---

### 4. Verification Commands

```cisco
! Check SVI statuses
show ip interface brief

! Check OSPF neighbor formation across VLAN 99 peer trunk
show ip ospf neighbor

! Check routing table
show ip route ospf
```

> 📸 **Screenshot Placeholder:**
> `![OSPF Neighbor Table](images/06-ospf-neighbors.png)`  
> *Insert terminal output of `show ip ospf neighbor` showing 2.2.2.2 as FULL.*

### 06 - Inter-VLAN Routing and OSPF

#### Overview
This section establishes Layer 3 routing capabilities across the collapsed core infrastructure:
1. Enabling IPv4 unicast routing on both core switches.
2. Converting `Gi0/0` on both core switches into routed point-to-point links connected to the pfSense firewall.
3. Creating Switched Virtual Interfaces (SVIs) for all department and management VLANs.
4. Configuring Layer 2 switch management SVIs on VLAN 99 with appropriate default gateways.
5. Deploying **OSPFv2 Area 0** to dynamically advertise internal subnets to the pfSense perimeter firewall.

---

#### Step 1: Enable IP Routing and Configure Routed Uplinks to pfSense

##### On `HQ-Core-L3SW1`:
Interface `Gi0/0` connects directly to pfSense `em1` on `10.0.0.0/30`.

```cisco
enable
configure terminal

ip routing

interface GigabitEthernet 0/0
 description Routed P2P Link to pfSense em1
 no switchport
 ip address 10.0.0.2 255.255.255.252
 no ip redirects
 no ip unreachables
 no ip proxy-arp
 no shutdown
 exit

do write memory
```

##### On `HQ-Core-L3SW2`:
Interface `Gi0/0` connects directly to pfSense `em2` on `10.0.0.4/30`.

```cisco
enable
configure terminal

ip routing

interface GigabitEthernet 0/0
 description Routed P2P Link to pfSense em2
 no switchport
 ip address 10.0.0.6 255.255.255.252
 no ip redirects
 no ip unreachables
 no ip proxy-arp
 no shutdown
 exit

do write memory
```

---

#### Step 2: Configure Switched Virtual Interfaces (SVIs) on Core Switches

##### On `HQ-Core-L3SW1`:
```cisco
enable
configure terminal

interface Vlan10
 description HR SVI
 ip address 192.168.0.2 255.255.255.0
 no shutdown
 exit

interface Vlan20
 description Sales SVI
 ip address 192.168.1.2 255.255.255.0
 no shutdown
 exit

interface Vlan30
 description Finance SVI
 ip address 192.168.2.2 255.255.255.0
 no shutdown
 exit

interface Vlan40
 description IT SVI
 ip address 192.168.3.2 255.255.255.0
 no shutdown
 exit

interface Vlan50
 description Infrastructure SVI
 ip address 172.16.0.2 255.255.255.128
 no shutdown
 exit

interface Vlan60
 description Monitoring SVI
 ip address 172.16.0.130 255.255.255.128
 no shutdown
 exit

interface Vlan99
 description Management SVI
 ip address 192.168.99.2 255.255.255.0
 no shutdown
 exit

do write memory
```

##### On `HQ-Core-L3SW2`:
```cisco
enable
configure terminal

interface Vlan10
 description HR SVI
 ip address 192.168.0.3 255.255.255.0
 no shutdown
 exit

interface Vlan20
 description Sales SVI
 ip address 192.168.1.3 255.255.255.0
 no shutdown
 exit

interface Vlan30
 description Finance SVI
 ip address 192.168.2.3 255.255.255.0
 no shutdown
 exit

interface Vlan40
 description IT SVI
 ip address 192.168.3.3 255.255.255.0
 no shutdown
 exit

interface Vlan50
 description Infrastructure SVI
 ip address 172.16.0.3 255.255.255.128
 no shutdown
 exit

interface Vlan60
 description Monitoring SVI
 ip address 172.16.0.131 255.255.255.128
 no shutdown
 exit

interface Vlan99
 description Management SVI
 ip address 192.168.99.3 255.255.255.0
 no shutdown
 exit

do write memory
```

---

#### Step 3: Configure Management SVIs on Access Switches

##### On `Access-SW1`:
```cisco
enable
configure terminal
interface Vlan99
 description Management SVI
 ip address 192.168.99.4 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.99.1
do write memory
```

##### On `Access-SW2`:
```cisco
enable
configure terminal
interface Vlan99
 description Management SVI
 ip address 192.168.99.5 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.99.1
do write memory
```

##### On `Access-SW3`:
```cisco
enable
configure terminal
interface Vlan99
 description Management SVI
 ip address 192.168.99.6 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.99.1
do write memory
```

---

#### Step 4: Configure OSPFv2 Routing

OSPF Process 1 is deployed in Backbone Area 0. All user and server access subnets are configured as **passive interfaces** to prevent unauthorized OSPF neighbor adjacency formation and reduce unnecessary multicast hello traffic.

##### On `HQ-Core-L3SW1`:
```cisco
enable
configure terminal

router ospf 1
 router-id 1.1.1.1
 log-adjacency-changes
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 passive-interface Vlan40
 passive-interface Vlan50
 passive-interface Vlan60
 exit

interface GigabitEthernet 0/0
 ip ospf 1 area 0
 ip ospf network point-to-point
 exit

interface Vlan99
 ip ospf 1 area 0
 exit

interface Vlan10
 ip ospf 1 area 0
 exit

interface Vlan20
 ip ospf 1 area 0
 exit

interface Vlan30
 ip ospf 1 area 0
 exit

interface Vlan40
 ip ospf 1 area 0
 exit

interface Vlan50
 ip ospf 1 area 0
 exit

interface Vlan60
 ip ospf 1 area 0
 exit

do write memory
```

##### On `HQ-Core-L3SW2`:
```cisco
enable
configure terminal

router ospf 1
 router-id 2.2.2.2
 log-adjacency-changes
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 passive-interface Vlan40
 passive-interface Vlan50
 passive-interface Vlan60
 exit

interface GigabitEthernet 0/0
 ip ospf 1 area 0
 ip ospf network point-to-point
 exit

interface Vlan99
 ip ospf 1 area 0
 exit

interface Vlan10
 ip ospf 1 area 0
 exit

interface Vlan20
 ip ospf 1 area 0
 exit

interface Vlan30
 ip ospf 1 area 0
 exit

interface Vlan40
 ip ospf 1 area 0
 exit

interface Vlan50
 ip ospf 1 area 0
 exit

interface Vlan60
 ip ospf 1 area 0
 exit

do write memory
```

---

#### Verification & Screenshots
Verify OSPF neighbor relationships and IP routing table:
```cisco
show ip ospf neighbor
show ip route ospf
```

![OSPF Routing Verification](images/06-ospf-routing.png)

> **Screenshot Instructions:**  
> Capture the terminal output of `show ip ospf neighbor` showing adjacency over VLAN 99 and `Gi0/0` in `FULL/ -` state. Save to `images/06-ospf-routing.png`.

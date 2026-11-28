### 05 - EtherChannel and Spanning Tree Configuration

#### Overview
This module configures:
1. **LACP (802.3ad) EtherChannel (Port-Channel 1)** across physical links `Gi0/1` and `Gi1/1` between `HQ-Core-L3SW1` and `HQ-Core-L3SW2`.
2. **Rapid PVST+ (Rapid Spanning Tree)** across all switches to prevent bridging loops while guaranteeing deterministic forwarding paths aligned with HSRP gateway priorities.
3. Access port optimization with **PortFast** and **BPDU Guard** on all endpoint interfaces.

---

#### Step 1: Configure Core-to-Core EtherChannel (Po1)

The physical topology specifies `Gi0/1` and `Gi1/1` as the core-to-core link members. We configure LACP negotiation using `mode active` on Core 1 and `mode passive` on Core 2.

##### On `HQ-Core-L3SW1`:
```cisco
enable
configure terminal

interface range GigabitEthernet 0/1, GigabitEthernet 1/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 channel-group 1 mode active
 no shutdown
 exit

interface Port-channel 1
 description Core-to-Core LACP Peer Trunk
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 no shutdown
 exit

do write memory
```

##### On `HQ-Core-L3SW2`:
```cisco
enable
configure terminal

interface range GigabitEthernet 0/1, GigabitEthernet 1/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 channel-group 1 mode passive
 no shutdown
 exit

interface Port-channel 1
 description Core-to-Core LACP Peer Trunk
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 no shutdown
 exit

do write memory
```

---

#### Step 2: Configure Spanning Tree (Rapid PVST+)

To eliminate sub-optimal spanning tree blocking and align Layer 2 root bridges with HSRP active gateways:
* **HQ-Core-L3SW1** is Primary Root (`priority 4096`) for VLANs 10, 20, 30, 99 and Secondary Root (`priority 8192`) for VLANs 40, 50, 60.
* **HQ-Core-L3SW2** is Primary Root (`priority 4096`) for VLANs 40, 50, 60 and Secondary Root (`priority 8192`) for VLANs 10, 20, 30, 99.
* Access switches run the standard default priority (`32768`).

##### Apply to ALL 5 Switches:
```cisco
enable
configure terminal
spanning-tree mode rapid-pvst
exit
```

##### On `HQ-Core-L3SW1`:
```cisco
enable
configure terminal
spanning-tree vlan 10,20,30,99 priority 4096
spanning-tree vlan 40,50,60 priority 8192
exit
do write memory
```

##### On `HQ-Core-L3SW2`:
```cisco
enable
configure terminal
spanning-tree vlan 40,50,60 priority 4096
spanning-tree vlan 10,20,30,99 priority 8192
exit
do write memory
```

---

#### Step 3: Configure PortFast and BPDU Guard on Access Ports

PortFast bypasses listening/learning delays on edge ports. BPDU Guard immediately error-disables an access port if an unauthorized bridge or rogue switch is connected.

##### On `Access-SW1`:
```cisco
enable
configure terminal
interface range GigabitEthernet 0/3, GigabitEthernet 1/0 - 1
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
do write memory
```

##### On `Access-SW2`:
```cisco
enable
configure terminal
interface range GigabitEthernet 0/2 - 3
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
do write memory
```

##### On `Access-SW3`:
```cisco
enable
configure terminal
interface GigabitEthernet 0/2
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
do write memory
```

---

#### Verification & Screenshots
Verify EtherChannel bundle status and Spanning Tree root bridge election:
```cisco
show etherchannel summary
show spanning-tree root
```

![EtherChannel and STP Verification](images/05-etherchannel-stp.png)

> **Screenshot Instructions:**  
> Capture the output of `show etherchannel summary` showing Port-channel 1 with flags `(SU)` and member ports `(P)`, alongside `show spanning-tree root`. Save to `images/05-etherchannel-stp.png`.

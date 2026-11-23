# 05 - EtherChannel and Spanning Tree (Rapid PVST+)

> **Phase 4.2 Implementation**  
> *Deploys LACP EtherChannel bundles, Rapid PVST+ root bridge alignment, PortFast, and BPDU Guard.*

---

### 📋 Template Customization Parameters
* **EtherChannel Protocol:** 802.3ad LACP (`active` / `passive`)
* **Core Primary Root Priority:** `4096`
* **Core Secondary Root Priority:** `8192`
* **Access STP Priority:** `32768` (Default)

---

### 1. EtherChannel Bundles Matrix

| Channel Group | Switch A | Physical Ports | Switch B | Physical Ports | LACP Mode (A / B) | Allowed VLANs |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Po1** | L3-SW1 | Gi3/0-1 | L3-SW2 | Gi3/0-1 | `active` / `passive` | 10,20,30,40,50,60,99,666 |
| **Po2** | L3-SW1 | Gi0/0-1 | L2-SW1 | Gi0/0-1 | `active` / `passive` | 10,20,30,40,50,60,99,666 |
| **Po3** | L3-SW1 | Gi1/0-1 | L2-SW2 | Gi1/0-1 | `active` / `passive` | 10,20,30,40,50,60,99,666 |
| **Po4** | L3-SW2 | Gi2/0-1 | L2-SW2 | Gi2/0-1 | `active` / `passive` | 10,20,30,40,50,60,99,666 |
| **Po5** | L3-SW2 | Gi0/0-1 | L2-SW3 | Gi0/0-1 | `active` / `passive` | 10,20,30,40,50,60,99,666 |
| **Po6** | L2-SW2 | Gi0/0-1 | L2-SW3 | Gi1/0-1 | `active` / `passive` | 40,50,60,99,666 (IT to Servers) |

---

### 2. EtherChannel Configuration Commands

#### `L3-Multilayer-SW1`:
```cisco
configure terminal

! Po1 to L3-SW2
interface range Gi3/0-1
 channel-group 1 mode active
 no shutdown
exit

! Po2 to L2-SW1
interface range Gi0/0-1
 channel-group 2 mode active
 no shutdown
exit

! Po3 to L2-SW2
interface range Gi1/0-1
 channel-group 3 mode active
 no shutdown
exit

! Configure trunking on Port-Channels
interface range port-channel 1 - 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 no shutdown
exit
do write
```

#### `L3-Multilayer-SW2`:
```cisco
configure terminal

interface range Gi3/0-1
 channel-group 1 mode passive
 no shutdown
exit

interface range Gi2/0-1
 channel-group 4 mode active
 no shutdown
exit

interface range Gi0/0-1
 channel-group 5 mode active
 no shutdown
exit

interface range port-channel 1, port-channel 4, port-channel 5
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 no shutdown
exit
do write
```

#### Access Switches (`L2-SW1`, `L2-SW2`, `L2-SW3`):
```cisco
! On L2-SW1:
interface range Gi0/0-1
 channel-group 2 mode passive
 no shutdown
exit
interface port-channel 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 no shutdown
exit

! On L2-SW2 (Note Po6 restricted allowed VLANs):
interface range Gi1/0-1
 channel-group 3 mode passive
 no shutdown
exit
interface range Gi2/0-1
 channel-group 4 mode passive
 no shutdown
exit
interface range Gi0/0-1
 channel-group 6 mode active
 no shutdown
exit
interface range port-channel 3 - 4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 no shutdown
exit
interface port-channel 6
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 40,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 no shutdown
exit

! On L2-SW3:
interface range Gi0/0-1
 channel-group 5 mode passive
 no shutdown
exit
interface range Gi1/0-1
 channel-group 6 mode passive
 no shutdown
exit
interface port-channel 5
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 no shutdown
exit
interface port-channel 6
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 40,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 no shutdown
exit
```

---

### 3. Spanning Tree Protocol (Rapid PVST+) Configuration

#### 1. Enable Rapid PVST+ on **all five switches**:
```cisco
spanning-tree mode rapid-pvst
```

#### 2. Root Bridge Alignment on Core Switches:

```cisco
! L3-Multilayer-SW1 (Primary Root for VLANs 10,20,30,99):
spanning-tree vlan 10,20,30,99 priority 4096
spanning-tree vlan 40,50,60 priority 8192

! L3-Multilayer-SW2 (Primary Root for VLANs 40,50,60):
spanning-tree vlan 40,50,60 priority 4096
spanning-tree vlan 10,20,30,99 priority 8192
```

#### 3. PortFast & BPDU Guard on End-Device Access Ports:
Apply to end-host ports on `L2-SW1`, `L2-SW2`, and `L2-SW3`:

```cisco
interface [ACCESS_INTERFACE]
 spanning-tree portfast
 spanning-tree bpduguard enable
exit
```

---

### 4. Verification Commands

```cisco
! Check LACP bundle negotiation and flags (should show 'SU' and 'P')
show etherchannel summary

! Confirm root bridge elections per VLAN
show spanning-tree summary
```

> 📸 **Screenshot Placeholder:**
> `![EtherChannel Summary](images/05-etherchannel-summary.png)`  
> *Insert terminal output of `show etherchannel summary` on Core SW1.*

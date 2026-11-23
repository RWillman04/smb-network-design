# 04 - VLAN Configuration and Port Security

> **Phase 4.1 Implementation**  
> *Configures 802.1Q trunking, native VLAN security, access ports, and sticky MAC port security.*

---

### 📋 Template Customization Parameters
* **Native VLAN:** `[YOUR_NATIVE_VLAN]` *(Default: `666`)*
* **Allowed Trunk VLAN List:** `10,20,30,40,50,60,99,666`
* **Port Security Violation Action:** `shutdown` *(Places port in `err-disabled`)*
* **Max MAC Addresses per Access Port:** `1`

---

### 1. VLAN Database Creation
Create the required broadcast domains on **all five switches**:

```cisco
enable
configure terminal

vlan 10
 name HR
vlan 20
 name SALES
vlan 30
 name FINANCE
vlan 40
 name IT
vlan 50
 name INFRASTRUCTURE
vlan 60
 name MONITORING
vlan 99
 name MANAGEMENT
vlan 666
 name NATIVE
exit
do write
```

---

### 2. Single Trunk Port Configuration
Configure single link trunks between switches. Enforce explicit dot1q encapsulation, set the native VLAN to 666, and prune unused VLANs (including VLAN 1 and VLAN 999):

#### `L3-Multilayer-SW1` (Gi2/0 -> L2-SW3):
```cisco
interface Gi2/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99,666
 switchport trunk allowed vlan remove 1
 switchport trunk allowed vlan remove 999
 switchport trunk native vlan 666
 no shutdown
exit
```

#### `L3-Multilayer-SW2` (Gi1/0 -> L2-SW1):
```cisco
interface Gi1/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99,666
 switchport trunk allowed vlan remove 1
 switchport trunk allowed vlan remove 999
 switchport trunk native vlan 666
 no shutdown
exit
```

#### `L2-SW1` (Gi1/0 -> L3-Multilayer-SW2):
```cisco
interface Gi1/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99,666
 switchport trunk allowed vlan remove 1
 switchport trunk allowed vlan remove 999
 switchport trunk native vlan 666
 no shutdown
exit
```

#### `L2-SW3` (Gi2/0 -> L3-Multilayer-SW1):
```cisco
interface Gi2/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99,666
 switchport trunk allowed vlan remove 1
 switchport trunk allowed vlan remove 999
 switchport trunk native vlan 666
 no shutdown
exit
```

---

### 3. Access Port Configuration

#### `L2-SW1` (HR & Sales):
```cisco
interface Gi3/0
 switchport mode access
 switchport access vlan 10
 no shutdown
exit

interface Gi3/2
 switchport mode access
 switchport access vlan 20
 no shutdown
exit
```

#### `L2-SW2` (Finance, IT & Admin):
```cisco
interface Gi3/0
 switchport mode access
 switchport access vlan 30
 no shutdown
exit

interface Gi3/2
 switchport mode access
 switchport access vlan 40
 no shutdown
exit

interface Gi3/1
 switchport mode access
 switchport access vlan 99
 no shutdown
exit
```

#### `L2-SW3` (Servers):
```cisco
interface Gi3/0
 switchport mode access
 switchport access vlan 50
 no shutdown
exit

interface Gi3/2
 switchport mode access
 switchport access vlan 60
 no shutdown
exit
```

---

### 4. Access Port Security Configuration
Enable sticky MAC learning, limit the port to 1 host, and set violation action to shutdown on all access ports:

```cisco
! Apply to access interfaces on L2-SW1, L2-SW2, and L2-SW3:
interface [ACCESS_INTERFACE]
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
exit
```

---

### 5. Verification Commands

```cisco
! Verify VLAN database
show vlan brief

! Verify active trunks and pruned native VLANs
show interfaces trunk

! Verify port security status and violation triggers
show port-security
show port-security address
```

> 📸 **Screenshot Placeholder:**
> `![VLAN and Port Security Output](images/04-vlan-port-security.png)`  
> *Insert terminal output of `show vlan brief` and `show interfaces trunk`.*

# 07 - First Hop Redundancy Protocol (HSRP v2)

> **Phase 4.4 Implementation**  
> *Implements per-VLAN HSRP gateway load sharing, preemption, and failover validation.*

---

### 📋 Template Customization Parameters
* **HSRP Version:** `version 2`
* **Active Switch Priority:** `110` (with `preempt`)
* **Standby Switch Priority:** `100` (Default)
* **Group IDs:** Match VLAN IDs (10, 20, 30, 40, 50, 60, 99)

---

### 1. HSRP Active Gateway Mapping

| VLAN ID | Virtual IP Address | Active Core Gateway | Standby Core Gateway |
| :--- | :--- | :--- | :--- |
| **VLAN 10** | 192.168.0.1 | `L3-Multilayer-SW1` | `L3-Multilayer-SW2` |
| **VLAN 20** | 192.168.1.1 | `L3-Multilayer-SW1` | `L3-Multilayer-SW2` |
| **VLAN 30** | 192.168.2.1 | `L3-Multilayer-SW1` | `L3-Multilayer-SW2` |
| **VLAN 40** | 192.168.3.1 | `L3-Multilayer-SW2` | `L3-Multilayer-SW1` |
| **VLAN 50** | 172.16.0.1 | `L3-Multilayer-SW2` | `L3-Multilayer-SW1` |
| **VLAN 60** | 172.16.0.129 | `L3-Multilayer-SW2` | `L3-Multilayer-SW1` |
| **VLAN 99** | 192.168.99.1 | `L3-Multilayer-SW1` | `L3-Multilayer-SW2` |

---

### 2. HSRP Configuration Commands

#### `L3-Multilayer-SW1`:
```cisco
configure terminal

interface Vlan10
 standby version 2
 standby 10 ip 192.168.0.1
 standby 10 priority 110
 standby 10 preempt
exit

interface Vlan20
 standby version 2
 standby 20 ip 192.168.1.1
 standby 20 priority 110
 standby 20 preempt
exit

interface Vlan30
 standby version 2
 standby 30 ip 192.168.2.1
 standby 30 priority 110
 standby 30 preempt
exit

interface Vlan40
 standby version 2
 standby 40 ip 192.168.3.1
exit

interface Vlan50
 standby version 2
 standby 50 ip 172.16.0.1
exit

interface Vlan60
 standby version 2
 standby 60 ip 172.16.0.129
exit

interface Vlan99
 standby version 2
 standby 99 ip 192.168.99.1
 standby 99 priority 110
 standby 99 preempt
exit
do write
```

#### `L3-Multilayer-SW2`:
```cisco
configure terminal

interface Vlan10
 standby version 2
 standby 10 ip 192.168.0.1
exit

interface Vlan20
 standby version 2
 standby 20 ip 192.168.1.1
exit

interface Vlan30
 standby version 2
 standby 30 ip 192.168.2.1
exit

interface Vlan40
 standby version 2
 standby 40 ip 192.168.3.1
 standby 40 priority 110
 standby 40 preempt
exit

interface Vlan50
 standby version 2
 standby 50 ip 172.16.0.1
 standby 50 priority 110
 standby 50 preempt
exit

interface Vlan60
 standby version 2
 standby 60 ip 172.16.0.129
 standby 60 priority 110
 standby 60 preempt
exit

interface Vlan99
 standby version 2
 standby 99 ip 192.168.99.1
exit
do write
```

---

### 3. Failover Validation & Verification

```cisco
! Verify state, active router, and virtual IP
show standby brief
```

#### Step-by-Step Failover Test:
1. Ping default gateway continuously from `PC1-HR`: `ping 192.168.0.1`.
2. Stop `L3-Multilayer-SW1` in GNS3.
3. Observe `L3-Multilayer-SW2` transition to Active for VLAN 10.
4. Restart `L3-Multilayer-SW1`. Confirm preemption returns the Active role to SW1.

> 📸 **Screenshot Placeholder:**
> `![HSRP Brief Output](images/07-hsrp-brief.png)`  
> *Insert terminal output of `show standby brief` showing active/standby split.*

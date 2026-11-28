### 07 - HSRP Configuration and Gateway Redundancy

#### Overview
This module deploys Hot Standby Router Protocol version 2 (**HSRPv2**) across the dual multilayer core switches. HSRP provides a high-availability Virtual IP (VIP) that serves as the default gateway for client workstations and servers. 

To maximize hardware utilization, traffic is actively distributed across both core switches using per-VLAN priority engineering:
* **HQ-Core-L3SW1 Active:** VLANs 10, 20, 30, and 99 (`priority 110`, `preempt`).
* **HQ-Core-L3SW2 Active:** VLANs 40, 50, and 60 (`priority 110`, `preempt`).
* Standby roles assume the default priority of `100`.

---

#### Step 1: Configure HSRP on `HQ-Core-L3SW1`

```cisco
enable
configure terminal

! VLAN 10 (HR) - Active
interface Vlan10
 standby version 2
 standby 10 ip 192.168.0.1
 standby 10 priority 110
 standby 10 preempt
 exit

! VLAN 20 (Sales) - Active
interface Vlan20
 standby version 2
 standby 20 ip 192.168.1.1
 standby 20 priority 110
 standby 20 preempt
 exit

! VLAN 30 (Finance) - Active
interface Vlan30
 standby version 2
 standby 30 ip 192.168.2.1
 standby 30 priority 110
 standby 30 preempt
 exit

! VLAN 40 (IT) - Standby
interface Vlan40
 standby version 2
 standby 40 ip 192.168.3.1
 standby 40 priority 100
 exit

! VLAN 50 (Infrastructure) - Standby
interface Vlan50
 standby version 2
 standby 50 ip 172.16.0.1
 standby 50 priority 100
 exit

! VLAN 60 (Monitoring) - Standby
interface Vlan60
 standby version 2
 standby 60 ip 172.16.0.129
 standby 60 priority 100
 exit

! VLAN 99 (Management) - Active
interface Vlan99
 standby version 2
 standby 99 ip 192.168.99.1
 standby 99 priority 110
 standby 99 preempt
 exit

do write memory
```

---

#### Step 2: Configure HSRP on `HQ-Core-L3SW2`

```cisco
enable
configure terminal

! VLAN 10 (HR) - Standby
interface Vlan10
 standby version 2
 standby 10 ip 192.168.0.1
 standby 10 priority 100
 exit

! VLAN 20 (Sales) - Standby
interface Vlan20
 standby version 2
 standby 20 ip 192.168.1.1
 standby 20 priority 100
 exit

! VLAN 30 (Finance) - Standby
interface Vlan30
 standby version 2
 standby 30 ip 192.168.2.1
 standby 30 priority 100
 exit

! VLAN 40 (IT) - Active
interface Vlan40
 standby version 2
 standby 40 ip 192.168.3.1
 standby 40 priority 110
 standby 40 preempt
 exit

! VLAN 50 (Infrastructure) - Active
interface Vlan50
 standby version 2
 standby 50 ip 172.16.0.1
 standby 50 priority 110
 standby 50 preempt
 exit

! VLAN 60 (Monitoring) - Active
interface Vlan60
 standby version 2
 standby 60 ip 172.16.0.129
 standby 60 priority 110
 standby 60 preempt
 exit

! VLAN 99 (Management) - Standby
interface Vlan99
 standby version 2
 standby 99 ip 192.168.99.1
 standby 99 priority 100
 exit

do write memory
```

---

#### Step 3: HSRP Failover Drill & Verification

Execute the following verification procedure to confirm state elections and automatic preemption:

1. **Verify Initial States:**
   Run `show standby brief` on both core switches. Ensure Core 1 is `Active` for 10, 20, 30, 99 and `Standby` for 40, 50, 60.
2. **Initiate Continuous Ping:**
   From `HR-PC` (or a VPCS on VLAN 10), ping the virtual gateway:
   ```text
   ping 192.168.0.1 -t
   ```
3. **Simulate Outage:**
   Administratively shut down `Vlan10` on `HQ-Core-L3SW1`:
   ```cisco
   interface Vlan10
    shutdown
   ```
4. **Observe Failover:**
   Observe that `HQ-Core-L3SW2` transitions from `Standby` to `Active` with at most 1–2 dropped ping packets.
5. **Restore Primary Switch:**
   Re-enable `Vlan10` on `HQ-Core-L3SW1`:
   ```cisco
   interface Vlan10
    no shutdown
   ```
6. **Confirm Preemption:**
   Because `standby 10 preempt` is configured, Core 1 immediately reclaims the `Active` state.

---

#### Screenshots
![HSRP Verification Brief](images/07-hsrp-brief.png)

> **Screenshot Instructions:**  
> Capture the output of `show standby brief` on both core switches displaying the distributed Active/Standby states. Save to `images/07-hsrp-brief.png`.

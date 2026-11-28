### 03 - Basic Device Configuration

#### Overview
This section details the baseline hardening and administrative configuration applied to all five Cisco switches (`HQ-Core-L3SW1`, `HQ-Core-L3SW2`, `Access-SW1`, `Access-SW2`, and `Access-SW3`). Baseline configuration must be committed before applying Layer 2 or Layer 3 configurations.

The baseline configuration enforces:
1. Standardized device hostnames.
2. Encrypted privileged EXEC access and local authentication.
3. Console port hardening and synchronous logging.
4. Secure Shell (SSHv2) with RSA 2048-bit encryption keys.
5. Mandatory legal login warning banners.
6. Black hole parking (`VLAN 999`) and administrative shutdown of unused ports.

---

#### Parameter Configuration Block
```text
[YOUR_DOMAIN]       = ecorp.local
[YOUR_SSH_USER]     = ecorpadmin
[YOUR_PASSWORD]     = P@ssw0rd!
```

---

#### Step 1: Apply Baseline Configuration (All Switches)

Execute the following commands on each switch, replacing the hostname appropriately:

```cisco
enable
configure terminal

! 1. Hostname (Set per switch: HQ-Core-L3SW1, HQ-Core-L3SW2, Access-SW1, Access-SW2, Access-SW3)
hostname [DEVICE_HOSTNAME]

! 2. Prevent DNS lookup timeouts on mistyped commands
no ip domain-lookup

! 3. Privilege & Password Hardening
enable secret [YOUR_PASSWORD]
service password-encryption

! 4. Console Port Hardening
line console 0
 password [YOUR_PASSWORD]
 login
 exec-timeout 10 0
 logging synchronous
 exit

! 5. SSHv2 Configuration
ip domain-name [YOUR_DOMAIN]
crypto key generate rsa modulus 2048
ip ssh version 2
username [YOUR_SSH_USER] privilege 15 secret [YOUR_PASSWORD]

line vty 0 4
 transport input ssh
 login local
 exec-timeout 10 0
 logging synchronous
 exit

line vty 5 15
 transport input ssh
 login local
 exec-timeout 10 0
 logging synchronous
 exit

! 6. Legal Login MOTD Banner
banner motd ^C
======================================================================
                         AUTHORIZED ACCESS ONLY                       
  Unauthorized access to this enterprise device is strictly prohibited.
  All activities are monitored and logged. Disconnect immediately if 
  you are not an authorized network administrator.
======================================================================
^C

exit
write memory
```

---

#### Step 2: Unused Port Hardening & Black Hole Assignment
Unused ports represent potential physical security vulnerabilities. In accordance with the topology, unused ports are parked into **VLAN 999 (BLACK-HOLE)** and administratively shut down.

##### On `HQ-Core-L3SW1`:
Used ports: `Gi0/0` (pfSense), `Gi0/1` (Core2), `Gi0/2` (Acc1), `Gi0/3` (Acc2), `Gi1/0` (Acc3), `Gi1/1` (Core2).  
Unused ports: `Gi1/2 - 3`, `Gi2/0 - 3`, `Gi3/0 - 3`.

```cisco
enable
configure terminal

vlan 999
 name BLACK-HOLE
 exit

interface range GigabitEthernet 1/2 - 3, GigabitEthernet 2/0 - 3, GigabitEthernet 3/0 - 3
 switchport mode access
 switchport access vlan 999
 shutdown
 exit

do write memory
```

##### On `HQ-Core-L3SW2`:
Used ports: `Gi0/0` (pfSense), `Gi0/1` (Core1), `Gi0/2` (Acc1), `Gi0/3` (Acc2), `Gi1/0` (Acc3), `Gi1/1` (Core1).  
Unused ports: `Gi1/2 - 3`, `Gi2/0 - 3`, `Gi3/0 - 3`.

```cisco
enable
configure terminal

vlan 999
 name BLACK-HOLE
 exit

interface range GigabitEthernet 1/2 - 3, GigabitEthernet 2/0 - 3, GigabitEthernet 3/0 - 3
 switchport mode access
 switchport access vlan 999
 shutdown
 exit

do write memory
```

##### On `Access-SW1`:
Used ports: `Gi0/0` (Core1), `Gi0/1` (Core2), `Gi0/3` (HR-PC), `Gi1/0` (Sales-PC), `Gi1/1` (Finance-PC).  
Unused ports: `Gi0/2`, `Gi1/2 - 3`, `Gi2/0 - 3`, `Gi3/0 - 3`.

```cisco
enable
configure terminal

vlan 999
 name BLACK-HOLE
 exit

interface range GigabitEthernet 0/2, GigabitEthernet 1/2 - 3, GigabitEthernet 2/0 - 3, GigabitEthernet 3/0 - 3
 switchport mode access
 switchport access vlan 999
 shutdown
 exit

do write memory
```

##### On `Access-SW2`:
Used ports: `Gi0/0` (Core1), `Gi0/1` (Core2), `Gi0/2` (Ubuntu-Server), `Gi0/3` (Ubuntu-Mon-Server).  
Unused ports: `Gi1/0 - 3`, `Gi2/0 - 3`, `Gi3/0 - 3`.

```cisco
enable
configure terminal

vlan 999
 name BLACK-HOLE
 exit

interface range GigabitEthernet 1/0 - 3, GigabitEthernet 2/0 - 3, GigabitEthernet 3/0 - 3
 switchport mode access
 switchport access vlan 999
 shutdown
 exit

do write memory
```

##### On `Access-SW3`:
Used ports: `Gi0/0` (Core1), `Gi0/1` (Core2), `Gi0/2` (Ubuntu-Admin-PC).  
Unused ports: `Gi0/3`, `Gi1/0 - 3`, `Gi2/0 - 3`, `Gi3/0 - 3`.

```cisco
enable
configure terminal

vlan 999
 name BLACK-HOLE
 exit

interface range GigabitEthernet 0/3, GigabitEthernet 1/0 - 3, GigabitEthernet 2/0 - 3, GigabitEthernet 3/0 - 3
 switchport mode access
 switchport access vlan 999
 shutdown
 exit

do write memory
```

---

#### Verification & Screenshots
Verify SSH operation and interface shutdown status on all switches:
```cisco
show ip ssh
show ip interface brief | include down
```

![Switch Baseline Verification](images/03-switch-baseline.png)

> **Screenshot Instructions:**  
> Capture the terminal output of `show ip ssh` and `show ip interface brief` demonstrating that SSHv2 is enabled and unused interfaces are in `administratively down` state. Save to `images/03-switch-baseline.png`.

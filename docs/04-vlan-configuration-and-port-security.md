### 04 - VLAN Configuration and Port Security

#### Overview
This section details:
1. Creating all required enterprise VLANs on all five switches.
2. Configuring 802.1Q trunk ports on core-to-access uplinks, setting **Native VLAN 666**, and pruning VLANs 1 and 999.
3. Configuring access ports for end-user workstations, servers, and admin machines.
4. Implementing Layer 2 **Port Security** on end-user access ports with sticky MAC learning and violation shutdown.

---

#### Step 1: Create VLAN Database (Apply to All 5 Switches)

```cisco
enable
configure terminal

vlan 10
 name HR
vlan 20
 name SALES
vlan 30
 name FINANCE
vlan 50
 name INFRASTRUCTURE
vlan 60
 name MONITORING
vlan 99
 name MANAGEMENT
vlan 666
 name NATIVE
vlan 999
 name BLACK-HOLE
exit
do write memory
```

Verify with:
```cisco
show vlan brief
```

---

#### Step 2: Configure Core-to-Access 802.1Q Trunk Ports

##### On `HQ-Core-L3SW1`:
Uplinks connecting to Access-SW1 (`Gi0/2`), Access-SW2 (`Gi0/3`), and Access-SW3 (`Gi1/0`):
*(Note: Core-to-core links `Gi0/1` and `Gi1/1` are configured under EtherChannel in Module 05).*

```cisco
enable
configure terminal

interface range GigabitEthernet 0/2, GigabitEthernet 0/3, GigabitEthernet 1/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 no shutdown
 exit

do write memory
```

##### On `HQ-Core-L3SW2`:
Uplinks connecting to Access-SW1 (`Gi0/2`), Access-SW2 (`Gi0/3`), and Access-SW3 (`Gi1/0`):

```cisco
enable
configure terminal

interface range GigabitEthernet 0/2, GigabitEthernet 0/3, GigabitEthernet 1/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 no shutdown
 exit

do write memory
```

##### On `Access-SW1`:
Uplinks connecting to Core 1 (`Gi0/0`) and Core 2 (`Gi0/1`):

```cisco
enable
configure terminal

interface range GigabitEthernet 0/0 - 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 no shutdown
 exit

do write memory
```

##### On `Access-SW2`:
Uplinks connecting to Core 1 (`Gi0/0`) and Core 2 (`Gi0/1`):

```cisco
enable
configure terminal

interface range GigabitEthernet 0/0 - 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 no shutdown
 exit

do write memory
```

##### On `Access-SW3`:
Uplinks connecting to Core 1 (`Gi0/0`) and Core 2 (`Gi0/1`):

```cisco
enable
configure terminal

interface range GigabitEthernet 0/0 - 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,50,60,99,666
 switchport trunk allowed vlan remove 1,999
 switchport trunk native vlan 666
 no shutdown
 exit

do write memory
```

---

#### Step 3: Configure Access Ports and Port Security

##### On `Access-SW1` (Workstations):
* `Gi0/3`: HR-PC (VLAN 10)
* `Gi1/0`: Sales-PC (VLAN 20)
* `Gi1/1`: Finance-PC (VLAN 30)

```cisco
enable
configure terminal

! HR-PC
interface GigabitEthernet 0/3
 description HR-PC Access Port
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 no shutdown
 exit

! Sales-PC
interface GigabitEthernet 1/0
 description Sales-PC Access Port
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 no shutdown
 exit

! Finance-PC
interface GigabitEthernet 1/1
 description Finance-PC Access Port
 switchport mode access
 switchport access vlan 30
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 no shutdown
 exit

do write memory
```

##### On `Access-SW2` (Servers):
* `Gi0/2`: Ubuntu-Server (VLAN 50)
* `Gi0/3`: Ubuntu-Mon-Server (VLAN 60)

```cisco
enable
configure terminal

! Ubuntu-Server (DHCP, DNS, NTP, HTTP)
interface GigabitEthernet 0/2
 description Ubuntu-Server Infrastructure
 switchport mode access
 switchport access vlan 50
 no shutdown
 exit

! Ubuntu-Mon-Server (Syslog, SNMP)
interface GigabitEthernet 0/3
 description Ubuntu-Mon-Server Monitoring
 switchport mode access
 switchport access vlan 60
 no shutdown
 exit

do write memory
```

##### On `Access-SW3` (Admin Station):
* `Gi0/2`: Ubuntu-Admin-PC (VLAN 99)

```cisco
enable
configure terminal

interface GigabitEthernet 0/2
 description Ubuntu-Admin-PC Management Station
 switchport mode access
 switchport access vlan 99
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 no shutdown
 exit

do write memory
```

---

#### Verification & Screenshots
Verify trunks and port security tables:
```cisco
show interfaces trunk
show port-security
show port-security address
```

![Trunk and Port Security Verification](images/04-vlan-port-security.png)

> **Screenshot Instructions:**
#### Interfaces Trunk (Core 1)
<img src="../images/HQ-Core-L3SW1 Interface Trunk.png" alt="Interface Trunk" width="750"/>

#### Port Security (Access-SW1)
<img src="../images/Access-SW1 Port-Security.png" alt="Port Security" width="750"/>

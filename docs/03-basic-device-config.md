# 03 - Basic Device Hardening & Baseline Configuration

> **Phase 3 Implementation**  
> *Applies security baselines, encrypted credentials, SSHv2, banners, and black-hole isolation on all five Cisco switches.*

---

### Template Customization Parameters
Review and replace the following credentials and parameters before deployment:
* **Admin Username:** `[YOUR_SSH_USER]` *(Default: `RyanW`)*
* **Privileged Password:** `[YOUR_PASSWORD]` *(Default: `P@ssw0rd!`)*
* **DNS Domain Name:** `[YOUR_DOMAIN]` *(Default: `ecorp.local`)*
* **MOTD Banner Text:** `[YOUR_MOTD_BANNER]` *(Default: `AUTHORIZED USERS ONLY. UNAUTHORIZED ACCESS IS PROHIBITED!`)*

---

### 1. Lab Credentials Baseline

| Setting | Configuration Value | Security Purpose |
| :--- | :--- | :--- |
| **Enable Secret** | `[YOUR_PASSWORD]` | Type 5 MD5 hashed privileged EXEC access |
| **Console Password** | `[YOUR_PASSWORD]` | Secures serial/telnet console lines |
| **VTY Password** | Local User Auth | Disables plaintext line passwords in favor of local DB |
| **SSH Username** | `[YOUR_SSH_USER]` (Privilege 15) | Full administrative role |
| **SSH Domain** | `[YOUR_DOMAIN]` | Required to generate 2048-bit RSA keys |

---

### 2. Device Hostnames Configuration
Apply to each respective switch to ensure proper identification:

```cisco
enable
configure terminal
hostname [DEVICE_HOSTNAME]
exit
write memory
```

| Switch Hardware Role | Device Hostname |
| :--- | :--- |
| Core Multilayer Switch 1 | `L3-Multilayer-SW1` |
| Core Multilayer Switch 2 | `L3-Multilayer-SW2` |
| Access Switch 1 (Floors 1-2) | `L2-SW1` |
| Access Switch 2 (IT & Admin) | `L2-SW2` |
| Access Switch 3 (Server Farm) | `L2-SW3` |

---

### 3. Passwords, Console Security, and Service Encryption
Apply this configuration block to **all five switches**:

```cisco
enable
configure terminal

! Encrypt console line password with Type 7
service password-encryption

! Set privileged EXEC MD5 password
enable secret P@ssw0rd!

! Harden physical console line
line console 0
 password P@ssword!
 login
 exec-timeout 10 0
 logging synchronous
exit

! Disable DNS typo lookups
no ip domain-lookup
exit
write memory
```

---

### 4. SSHv2 Remote Management Configuration
Configure crypto keys and restrict VTY lines to SSH-only on **all five switches**:

```cisco
enable
configure terminal

! Define management domain name
ip domain-name ecorp.local

! Create local administrator account with privilege 15
username RyanW privilege 15 secret P@ssw0rd!

! Generate 2048-bit RSA key pair
crypto key generate rsa modulus 2048

! Enforce SSH Version 2 and modern ciphers
ip ssh version 2
ip ssh server algorithm encryption aes128-ctr aes192-ctr aes256-ctr

! Lock down VTY lines 0 through 4
line vty 0 4
 login local
 transport input ssh
 exec-timeout 10 0
 logging synchronous
exit
do write
```

---

### 5. Legal Warning Login Banner (MOTD)
Apply a legally compliant, non-welcoming banner on **all five switches**:

```cisco
enable
configure terminal
banner motd # Authorized Users Only! Unauthorized Access Is Prohibited! #
no banner exec
no banner login
exit
write memory
```

---

### 6. Black Hole VLAN & Unused Port Shutdown
To mitigate unauthorized physical access, unused ports are placed into a non-routed black hole VLAN (`999`) and administratively shut down.

```cisco
enable
configure terminal

! Create Black Hole VLAN on all switches
vlan 999
 name BLACK-HOLE
exit
```

#### Unused Ports by Switch
* **L3-Multilayer-SW1:** `Gi0/2-3`, `Gi1/2-3`, `Gi2/1-3`, `Gi3/2`
* **L3-Multilayer-SW2:** `Gi0/2-3`, `Gi1/1-3`, `Gi2/2-3`, `Gi3/3`
* **L2-SW1:** `Gi0/2-3`, `Gi1/1-3`, `Gi2/0-3`, `Gi3/1`, `Gi3/3`
* **L2-SW2:** `Gi0/2-3`, `Gi1/2-3`, `Gi2/2-3`, `Gi3/3`
* **L2-SW3:** `Gi0/2-3`, `Gi1/2-3`, `Gi2/1-3`, `Gi3/1`, `Gi3/3`

#### Example Application (`L3-Multilayer-SW1`):
```cisco
configure terminal
interface range GigabitEthernet0/2-3
 switchport mode access
 switchport access vlan 999
 shutdown
exit

interface range GigabitEthernet1/2-3
 switchport mode access
 switchport access vlan 999
 shutdown
exit

interface range GigabitEthernet2/1-3
 switchport mode access
 switchport access vlan 999
 shutdown
exit

interface GigabitEthernet3/2
 switchport mode access
 switchport access vlan 999
 shutdown
exit
do write
```

---

### 7. Verification & Proof of Execution

```cisco
! Check general device running-config
show running-config

! Confirm SSH status
show ip ssh

! Confirm RSA keys are active
show crypto key mypubkey rsa

! Confirm disabled ports are in VLAN 999
show interfaces status
```

 **Screenshot Examples:**
 #### HQ Core L3SW1
 ##### Running-Config
> <img src="../images/HQ-Core-L3SW1 Running-config1.png" alt="Running Config 1" width="750"/>
> <img src="../images/HQ-Core-L3SW1 Running-config2.png" alt="Running Config 2" width="750"/>
> <img src="../images/HQ-Core-L3SW1 Running-config3.png" alt="Running Config 3" width="1000"/>
#### SSH
 <img src="../images/HQ-Core-L3SW1 SSH.png" alt="SSH Verification" width="1000"/>
 #### SSH Key
 <img src="../images/HQ-Core-L3SW1 SSHKey.png" alt="SSH Key Verification" width="1000"/>
 #### Interface Status
  <img src="../images/HQ-Core-L3SW1 Interface Status.png" alt="SSH Key Verification" width="1000"/>
> `![Switch SSH & Running Config Verification](images/03-switch-hardening-verify.png)`  
> *Insert terminal screenshot showing `show ip ssh` and `show interfaces status`.*

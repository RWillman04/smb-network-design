# 09 - Linux DHCP Server & Switch Relay (IP Helper)

> **Phase 4.6 Implementation**  
> *Deploys ISC-DHCP server on Ubuntu Linux and configures Cisco `ip helper-address` on all department SVIs.*

---

### 📋 Template Customization Parameters
* **DHCP Server Host:** `Ubuntu-Infra-Server` (`172.16.0.5`)
* **DHCP Pool Ranges:** `.11` to `.254` across VLANs 10, 20, 30, and 40
* **Lease Time:** `86400` (24 hours)

---

### 1. Ubuntu-Infra-Server Netplan Configuration
Disable cloud-init network management to preserve static settings:
```bash
sudo nano /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
# Add line: network: {config: disabled}
```

Edit `/etc/netplan/50-cloud-init.yaml`:
```yaml
network:
  version: 2
  ethernets:
    ens3:
      addresses:
        - 172.16.0.5/25
      routes:
        - to: default
          via: 172.16.0.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
```
Apply Netplan: `sudo netplan apply`.

---

### 2. ISC-DHCP-Server Installation & Pool Definition
Install package:
```bash
sudo apt update && sudo apt install isc-dhcp-server -y
```

Set listening interface in `/etc/default/isc-dhcp-server`:
```ini
INTERFACESv4="ens3"
```

Configure pools in `/etc/dhcp/dhcpd.conf`:
```conf
authoritative;
default-lease-time 86400;
max-lease-time 86400;

option domain-name "ecorp.local";
option domain-name-servers 172.16.0.5;
option ntp-servers 172.16.0.5;

# VLAN 50 Infrastructure Subnet declaration (no pool)
subnet 172.16.0.0 netmask 255.255.255.128 { }

# Department Pools
subnet 192.168.0.0 netmask 255.255.255.0 {
    range 192.168.0.11 192.168.0.254;
    option routers 192.168.0.1;
}
subnet 192.168.1.0 netmask 255.255.255.0 {
    range 192.168.1.11 192.168.1.254;
    option routers 192.168.1.1;
}
subnet 192.168.2.0 netmask 255.255.255.0 {
    range 192.168.2.11 192.168.2.254;
    option routers 192.168.2.1;
}
subnet 192.168.3.0 netmask 255.255.255.0 {
    range 192.168.3.11 192.168.3.254;
    option routers 192.168.3.1;
}
```
Start service: `sudo systemctl restart isc-dhcp-server && sudo systemctl enable isc-dhcp-server`.

---

### 3. Cisco DHCP Relay (`ip helper-address`)
Apply helper address to department SVIs on **both core switches**:

```cisco
! On L3-Multilayer-SW1 and L3-Multilayer-SW2:
interface Vlan10
 ip helper-address 172.16.0.5
exit
interface Vlan20
 ip helper-address 172.16.0.5
exit
interface Vlan30
 ip helper-address 172.16.0.5
exit
interface Vlan40
 ip helper-address 172.16.0.5
exit
do write
```

---

### 4. Verification
* On VPCS workstations: Execute `ip dhcp` and confirm dynamic IP, mask, and gateway lease.
* Check active leases on server: `cat /var/lib/dhcp/dhcpd.leases`.

> 📸 **Screenshot Placeholder:**
> `![VPCS DHCP Acquisition](images/09-vpcs-dhcp-lease.png)`  
> *Insert terminal output of VPCS `show ip` after successful DHCP acquisition.*

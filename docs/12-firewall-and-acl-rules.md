# 12 - Firewall Rules and Access Control Lists (ACLs)

> **Phase 4.9 & Phase 5 Implementation**  
> *Enforces zero-trust departmental isolation, service access permissions, and stateful perimeter inspection.*

---

### 📋 Template Customization Parameters
* **ACL Naming:** Extended ACLs named `VLAN[ID]-IN`
* **Department Isolation:** Denies inter-department communication; permits established return TCP and DNS/DHCP/NTP/HTTP to servers.
* **Management Restrictions:** Full access reserved exclusively for IT (`VLAN 40`) and Admin (`VLAN 99`).

---

### 1. Security Policy Matrix

| Source Traffic | Internet Access | Other Departments | Infrastructure Server | Monitoring Server | Management SVI / Admin | ICMP Rules |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 10, 20, 30** | PERMIT | DENY | PERMIT (DNS, DHCP, NTP, HTTP) | PERMIT (SNMP traps, Syslog) | DENY | Echo-reply to IT/Admin only |
| **VLAN 40 (IT)** | PERMIT | PERMIT | PERMIT (Full Access) | PERMIT (Full Access) | PERMIT | PERMIT ALL |
| **VLAN 99 (Admin)** | PERMIT | PERMIT | PERMIT (Full Access) | PERMIT (Full Access) | PERMIT | PERMIT ALL |
| **VLAN 50, 60** | PERMIT | N/A | Local Tier Access | Syslog/SNMP traffic | PERMIT | PERMIT ALL |

---

### 2. pfSense Stateful Firewall Rules
Navigate to **Firewall -> Rules** on interfaces `L3MULTILAYERSW1LINK` and `L3MULTILAYERSW2LINK`:
1. **Pass OSPF:** Protocol `OSPF`, Source `Any`, Destination `Any`.
2. **Pass OSPF Multicast:** Destination `224.0.0.5` and `224.0.0.6`.
3. **Pass NTP:** UDP Source `10.0.0.X`, Destination `172.16.0.5`, Port `123`.
4. **Pass DNS:** TCP/UDP Source `10.0.0.X`, Destination `172.16.0.5`, Port `53`.
5. **Pass Syslog:** UDP Source `10.0.0.X`, Destination `172.16.0.135`, Port `514`.
6. **Pass Internal Subnets to WAN:** Source `192.168.0.0/16`, Destination `Any`.
7. **Pass Server Subnets to WAN:** Source `172.16.0.0/16`, Destination `Any`.

---

### 3. Cisco Extended Access Control Lists (ACLs)
Apply identically to **both Core Switches** (`L3-Multilayer-SW1` and `L3-Multilayer-SW2`):

```cisco
enable
configure terminal

! VLAN 10 (HR Department Inbound ACL)
ip access-list extended VLAN10-IN
 permit ospf any any
 permit udp any host 224.0.0.102 eq 1985
 permit icmp any 192.168.3.0 0.0.0.255 echo-reply
 permit icmp any 192.168.99.0 0.0.0.255 echo-reply
 deny icmp any any
 permit tcp any any established
 permit udp any host 172.16.0.5 eq 67
 permit udp any host 172.16.0.5 eq 68
 permit udp any host 172.16.0.5 eq 53
 permit tcp any host 172.16.0.5 eq 53
 permit udp any host 172.16.0.5 eq 123
 permit tcp any host 172.16.0.5 eq 80
 permit udp any host 172.16.0.135 eq 514
 permit udp any host 172.16.0.135 eq 162
 deny ip any 172.16.0.0 0.0.0.127
 deny ip any 172.16.0.128 0.0.0.127
 deny ip any host 192.168.99.10
 deny ip any 192.168.0.0 0.0.0.255
 deny ip any 192.168.1.0 0.0.0.255
 deny ip any 192.168.2.0 0.0.0.255
 deny ip any 192.168.3.0 0.0.0.255
 permit ip any any
exit

! Apply to SVI
interface Vlan10
 ip access-group VLAN10-IN in
exit

! Apply matching VLAN20-IN to Vlan20 and VLAN30-IN to Vlan30.

! VLAN 40 (IT Department Full Access)
ip access-list extended VLAN40-IN
 permit ospf any any
 permit udp any host 224.0.0.102 eq 1985
 permit icmp any any
 permit tcp any any established
 permit udp any host 172.16.0.135 eq 514
 permit udp any any eq 161
 permit ip any any
exit
interface Vlan40
 ip access-group VLAN40-IN in
exit

! VLAN 99 (Management VLAN Full Access)
ip access-list extended VLAN99-IN
 permit ospf any any
 permit udp any host 224.0.0.102 eq 1985
 permit icmp any any echo
 deny icmp any any echo-reply
 permit icmp any any
 permit tcp any any established
 permit udp host 192.168.99.2 eq 161 host 172.16.0.135
 permit udp host 192.168.99.3 eq 161 host 172.16.0.135
 permit udp host 192.168.99.4 eq 161 host 172.16.0.135
 permit udp host 192.168.99.5 eq 161 host 172.16.0.135
 permit udp host 192.168.99.6 eq 161 host 172.16.0.135
 permit udp any host 172.16.0.135 eq 514
 permit ip any any
exit
interface Vlan99
 ip access-group VLAN99-IN in
exit
do write
```

---

### 4. Verification & ACL Hit Counters
Execute the verification suite to prove security controls:
1. **Department Isolation:** From `PC1-HR`, execute `ping 192.168.1.11` (Sales). *Expected outcome: Dropped/Unreachable.*
2. **IT Access:** From `PC4-IT`, execute `ping 192.168.0.11` (HR). *Expected outcome: Successful.*
3. **Internet Access:** From Core Switch, ping `8.8.8.8 source vlan 10`. *Expected outcome: Successful.*
4. **SSH Compatibility Flag (Ubuntu Admin PC to Cisco):**
   ```bash
   ssh -oKexAlgorithms=+diffie-hellman-group14-sha1 -oHostKeyAlgorithms=+ssh-rsa [YOUR_SSH_USER]@192.168.99.2
   ```
5. **Inspect Hit Counters:**
   ```cisco
   show ip access-lists
   ```

> 📸 **Screenshot Placeholder:**
> `![ACL Hit Counters](images/12-acl-hit-counters.png)`  
> *Insert terminal screenshot of `show ip access-lists` showing matched rules.*

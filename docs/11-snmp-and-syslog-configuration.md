# 11 - Centralized Logging (Syslog) and Network Monitoring (SNMP)

> **Phase 4.8 Implementation**  
> *Configures centralized Syslog log collection and SNMP network monitoring across all enterprise assets.*

---

### 📋 Template Customization Parameters
* **Monitoring Server IP:** `172.16.0.135` (`Ubuntu-Mon-Server`)
* **SNMP Community String:** `[YOUR_SNMP_COMMUNITY]` *(Default: `ecorpSNMP`)*
* **Syslog UDP Port:** `514`

---

### 1. Centralized Syslog Deployment (Rsyslog)
Configure `Ubuntu-Mon-Server` to accept remote UDP syslog packets:
Edit `/etc/rsyslog.conf`:
```conf
module(load="imudp")
input(type="imudp" port="514")

$template CiscoTemplate,"/var/log/network/%HOSTNAME%/%PROGRAMNAME%.log"
*.* ?CiscoTemplate
```
Restart service: `sudo systemctl restart rsyslog`.

#### Switch Syslog Client Configuration (All Five Switches):
```cisco
configure terminal
service timestamps log datetime msec
logging host 172.16.0.135
logging trap informational
exit
```

#### pfSense Syslog Forwarding:
In WebGUI, navigate to **Status -> System Logs -> Settings**:
* Check **Enable Remote Logging**.
* Remote log servers: `172.16.0.135:514`.

---

### 2. SNMP Monitoring Configuration
Install SNMP utilities on `Ubuntu-Mon-Server`:
```bash
sudo apt install snmp snmpd libsnmp-dev -y
```

#### Switch SNMP Agent Configuration (All Switches):
```cisco
configure terminal
snmp-server community [YOUR_SNMP_COMMUNITY] RO
snmp-server location GNS3-Corporate-Campus
snmp-server contact admin@[YOUR_DOMAIN]
snmp-server host 172.16.0.135 version 2c [YOUR_SNMP_COMMUNITY]
exit
```

---

### 3. Verification Commands
* On `Ubuntu-Mon-Server`: Poll switch information via SNMP:
  ```bash
  snmpget -v2c -c [YOUR_SNMP_COMMUNITY] 192.168.99.2 sysUpTime.0
  snmpget -v2c -c [YOUR_SNMP_COMMUNITY] 192.168.99.2 sysName.0
  ```
* On `Ubuntu-Mon-Server`: Monitor live incoming network logs:
  ```bash
  tail -f /var/log/syslog
  ```

> 📸 **Screenshot Placeholder:**
> `![SNMP Polling and Syslog Output](images/11-snmp-syslog-verify.png)`  
> *Insert terminal output of `snmpget` and incoming switch syslog messages.*

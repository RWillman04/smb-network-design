### 11 - Telemetry, Syslog, and SNMP Monitoring

#### Overview
This module deploys centralized network telemetry and observability on **Ubuntu-Mon-Server** (172.16.0.135 on VLAN 60):
1. Configuring **Rsyslog** to receive remote UDP 514 syslog messages from all switches.
2. Configuring Cisco switches to export informational system logs.
3. Enabling **SNMPv2c** on all network switches and polling health metrics from the monitoring server.

---

#### Step 1: Configure Centralized Rsyslog on Ubuntu-Mon-Server
Enable UDP 514 reception in /etc/rsyslog.conf and restart service:
```bash
sudo systemctl restart rsyslog
sudo ss -ulnp | grep 514
```

---

#### Step 2: Configure Cisco Switches for Remote Syslog
Apply to ALL 5 Cisco Switches:
```cisco
enable
configure terminal
logging host 172.16.0.135
logging trap informational
service timestamps log datetime msec
logging on
exit
do write memory
```

---

#### Step 3: Configure SNMPv2c Monitoring
Apply to ALL 5 Cisco Switches:
```cisco
enable
configure terminal
snmp-server community [YOUR_SNMP_COMMUNITY] RO
snmp-server location "HQ Building A Data Center"
snmp-server contact "admin@[YOUR_DOMAIN]"
exit
do write memory
```

---

#### Verification & Screenshots
Verify SNMP polling from Ubuntu-Mon-Server:
```bash
snmpget -v2c -c [YOUR_SNMP_COMMUNITY] 192.168.99.2 DISMAN-EVENT-MIB::sysUpTimeInstance
```

![Telemetry Verification](images/11-syslog-snmp.png)

> **Screenshot Instructions:**
> Capture terminal output showing live syslog messages received from HQ-Core-L3SW1 alongside a successful snmpget response. Save to images/11-syslog-snmp.png.

# 10 - Internal Infrastructure Services (DNS, NTP, HTTP)

> **Phase 4.7 Implementation**  
> *Deploys internal authoritative DNS (BIND9), local NTP time synchronization (Chrony), and Intranet HTTP (Apache2) on Ubuntu.*

---

### 📋 Template Customization Parameters
* **Server IP:** `172.16.0.5` (`Ubuntu-Infra-Server`)
* **Internal Domain Name:** `[YOUR_DOMAIN]` *(Default: `ecorp.local`)*
* **Upstream DNS Forwarders:** `8.8.8.8`, `8.8.4.4`

---

### 1. Authoritative Internal DNS (BIND9)
Install BIND9:
```bash
sudo apt update && sudo apt install bind9 bind9utils bind9-doc -y
```

Configure forwarders in `/etc/bind/named.conf.options`:
```conf
options {
        directory "/var/cache/bind";
        forwarders {
                8.8.8.8;
                8.8.4.4;
        };
        dnssec-validation auto;
        listen-on { any; };
        allow-query { any; };
};
```

Define forward zone in `/etc/bind/named.conf.local`:
```conf
zone "ecorp.local" {
    type master;
    file "/etc/bind/db.ecorp.local";
};
```

Create zone file `/etc/bind/db.ecorp.local`:
```conf
$TTL    604800
@       IN      SOA     ns.ecorp.local. admin.ecorp.local. (
                              2         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      ns.ecorp.local.
ns      IN      A       172.16.0.5
www     IN      A       172.16.0.5
ubuntu-infra-server IN A 172.16.0.5
ubuntu-mon-server   IN A 172.16.0.135
ubuntu-admin-pc     IN A 192.168.99.10
```
Restart service: `sudo systemctl restart bind9`.

---

### 2. Enterprise Network Time Protocol (Chrony)
Configure Chrony on `Ubuntu-Infra-Server` to act as NTP master for all switches and endpoints:
```bash
sudo apt install chrony -y
```
Edit `/etc/chrony/chrony.conf`:
```conf
pool pool.ntp.org iburst
allow 192.168.0.0/16
allow 172.16.0.0/16
local stratum 8
```
Restart service: `sudo systemctl restart chrony`.

#### Switch NTP Client Configuration (All Switches):
```cisco
ntp server 172.16.0.5
```

---

### 3. Intranet Web Server (Apache2)
```bash
sudo apt install apache2 -y
echo "<h1>Welcome to E-Corp Corporate Intranet</h1><p>Internal network services operational.</p>" | sudo tee /var/www/html/index.html
sudo systemctl restart apache2
```

---

### 4. Verification Commands
* From Admin PC: `curl http://www.ecorp.local`
* From Switches: `show ntp status` and `show ntp associations`
* From Workstations: `nslookup www.ecorp.local`

> 📸 **Screenshot Placeholder:**
> `![Intranet Web and DNS Resolution](images/10-dns-web-verify.png)`  
> *Insert terminal output of `curl http://www.ecorp.local` and `show ntp status`.*

### 09 - Centralized DHCP and IP Helper Configuration

#### Overview
This section details deploying centralized dynamic host configuration on the Linux server and configuring the Cisco core switches as DHCP relays:
1. Assigning a persistent static IP to **Ubuntu-Server** (`172.16.0.5/25` on VLAN 50).
2. Installing and configuring **isc-dhcp-server** with address pools for all departmental subnets.
3. Configuring Cisco **IP Helper Addresses** (`ip helper-address 172.16.0.5`) on all user SVIs across both core switches.

---

#### Step 1: Configure Static IP on Ubuntu-Server

Log in to `Ubuntu-Infra-Server` using default credentials: User `ubuntu` Password `ubuntu` (connected to `Access-SW2` interface `Gi0/2`):

```bash
# Disable cloud-init network configuration
sudo bash -c 'echo "network: {config: disabled}" > /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg'

# Configure Netplan static addressing
sudo tee /etc/netplan/50-cloud-init.yaml <<EOF
network:
  version: 2
  ethernets:
    ens3:
      dhcp4: no
      addresses:
        - 172.16.0.5/25
      routes:
        - to: default
          via: 172.16.0.1
      nameservers:
        addresses:
          - 172.16.0.5
          - 8.8.8.8
EOF

sudo chmod 600 /etc/netplan/50-cloud-init.yaml
sudo netplan apply
ip addr show ens3
```

---

#### Step 2: Install and Configure `isc-dhcp-server`

```bash
sudo apt-get update
sudo apt-get install -y isc-dhcp-server

# Bind to ens3
sudo sed -i 's/INTERFACESv4=""/INTERFACESv4="ens3"/' /etc/default/isc-dhcp-server

# Configure DHCP Pools
sudo tee /etc/dhcp/dhcpd.conf <<EOF
default-lease-time 86400;
max-lease-time 604800;
authoritative;

# Local Subnet (VLAN 50 Infrastructure)
subnet 172.16.0.0 netmask 255.255.255.128 {
  option routers 172.16.0.1;
  option subnet-mask 255.255.255.128;
  option domain-name "ecorp.local";
  option domain-name-servers 172.16.0.5, 8.8.8.8;
  option ntp-servers 172.16.0.5;
}

# VLAN 10 (HR)
subnet 192.168.0.0 netmask 255.255.255.0 {
  range 192.168.0.10 192.168.0.254;
  option routers 192.168.0.1;
  option subnet-mask 255.255.255.0;
  option domain-name "ecorp.local";
  option domain-name-servers 172.16.0.5, 8.8.8.8;
  option ntp-servers 172.16.0.5;
}

# VLAN 20 (Sales)
subnet 192.168.1.0 netmask 255.255.255.0 {
  range 192.168.1.10 192.168.1.254;
  option routers 192.168.1.1;
  option subnet-mask 255.255.255.0;
  option domain-name "ecorp.local";
  option domain-name-servers 172.16.0.5, 8.8.8.8;
  option ntp-servers 172.16.0.5;
}

# VLAN 30 (Finance)
subnet 192.168.2.0 netmask 255.255.255.0 {
  range 192.168.2.10 192.168.2.254;
  option routers 192.168.2.1;
  option subnet-mask 255.255.255.0;
  option domain-name "ecorp.local";
  option domain-name-servers 172.16.0.5, 8.8.8.8;
  option ntp-servers 172.16.0.5;
}

# VLAN 40 (IT)
subnet 192.168.3.0 netmask 255.255.255.0 {
  range 192.168.3.10 192.168.3.254;
  option routers 192.168.3.1;
  option subnet-mask 255.255.255.0;
  option domain-name "ecorp.local";
  option domain-name-servers 172.16.0.5, 8.8.8.8;
  option ntp-servers 172.16.0.5;
}
EOF

sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server --no-pager
```

---

#### Step 3: Configure Cisco IP Helper Relay

Because DHCP clients broadcast (`255.255.255.255`), routers and L3 switches block requests from crossing VLAN boundaries. Applying `ip helper-address 172.16.0.5` converts broadcasts into unicast packets routed to the Linux server.

##### Apply to BOTH `HQ-Core-L3SW1` and `HQ-Core-L3SW2`:
```cisco
enable
configure terminal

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

do write memory
```

---

#### Verification & Screenshots
From client workstations (`HR-PC`, `Sales-PC`, `Finance-PC`), execute:
```text
ip dhcp
show ip
```

![DHCP Lease Verification](images/09-dhcp-lease.png)

> **Screenshot Instructions:**  
> Capture successful DHCP lease acquisition on `HR-PC` showing IP `192.168.0.10`, gateway `192.168.0.1`, and DNS `172.16.0.5`. Save to `images/09-dhcp-lease.png`.

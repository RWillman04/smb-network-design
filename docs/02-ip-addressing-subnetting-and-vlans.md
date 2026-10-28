# 02 — IP Addressing, Subnetting, and VLANs

**Status:** Proposed plan — finalize after checking all transit links and services.

## Addressing Approach

The proposed design uses the private `10.10.0.0/16` space, with one `/24` subnet per user or service VLAN. This is simple to read and leaves room for additional networks, though it is not a minimal-address VLSM allocation.

## Proposed VLAN Table

| VLAN ID | Name | Network | Intended use | Default gateway (virtual) |
|---:|---|---|---|---|
| 10 | HR | `10.10.10.0/24` | HR workstations | `10.10.10.1` |
| 20 | Finance | `10.10.20.0/24` | Finance workstations | `10.10.20.1` |
| 30 | Sales | `10.10.30.0/24` | Sales endpoints | `10.10.30.1` |
| 50 | Servers | `10.10.50.0/24` | Infrastructure services | `10.10.50.1` |
| 60 | Guest_WiFi | `10.10.60.0/24` | Guest endpoints; restricted access | `10.10.60.1` |
| 99 | Management | `10.10.99.0/24` | Device management and admin workstation | `10.10.99.1` |
| 999 | Unused native VLAN | No SVI/subnet planned | Unused native VLAN on trunks, if supported | None |

## Proposed Static Addresses

| Device/interface | Address | Purpose | Confirmed? |
|---|---|---|---|
| Ubuntu-Server | `10.10.50.10/24` | Infrastructure services | No |
| Ubuntu-Admin-PC | `10.10.99.10/24` | Administrative workstation | No |
| L3-Multilayer-SW1 Loopback0 | `10.255.255.1/32` | Proposed OSPF router ID source | No |
| L3-Multilayer-SW2 Loopback0 | `10.255.255.2/32` | Proposed OSPF router ID source | No |
| pfSense OSPF router ID | `10.255.255.254` | Proposed routing identifier | No |

Document the actual IPs assigned to each switch SVI and each routed transit link before configuration.

## Address Allocation Rules

- Reserve `.1` for the HSRP virtual gateway where HSRP is implemented.
- Assign unique addresses to each switch SVI within the subnet.
- Use static addresses or DHCP reservations for infrastructure services.
- Exclude static infrastructure addresses from DHCP pools.
- Document transit networks separately from user VLAN networks.

## Items to Resolve

- Define the IP subnet and interface addresses for each core-to-firewall link.
- Confirm the DHCP server's default gateway and the need for DHCP relay on client VLAN gateways.
- Confirm whether the guest network can reach DNS while remaining blocked from other internal networks.
- Check that all OSPF network statements match real interfaces and subnets.

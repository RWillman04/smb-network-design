
# 04 — VLAN Configuration and Port Security

**Status:** In Progress

## Objective

Create the planned VLANs, assign endpoint ports to the correct VLANs, configure trunks, and apply appropriate controls to end-user ports.

## VLANs to Create

Use the VLAN IDs and names in [the addressing plan](02-ip-addressing-subnetting-and-vlans.md).

## Port Assignment Table

Complete this table from the actual topology:

| Switch | Interface | Connected endpoint/device | VLAN or trunk | Security settings | Status |
|---|---|---|---|---|---|
| Access-SW1 | Gi0/3 | HR endpoint(s) | VLAN 10 | Port security | Completed |
| Access-SW1 | Gi1/1 | Finance endpoint(s) | VLAN 20 | Port security | Completed |
| Access-SW1 | Gi1/0 | Sales endpoint(s) | VLAN 30 | Port Security | Completed | 
| Access-SW2 | Gi0/2 | Ubuntu-Server | VLAN 50 | Static service endpoint | Planned |
| Access-SW3 | Gi0/2 | Ubuntu-Admin-PC | VLAN 99 | Management endpoint | Planned |




## Verification

Capture results from applicable commands such as:
- `show vlan brief`
- `show interfaces trunk`
- `show port-security`
- `show port-security interface <INTERFACE>`

## Test Cases

| Test | Expected result | Actual result |
|---|---|---|
| Endpoint connected to assigned access port | Receives expected VLAN membership | Not tested |
| Trunk carries only required VLANs | Required VLANs pass; others are not allowed | Not tested |
| Unauthorized MAC appears on secured port | Configured violation action occurs | Not tested |

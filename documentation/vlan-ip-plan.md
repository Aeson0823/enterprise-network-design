# VLAN and IP Addressing Plan

The project separates the enterprise network into four operational VLANs and one unused-port/native VLAN.

| VLAN | Name | Purpose | Subnet | Gateway | DHCP exclusion |
|---:|---|---|---|---|---|
| 10 | STAFF | Staff / Admin | `192.168.10.0/24` | `192.168.10.1` | `.1–.10` |
| 20 | STUDENT | Student / User | `192.168.20.0/24` | `192.168.20.1` | `.1–.10` |
| 30 | GUEST | Guest / Public | `192.168.30.0/24` | `192.168.30.1` | `.1–.10` |
| 99 | MGMT | Switch and router management | `192.168.99.0/24` | `192.168.99.1` | `.1–.20` |
| 999 | BLACKHOLE | Unused switch ports and native VLAN | No user subnet | — | — |

## Infrastructure addresses

| Device / interface | Address |
|---|---|
| R1 VLAN 10 gateway | `192.168.10.1/24` |
| R1 VLAN 20 gateway | `192.168.20.1/24` |
| R1 VLAN 30 gateway | `192.168.30.1/24` |
| R1 VLAN 99 gateway | `192.168.99.1/24` |
| S1 management SVI | `192.168.99.11/24` |
| S2 management SVI | `192.168.99.12/24` |
| R1–R2 WAN | `192.168.100.0/30` |
| R1 WAN interface | `192.168.100.1/30` |
| R2 WAN interface | `192.168.100.2/30` |
| R2 external interface | `203.0.113.1/24` |
| External test host | `203.0.113.10` |

The report's DHCP verification evidence shows client leases such as `.11` for the first three VLANs and `.21` for the Management VLAN, consistent with the documented exclusion ranges.

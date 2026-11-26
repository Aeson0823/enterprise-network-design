# Enterprise Network Design and Implementation

**Course:** NET2201 – Computer Network  
**Project:** Design and Implementation of a Small-to-Medium Enterprise Network  
**Project type:** Group project  
**Tools:** Cisco Packet Tracer and Cisco IOS-based networking devices

## Overview

This project redesigns a small enterprise network from a flat network into a segmented, centrally managed, and more resilient network. Four user groups are separated into VLANs, with inter-VLAN routing provided by Router-on-a-Stick. The design also includes centralized DHCP, redundant switch connectivity, Layer 2 protections, secure remote management, and a simulated external network.

The repository includes the Packet Tracer activity file, the topology diagram, configuration examples transcribed from the submitted assignment, and selected verification evidence.

## Network topology

![Enterprise network topology](topology/network-topology.png)

### Device roles

| Device | Model / role | Responsibility |
|---|---|---|
| R1 | Cisco ISR4321 | Router-on-a-Stick, DHCP server, default route |
| R2 | Cisco ISR4321 | Simulated ISP router and return route |
| S1 | Cisco 2960 | Primary access switch and STP root bridge |
| S2 | Cisco 2960 | Secondary access switch |
| PC-A to PC-D | End devices | Staff, Student, Guest, and Management VLAN clients |
| External host | PC / server | Tests reachability beyond the internal VLANs |

## VLAN and IPv4 addressing plan

| VLAN ID | Name | Purpose | Network | Default gateway |
|---:|---|---|---|---|
| 10 | STAFF | Staff / Admin | `192.168.10.0/24` | `192.168.10.1` |
| 20 | STUDENT | Student / User | `192.168.20.0/24` | `192.168.20.1` |
| 30 | GUEST | Guest / Public | `192.168.30.0/24` | `192.168.30.1` |
| 99 | MGMT | Network management | `192.168.99.0/24` | `192.168.99.1` |
| 999 | BLACKHOLE | Unused ports / native VLAN | No user subnet | — |

The router-to-router WAN link uses `192.168.100.0/30`. The simulated external network uses `203.0.113.0/24`, with the external test host at `203.0.113.10` as shown in the assignment evidence.

## Main technologies

- **VLANs and 802.1Q trunking:** Separate user roles into Layer 2 broadcast domains and carry multiple VLANs over trunk links.
- **Router-on-a-Stick:** R1 uses subinterfaces to route between VLANs.
- **DHCPv4:** R1 provides a separate address pool for each operational VLAN.
- **LACP EtherChannel:** Two physical switch links are combined into Port-Channel 1.
- **PVST+:** S1 is configured as the root bridge for VLANs 10, 20, 30, and 99.
- **Layer 2 security:** Port Security, sticky MAC learning, BPDU Guard, PortFast on host ports, unused-port shutdown, and Native VLAN 999.
- **SSH v2:** Encrypted remote device management with local authentication.
- **Static routing:** R1 forwards non-local traffic to R2; R2 has a return route to the internal networks.

## Repository contents

```text
enterprise-network-design/
├── README.md
├── .gitignore
├── topology/
│   └── network-topology.png
├── packet-tracer/
│   └── enterprise-network.pkt
├── configurations/
│   ├── R1.txt
│   ├── R2.txt
│   ├── S1.txt
│   └── S2.txt
├── documentation/
│   ├── vlan-ip-plan.md
│   ├── dhcp-configuration.md
│   └── security-implementation.md
└── screenshots/
    └── other-evidence/
```

## Verification

The assignment report records the following checks:

- DHCP leases issued to clients in the operational VLANs.
- Inter-VLAN connectivity tested between client PCs.
- External reachability tested against `203.0.113.10`.
- EtherChannel status checked on S1 and S2.
- STP root bridge selection verified.
- Port Security status checked on access ports.
- SSH remote management tested.

The screenshots are supporting evidence from the submitted assignment. Results should be re-tested in Packet Tracer before relying on them as evidence of a later configuration change.

## Troubleshooting notes

Two documented issues were investigated:

1. **DHCP address allocation:** The management VLAN's excluded range reserved addresses `.1` through `.20`, so the first dynamic lease was expected to start at `.21`. The report describes checking the exclusion range and DHCP pool before treating this as a switching fault.
2. **S1-to-R1 link issue:** The report documents a physical Layer 1 connectivity issue and the use of cable replacement / link verification during the lab troubleshooting process.

## Reproducing the project

1. Open `packet-tracer/enterprise-network.pkt` in Cisco Packet Tracer.
2. Inspect the topology and device connections.
3. Review the device configuration examples in `configurations/`.
4. Run the relevant `show` commands and connectivity tests.
5. Compare your results with the evidence in `screenshots/`.

> **Important:** The configuration files in this repository are sanitized reference transcriptions based on the assignment report. They may need interface-name or device-model adjustments when loaded onto different Packet Tracer devices. Replace all placeholders before using SSH locally. Do not publish real passwords, private keys, or personal account details.

## Academic attribution

This was completed as a group assignment. The repository is a portfolio presentation of the group's network design and implementation work. Individual contributions should be described accurately and with the agreement of the group members.

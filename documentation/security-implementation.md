# Security Implementation

The assignment applies Layer 2 protections and encrypted remote administration.

## Switch protections

- Port Security with sticky MAC learning.
- Maximum of two learned MAC addresses on documented access ports.
- Violation mode set to `restrict`.
- PortFast and BPDU Guard on end-device access ports.
- Unused ports assigned to VLAN 999 and administratively shut down.
- Native VLAN changed to VLAN 999 on trunks.
- DTP negotiation disabled where documented (`switchport nonegotiate`).
- PVST+ used to maintain a loop-free Layer 2 topology, with S1 selected as root.

## Secure management

SSH version 2 and local user authentication are configured on the network devices. Telnet is not enabled in the documented VTY configuration.

The configuration files use placeholders such as `<SET_A_PRIVATE_ADMIN_PASSWORD>`. Set unique credentials locally and never commit actual passwords, private keys, or credential files to GitHub.

## Useful verification commands

```text
show port-security
show port-security interface fa0/1
show spanning-tree vlan 10
show etherchannel summary
show interfaces trunk
show ip ssh
```

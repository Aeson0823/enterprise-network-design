# DHCP Configuration

R1 provides centralized DHCP services, with one pool for each operational VLAN.

| Pool | Network | Default gateway | DNS server | Excluded range |
|---|---|---|---|---|
| `STAFF_POOL` | `192.168.10.0/24` | `192.168.10.1` | `8.8.8.8` | `192.168.10.1–192.168.10.10` |
| `STUDENT_POOL` | `192.168.20.0/24` | `192.168.20.1` | `8.8.8.8` | `192.168.20.1–192.168.20.10` |
| `GUEST_POOL` | `192.168.30.0/24` | `192.168.30.1` | `8.8.8.8` | `192.168.30.1–192.168.30.10` |
| `MGMT_POOL` | `192.168.99.0/24` | `192.168.99.1` | `8.8.8.8` | `192.168.99.1–192.168.99.20` |

## Design notes

- The gateway addresses are excluded so DHCP does not allocate them to clients.
- The Management VLAN has a larger exclusion range to reserve addresses for network infrastructure.
- The assignment report records the first dynamic Management VLAN lease as `192.168.99.21`.

## Verification commands

```text
show ip dhcp pool
show ip dhcp binding
show running-config | section dhcp
```

The router configuration is in [`../configurations/R1.txt`](../configurations/R1.txt).

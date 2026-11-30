# Security Configuration

## Objective
Restrict direct IP communication between HR and Finance while preserving other explicitly tested access paths.

## ACL policy
| ACL | Applied inbound on | Deny | Permit |
|---|---|---|---|
| HR_RESTRICTIONS | R1 G0/0.20 | 192.168.20.0/27 → 192.168.30.0/27 | 192.168.20.0/27 → any |
| FINANCE_RESTRICTIONS | R1 G0/0.30 | 192.168.30.0/27 → 192.168.20.0/27 | 192.168.30.0/27 → any |

## Cisco IOS configuration reference
```text
ip access-list extended HR_RESTRICTIONS
 deny ip 192.168.20.0 0.0.0.31 192.168.30.0 0.0.0.31
 permit ip 192.168.20.0 0.0.0.31 any
!
interface GigabitEthernet0/0.20
 ip access-group HR_RESTRICTIONS in
!
ip access-list extended FINANCE_RESTRICTIONS
 deny ip 192.168.30.0 0.0.0.31 192.168.20.0 0.0.0.31
 permit ip 192.168.30.0 0.0.0.31 any
!
interface GigabitEthernet0/0.30
 ip access-group FINANCE_RESTRICTIONS in
```

## Interpretation and limitations
- These ACLs are stateless packet filters, not a stateful firewall.
- They block traffic sourced from each protected subnet toward the other subnet.
- Permit statements allow other IP traffic sourced from the respective department subnet.
- The configuration does not establish a least-privilege policy for every VLAN.
- VLAN 99 and its router gateway exist, but switch management addressing and SSH access were not documented as configured.
- Port security, IDS/IPS, network monitoring and Internet edge controls are not claimed as implemented.

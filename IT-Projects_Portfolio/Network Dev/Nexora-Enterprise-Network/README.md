# Nexora Technologies — Enterprise Network Design

Cisco Packet Tracer portfolio project demonstrating a segmented enterprise LAN with VLANs, router-on-a-stick inter-VLAN routing, centralized DHCP, internal DNS, and extended ACLs.

## Project status
**Functional testing reported: 12/12 passed.** The 12 results were supplied by the project owner. Supporting screenshots and CLI outputs should be added to the `Screenshots/` folder to make the evidence independently reviewable.

## Objectives
- Segment five departments and shared services using VLANs.
- Route between VLANs using 802.1Q router subinterfaces.
- Provide centralized DHCP allocation and DHCP relay.
- Resolve internal names through DNS.
- Restrict direct IP traffic between HR and Finance using extended ACLs.
- Verify connectivity and document the implementation.

## Lab inventory
- 1 × Cisco 2911 router (R1)
- 2 × Cisco 2960 switches (SW1 and SW2)
- 1 × Server-PT (SRV01)
- 5 × PC-PT workstations

## VLAN and IPv4 plan

| VLAN | Purpose | Network | Mask | Gateway |
|---:|---|---|---|---|
| 10 | IT | 192.168.10.0/27 | 255.255.255.224 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/27 | 255.255.255.224 | 192.168.20.1 |
| 30 | Finance | 192.168.30.0/27 | 255.255.255.224 | 192.168.30.1 |
| 40 | Operations | 192.168.40.0/27 | 255.255.255.224 | 192.168.40.1 |
| 50 | Management | 192.168.50.0/28 | 255.255.255.240 | 192.168.50.1 |
| 60 | Servers | 192.168.60.0/28 | 255.255.255.240 | 192.168.60.1 |
| 99 | Network Management | 192.168.99.0/28 | 255.255.255.240 | 192.168.99.1 |

SRV01 static configuration: `192.168.60.2/28`, gateway `192.168.60.1`, DNS `192.168.60.2`.

## Services
### DHCP
Five DHCP scopes are hosted on SRV01:
- IT_POOL: start 192.168.10.10/27; gateway 192.168.10.1; DNS 192.168.60.2; maximum 20 clients.
- HR_POOL: start 192.168.20.10/27; gateway 192.168.20.1; DNS 192.168.60.2; maximum 20 clients.
- FINANCE_POOL: start 192.168.30.10/27; gateway 192.168.30.1; DNS 192.168.60.2; maximum 20 clients.
- OPERATIONS_POOL: start 192.168.40.10/27; gateway 192.168.40.1; DNS 192.168.60.2; maximum 20 clients.
- MANAGEMENT_POOL: start 192.168.50.5/28; gateway 192.168.50.1; DNS 192.168.60.2; maximum 10 clients.

DHCP relay address `192.168.60.2` is configured on R1 subinterfaces for VLANs 10, 20, 30, 40 and 50.

### DNS
- `server.nexora.local` → `192.168.60.2`
- `intranet.nexora.local` → `192.168.60.2`

Both A records point to SRV01 in this simulation.

## Security
- `HR_RESTRICTIONS` is applied inbound on R1 G0/0.20. It denies IP traffic from 192.168.20.0/27 to 192.168.30.0/27, then permits other IP traffic sourced from HR.
- `FINANCE_RESTRICTIONS` is applied inbound on R1 G0/0.30. It denies IP traffic from 192.168.30.0/27 to 192.168.20.0/27, then permits other IP traffic sourced from Finance.

These are stateless ACL rules, not stateful firewall inspection. They do not create a full least-privilege policy across every VLAN.

## Reported functional tests
1. IT receives an automatic IP address — PASS
2. HR receives an automatic IP address — PASS
3. Finance receives an automatic IP address — PASS
4. Operations receives an automatic IP address — PASS
5. Management receives an automatic IP address — PASS
6. Departmental PCs reach their gateways — PASS
7. PCs resolve internal DNS names — PASS
8. HR cannot initiate communication with Finance — PASS
9. Finance cannot initiate communication with HR — PASS
10. IT can communicate with Finance — PASS
11. HR can access the internal server — PASS
12. Finance can access the internal server — PASS

## Repository contents
- `Documentation/` — design, addressing, services and security notes.
- `Testing/` — functional test matrix and verification command list.
- `Screenshots/` — add genuine Packet Tracer screenshots and CLI evidence.
- `Packet-Tracer/` — add the saved Cisco Packet Tracer `.pkt` file.

## Supplementary audit items
The following evidence or enhancements are not claimed as completed:
- Capture `show vlan brief` and `show interfaces trunk` from both switches.
- Capture `show ip interface brief`, `show ip route` and `show access-lists` from R1.
- Capture the inbound ACL bindings on G0/0.20 and G0/0.30.
- Capture DHCP pool settings and DNS records on SRV01.
- Verify startup configuration persistence after a controlled restart.
- VLAN 99 exists, but switch management IP addressing and SSH management access were not documented as configured.
- Internet connectivity, port security, redundancy and network monitoring are not claimed as implemented.

## Suggested portfolio description
Designed and simulated a multi-department enterprise LAN in Cisco Packet Tracer, implementing VLAN segmentation, router-on-a-stick inter-VLAN routing, centralized DHCP/DNS services, and extended ACLs to enforce HR/Finance access restrictions.

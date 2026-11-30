# Final Functional Test Report

**Project:** Nexora Technologies Enterprise Network  
**Reported outcome:** 12 passed / 12 tests (100%)  
**Evidence status:** Test outcomes were reported by the project owner. Add screenshots or CLI output to this folder so reviewers can independently inspect the evidence.

| ID | Test | Expected result | Reported result |
|---:|---|---|---|
| T01 | IT receives automatic IP address | Address from VLAN 10 scope | PASS |
| T02 | HR receives automatic IP address | Address from VLAN 20 scope | PASS |
| T03 | Finance receives automatic IP address | Address from VLAN 30 scope | PASS |
| T04 | Operations receives automatic IP address | Address from VLAN 40 scope | PASS |
| T05 | Management receives automatic IP address | Address from VLAN 50 scope | PASS |
| T06 | Departmental PCs reach their gateways | Successful gateway pings | PASS |
| T07 | PCs resolve internal DNS names | Internal A records resolve | PASS |
| T08 | HR cannot initiate communication with Finance | Traffic denied by ACL | PASS |
| T09 | Finance cannot initiate communication with HR | Traffic denied by ACL | PASS |
| T10 | IT can communicate with Finance | Traffic permitted | PASS |
| T11 | HR can access the internal server | Traffic permitted | PASS |
| T12 | Finance can access the internal server | Traffic permitted | PASS |

## Supplementary audit checklist
These items remain to be captured or separately verified:
- [ ] Capture `show vlan brief` and `show interfaces trunk` from SW1 and SW2.
- [ ] Capture `show ip interface brief`, `show ip route` and `show access-lists` from R1.
- [ ] Capture `show ip interface g0/0.20` and `show ip interface g0/0.30` to show ACL bindings.
- [ ] Capture DHCP pool settings on SRV01.
- [ ] Capture DNS service and both A records on SRV01.
- [ ] Verify startup configuration persistence after a controlled restart.
- [ ] If desired, implement and test switch management access via VLAN 99 and SSH.
- [ ] If desired, add port security and network monitoring as future enhancements.

A failed ping alone is not proof that an ACL denied traffic. Correlate the test with ACL match counters and verify that the destination is otherwise reachable.

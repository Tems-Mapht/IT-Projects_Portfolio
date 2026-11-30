# Network Design

## Purpose
Design a small enterprise LAN for Nexora Technologies with five departments and a shared server network.

## Logical architecture
R1 (Cisco 2911) connects to SW1 over an 802.1Q trunk. SW1 connects to SW2 over an 802.1Q trunk. Departmental workstations connect to access ports. SRV01 is attached to SW1 in VLAN 60.

## VLANs
| VLAN | Name | Network | Gateway |
|---:|---|---|---|
| 10 | IT | 192.168.10.0/27 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/27 | 192.168.20.1 |
| 30 | Finance | 192.168.30.0/27 | 192.168.30.1 |
| 40 | Operations | 192.168.40.0/27 | 192.168.40.1 |
| 50 | Management | 192.168.50.0/28 | 192.168.50.1 |
| 60 | Servers | 192.168.60.0/28 | 192.168.60.1 |
| 99 | Network Management | 192.168.99.0/28 | 192.168.99.1 |

## Switch port map (captured during configuration)
### SW1
| Port | Connected device | Mode / VLAN |
|---|---|---|
| Fa0/2 | SW2 | Trunk |
| Gi0/1 | R1 | Trunk |
| Fa0/4 | PC-IT | Access VLAN 10 |
| Fa0/5 | PC-HR | Access VLAN 20 |
| Fa0/6 | PC-FIN | Access VLAN 30 |
| Fa0/3 | SRV01 | Access VLAN 60 |

### SW2
| Port | Connected device | Mode / VLAN |
|---|---|---|
| Fa0/1 | SW1 | Trunk |
| Fa0/2 | PC-OPS | Access VLAN 40 |
| Fa0/3 | PC-MGMT | Access VLAN 50 |

Confirm these mappings against the final Packet Tracer file before using this document as a rebuild guide.

## Routing
Router-on-a-stick is configured on R1 GigabitEthernet0/0. Each VLAN has a subinterface using `encapsulation dot1Q <vlan-id>` and the gateway address shown in the VLAN table. The physical interface is enabled using `no shutdown`.

## Design limitations
This is a compact simulation with one router, two switches, one server and one workstation per department. It does not demonstrate high availability, redundant links, production-grade firewalling, wireless access or Internet edge security.
<img width="921" height="801" alt="Topology" src="https://github.com/user-attachments/assets/44e659ff-7135-4532-bc16-c406c2a43431" />

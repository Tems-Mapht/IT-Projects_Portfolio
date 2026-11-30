# Network Services

## DHCP
DHCP runs on SRV01 at `192.168.60.2/28`. Five scopes serve VLANs 10, 20, 30, 40 and 50. See [IP Addressing Plan](IP-Addressing-Plan.md) for each scope's start address, mask, gateway, DNS option and maximum client count.

DHCP relay is configured on R1 subinterfaces G0/0.10, .20, .30, .40 and .50:
```text
ip helper-address 192.168.60.2
```

## DNS
DNS service is hosted on SRV01. Configured A records:
| Name | Address |
|---|---|
| server.nexora.local | 192.168.60.2 |
| intranet.nexora.local | 192.168.60.2 |

Both names resolve to the same server address. No separate web application or distinct intranet host was documented.

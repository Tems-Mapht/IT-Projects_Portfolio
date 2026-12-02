# Network Traffic Analysis

**Project type:** Personal project  
**Focus:** Network monitoring, packet analysis and troubleshooting

## Overview
This personal project explores how common network protocols behave by analysing traffic captured from a Windows workstation connected to Wi-Fi. Wireshark and Npcap were used to inspect DNS, TCP, UDP and ICMP traffic. Windows command-line tools were used to generate and validate selected network activity.

The project is a self-directed practical exercise, not a school assignment.

## Objectives
- Install Wireshark and Npcap and identify the active capture interface.
- Use display filters to isolate protocol traffic.
- Inspect DNS queries and responses.
- Identify the TCP three-way handshake.
- Examine UDP traffic, including multicast name and service discovery.
- Generate ICMP Echo requests and inspect replies.
- Interpret packet metadata and document troubleshooting observations.

## Tools
- Wireshark
- Npcap
- Windows Command Prompt
- `ipconfig`, `nslookup` and `ping`

## Protocols investigated

| Protocol | Practical activity | Key observation |
|---|---|---|
| DNS | Queried `google.com` using `nslookup google.com 1.1.1.1` and filtered DNS packets | Observed an A query, an A response and an AAAA query |
| TCP | Applied the `tcp` display filter | Identified SYN, SYN-ACK and ACK packets for a connection to destination port 443 |
| UDP | Applied the `udp` display filter | Observed mDNS, LLMNR, NBNS, DNS and other UDP traffic |
| ICMP | Ran `ping -n 4 1.1.1.1` and filtered ICMP packets | Observed four Echo requests and four Echo replies, with 0% packet loss |

## Key findings
- The workstation's observed IPv4 address was `10.1.0.64`.
- Cloudflare's DNS resolver, `1.1.1.1`, successfully resolved `google.com`; one observed A-record response returned `142.250.202.238`.
- A TCP three-way handshake was visible between `10.1.0.64` and `185.201.2.21`, using client port `49725` and server port `443`.
- UDP traffic included mDNS to IPv6 multicast address `ff02::fb` on port `5353`, as well as LLMNR and NBNS traffic.
- The controlled ICMP test sent four packets and received four replies. Reported round-trip times were 7 ms minimum, 24 ms maximum and 15 ms average.

## Repository contents
- [Technical report](REPORT.md)
- [Evidence folder guide](evidence/README.md)

## Evidence and reproducibility
Screenshots were taken during the exercises and used to interpret the visible packet information. The screenshots are not raw packet captures. Separate `.pcapng` files have not yet been added to this repository. Add the original capture files if they are available and safe to share.

## Skills demonstrated
- Wireshark packet inspection and display filtering
- DNS troubleshooting and name resolution
- TCP connection analysis
- UDP and multicast traffic identification
- ICMP connectivity testing
- Windows network diagnostic commands
- Technical documentation

## Scope and limitations
This project analyses traffic visible from one Wi-Fi-connected workstation. It does not claim to be a full network security assessment, penetration test or enterprise-wide monitoring exercise. Some traffic was identified from packet-list information only; application-level identification should not be assumed where the capture did not establish it conclusively.

All packet inspection should be performed only on devices and networks where permission has been granted.

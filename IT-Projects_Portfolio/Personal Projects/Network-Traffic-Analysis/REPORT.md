# Network Traffic Analysis
## Personal Project Report

**Project type:** Personal project  
**Platform:** Windows workstation  
**Capture interface:** Wi-Fi  
**Tools:** Wireshark, Npcap and Windows Command Prompt  
**Date documented:** 2 December 2026

---

## 1. Project overview

This personal project explores network communication through practical packet analysis. Wireshark was used to inspect traffic visible on a Windows workstation connected to a Wi-Fi network. The investigation focused on Domain Name System (DNS), Transmission Control Protocol (TCP), User Datagram Protocol (UDP) and Internet Control Message Protocol (ICMP).

Windows command-line utilities were used to generate selected network activity and check connectivity. The purpose was to understand protocol behaviour, recognise packet patterns and practise basic network troubleshooting.

This was undertaken as a self-directed personal project, not as an academic assignment.

## 2. Objectives

The project objectives were to:

1. Install Wireshark and Npcap.
2. Identify the active Wi-Fi capture interface.
3. Apply display filters to isolate protocol traffic.
4. Inspect DNS queries and responses.
5. Identify a TCP three-way handshake.
6. Examine UDP and local network discovery traffic.
7. Generate ICMP traffic and evaluate connectivity.
8. Interpret packet fields and document observations.

## 3. Tools and environment

| Tool | Use |
|---|---|
| Wireshark | Inspect packet-level network traffic |
| Npcap | Provide packet capture support on Windows |
| Windows Command Prompt | Run network diagnostic commands |
| `ipconfig` | Flush the local DNS resolver cache |
| `nslookup` | Query a DNS resolver |
| `ping` | Test IP connectivity using ICMP |

The Wi-Fi capture showed the workstation using IPv4 address `10.1.0.64`. Cloudflare's public DNS resolver `1.1.1.1` was specified for the DNS lookup and ping exercises.

## 4. Method

Wireshark was opened and the active Wi-Fi interface was selected. Display filters were used to focus on the protocols under investigation:

| Protocol | Display filter |
|---|---|
| DNS | `dns` |
| DNS query name | `dns.qry.name contains "google.com"` |
| TCP | `tcp` |
| UDP | `udp` |
| ICMP | `icmp` |

The following commands generated or supported the tests:

```cmd
ipconfig /flushdns
nslookup google.com 1.1.1.1
ping -n 4 1.1.1.1
```

The DNS cache flush required an elevated Command Prompt. The lookup and ping commands were then executed while Wireshark was capturing.

## 5. DNS analysis

### 5.1 Purpose

DNS translates domain names into IP addresses so that applications can locate network services.

### 5.2 Test and observations

The DNS resolver cache was flushed with `ipconfig /flushdns`. The command completed successfully. The command `nslookup google.com 1.1.1.1` queried Cloudflare's resolver.

The filtered Wireshark view showed:

| Packet | Source | Destination | Observation |
|---|---|---|---|
| 667 | 10.1.0.64 | 1.1.1.1 | A query for `google.com` |
| 668 | 1.1.1.1 | 10.1.0.64 | A response containing `142.250.202.238` |
| 669 | 10.1.0.64 | 1.1.1.1 | AAAA query for `google.com` |

The command-line output also displayed an IPv6 address, `2a00:1450:4018:810::200e`, during one lookup. A later lookup briefly timed out before returning an IPv4 address. The captured packet list confirmed a successful A query and response.

### 5.3 Interpretation

The workstation sent a DNS request to `1.1.1.1`, and the resolver returned an IPv4 address for `google.com`. The A query requests an IPv4 address, while the AAAA query requests IPv6 address information. This exercise demonstrated DNS name resolution and how a query and response can be correlated in Wireshark.

## 6. TCP analysis

### 6.1 Purpose

TCP is a connection-oriented transport protocol. Before application data is exchanged, a TCP connection is normally established through a three-way handshake.

### 6.2 Observations

The TCP-filtered packet list showed the following handshake between the workstation and a remote host:

| Packet | Source | Destination | Flags |
|---|---|---|---|
| 9239 | 10.1.0.64 | 185.201.2.21 | SYN |
| 9245 | 185.201.2.21 | 10.1.0.64 | SYN, ACK |
| 9246 | 10.1.0.64 | 185.201.2.21 | ACK |

The observed client port was `49725`, and the server destination port was `443`.

A later packet with FIN, ACK flags was also visible, indicating that the client initiated an orderly connection shutdown.

### 6.3 Interpretation

The SYN packet initiated the connection. The server replied with SYN-ACK, acknowledging the request and indicating readiness. The client then sent ACK, completing the handshake. Destination port 443 is commonly used for HTTPS. The packet sequence demonstrated TCP connection establishment and the beginning of connection termination.

## 7. UDP analysis

### 7.1 Purpose

UDP is a connectionless transport protocol. It does not establish a connection using a TCP-style handshake and does not guarantee delivery or ordering.

### 7.2 Observations

The UDP-filtered packet list included several kinds of traffic:

| Traffic | Observed detail | General purpose |
|---|---|---|
| mDNS | UDP port 5353; IPv6 multicast destination `ff02::fb` | Local service and device discovery |
| LLMNR | Multicast address `224.0.0.252` | Local hostname resolution |
| NBNS | Broadcast traffic involving `10.1.0.255` | NetBIOS name service |
| DNS | Traffic to and from `1.1.1.1` | Domain name resolution |
| UDP port 443 | Traffic involving `40.104.14.210` | UDP application traffic; application not conclusively identified from the screenshot |

One inspected packet, frame 13422, was identified as an mDNS query. It used source and destination UDP port 5353 and was sent to IPv6 multicast address `ff02::fb`. The packet length was 95 bytes.

### 7.3 Interpretation

The capture showed UDP supporting local network discovery and name-resolution traffic. mDNS uses multicast to help devices discover services on a local network. LLMNR and NBNS were also visible. Although UDP traffic involving port 443 appeared, the available screenshot alone did not conclusively establish that this specific traffic was QUIC, so no definitive application identification is made.

## 8. ICMP analysis

### 8.1 Purpose

ICMP provides network-layer diagnostic and error messages. The ping utility uses ICMP Echo Request and Echo Reply messages to test whether a destination is reachable and to measure round-trip time.

### 8.2 Initial observation

The first ICMP view showed Echo Requests from `10.1.0.21` to the workstation at `10.1.0.64`. Wireshark marked these displayed requests as having no matching response in the captured view. This observation was kept separate from the controlled test below.

### 8.3 Controlled ping test

The command `ping -n 4 1.1.1.1` sent four Echo Requests to `1.1.1.1`. Wireshark showed four request and reply pairs:

| Request packet | Reply packet | Direction |
|---|---|---|
| 737 | 742 | 10.1.0.64 to 1.1.1.1 and back |
| 872 | 873 | 10.1.0.64 to 1.1.1.1 and back |
| 947 | 948 | 10.1.0.64 to 1.1.1.1 and back |
| 968 | 969 | 10.1.0.64 to 1.1.1.1 and back |

The command-line results were:

| Measurement | Result |
|---|---:|
| Packets sent | 4 |
| Packets received | 4 |
| Packets lost | 0 |
| Packet loss | 0% |
| Minimum round-trip time | 7 ms |
| Maximum round-trip time | 24 ms |
| Average round-trip time | 15 ms |
| Reply TTL | 56 |

### 8.4 Interpretation

All four Echo Requests received replies. The test therefore recorded 0% packet loss, with an average round-trip time of 15 ms. This demonstrated successful IP connectivity to the test destination at the time of testing.

## 9. Protocol comparison

| Protocol | Main role | Evidence observed |
|---|---|---|
| DNS | Resolves domain names | A and AAAA queries and a DNS response |
| TCP | Reliable, connection-oriented transport | SYN, SYN-ACK and ACK handshake |
| UDP | Connectionless transport | mDNS, LLMNR, NBNS and DNS-related traffic |
| ICMP | Diagnostics and error reporting | Echo Requests and Echo Replies |

The protocols serve different purposes. DNS supports name resolution; TCP establishes reliable transport connections; UDP provides connectionless datagram delivery; and ICMP supports network diagnostics.

## 10. Challenges and troubleshooting

### Npcap installation
Npcap was required for packet capture on Windows. The optional USBPcap component was not needed because the exercise focused on network traffic rather than USB communication.

### Administrator permissions
The first attempt to run `ipconfig /flushdns` returned an elevation error. Command Prompt was reopened as Administrator, after which the DNS cache was successfully flushed.

### DNS filter initially showed no packets
The specific Google DNS filter initially returned no displayed packets because no matching packet was present in the captured traffic at that point. A new lookup was generated while capturing, and the relevant query and response became visible.

### DNS timeout
One DNS lookup briefly timed out. A subsequent lookup returned an address. The successful packet exchange was used for the DNS analysis.

### ICMP requests without visible replies
Some incoming Echo Requests from another local device had no matching replies in the displayed capture. A separate controlled ping test to `1.1.1.1` was used to verify connectivity and showed successful request/reply pairs.

## 11. Security and privacy considerations

Packet captures can reveal IP addresses, domain lookups, device names and other network metadata. Captures should only be collected on networks where permission has been granted. Files should be reviewed before sharing publicly, and sensitive information should be removed or redacted where appropriate.

Local discovery protocols such as mDNS, LLMNR and NBNS may reveal information about devices and services on a local network. Their use should be assessed against the requirements and security policies of the network.

## 12. Skills practised

- Installing and configuring Wireshark and Npcap
- Selecting a network interface for packet capture
- Applying Wireshark display filters
- Inspecting DNS queries and responses
- Recognising TCP handshake flags
- Identifying UDP multicast and name-discovery traffic
- Running DNS and ICMP troubleshooting commands
- Interpreting packet metadata and connectivity statistics
- Documenting technical findings and limitations

## 13. Conclusion

This personal project provided practical experience in analysing network traffic with Wireshark. The DNS exercise demonstrated domain name resolution through Cloudflare's resolver. The TCP exercise identified a three-way handshake and a subsequent connection-termination indication. The UDP exercise revealed local discovery and name-resolution traffic. The ICMP exercise verified connectivity to `1.1.1.1`, with four successful replies and no packet loss.

The project strengthened practical understanding of common network protocols and demonstrated how packet analysis and command-line utilities can support network troubleshooting.

## 14. Evidence and limitations

Screenshots were taken during the exercises and used to analyse the packet information visible in Wireshark and Command Prompt. These screenshots are visual evidence, not raw packet capture files. Separate `.pcapng` files were not confirmed as saved during the exercises and are therefore not represented as included deliverables.

The observations represent traffic visible from one workstation during the captured sessions. They do not constitute a full network security assessment or an enterprise-wide network audit.

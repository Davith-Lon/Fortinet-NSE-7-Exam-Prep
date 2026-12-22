# Abbreviations

> Copy of the [live version](https://claude.ai/artifact/97n851DVjB46eh3cYuQyyr), taken 2026-12-22. Edit the live version, not this file. The link opens only for people with access to it.

220 abbreviations from the three study guides, in A to Z order. The topic number is the block in the [study plan](study-plan.md).

## List

| Abbreviation | Stands for | What it means | Topic | Guide page |
| --- | --- | --- | --- | --- |
| ABR | Area border router | OSPF router with interfaces in the backbone (area 0) and at least one other area. It passes route summaries between them. | 1 OSPF | Enterprise Firewall p127 |
| ACL | Access control list | Rules checked very early that drop unwanted packets, done in the network processor where supported. | 13 Security and hardware | Enterprise Firewall p290 |
| ADOM | Administrative domain | A separate workspace in FortiManager or FortiAnalyzer that groups devices and their policies. | 10 FortiManager | Enterprise Firewall p26 |
| ADVPN | Auto-discovery VPN | Lets spokes build direct tunnels (shortcuts) to each other when needed, instead of always going through the hub. | 9 ADVPN | SD-WAN Enterprise p188 |
| AES | Advanced Encryption Standard | The common modern encryption algorithm for VPNs and TLS. | 3 IPsec | Enterprise Firewall p196 |
| ANN | Artificial neural network | A machine learning method, used to judge files as malicious or clean. | 13 Security and hardware | Enterprise Firewall p264 |
| API | Application programming interface | A way for scripts and other software to control a system. | 10 FortiManager | Enterprise Firewall p39 |
| APT | Advanced persistent threat | A skilled attacker who stays hidden in a network for a long time. | 13 Security and hardware | Enterprise Firewall p8 |
| ARP | Address Resolution Protocol | Finds the MAC address that belongs to an IP address. | General networking | Enterprise Firewall p59 |
| AS | Autonomous system | A network under one administration. OSPF runs inside an AS, and BGP connects ASes using AS numbers. | 2 BGP | Enterprise Firewall p138 |
| ASBR | Autonomous system boundary router | OSPF router that brings in routes from outside OSPF, such as static, BGP or RIP routes. | 1 OSPF | Enterprise Firewall p127 |
| ASIC | Application-specific integrated circuit | A chip built for one job. Fortinet's are the NP, CP and SP. | 13 Security and hardware | Enterprise Firewall p282 |
| ATM | Asynchronous Transfer Mode | Old provider WAN technology. | General networking | SD-WAN Core p10 |
| BDR | Backup designated router | Standby for the DR. It takes over if the DR fails. | 1 OSPF | Enterprise Firewall p323 |
| BFD | Bidirectional Forwarding Detection | Fast hello messages between neighbors that spot a dead path much sooner than routing protocol timers do. | 2 BGP | Enterprise Firewall p148 |
| BGP | Border Gateway Protocol | Routing protocol between autonomous systems, also used over SD-WAN and ADVPN overlays. | 2 BGP | Enterprise Firewall p138 |
| CA | Certificate authority | Issues and signs certificates so others can trust them. | 13 Security and hardware | Enterprise Firewall p204 |
| CASB | Cloud access security broker | Controls what users may do in cloud applications. | 13 Security and hardware | Enterprise Firewall p39 |
| CBC | Cipher block chaining | A way of running AES that needs a separate integrity check (HMAC). | 3 IPsec | Enterprise Firewall p196 |
| CLI | Command-line interface | Managing a device by typing commands. | General networking | Enterprise Firewall p26 |
| CNF | Cloud-native firewall | FortiGate CNF is a firewall that Fortinet runs for you as a cloud service. | 13 Security and hardware | Enterprise Firewall p14 |
| CP | Content processor | Chip that helps the CPU with inspection work, such as IPS pattern matching and SSL. | 13 Security and hardware | Enterprise Firewall p282 |
| CPE | Customer premises equipment | The provider's or customer's device installed at the customer site. | 7-8 Overlay design | SD-WAN Enterprise p155 |
| CPU | Central processing unit | The main processor. On a FortiGate it does what the NP and CP cannot. | General networking | Enterprise Firewall p12 |
| CSR | Certificate signing request | What a device sends to a CA to get a signed certificate. | 13 Security and hardware | Enterprise Firewall p205 |
| CSV | Comma-separated values | Plain text table file. FortiManager uses it to import devices and metadata variables. | 10 FortiManager | SD-WAN Enterprise p29 |
| DCFW | Data center firewall | Fortinet's role name for a firewall in front of servers. High throughput, often with IPS. | 13 Security and hardware | Enterprise Firewall p17 |
| DD | Database description | OSPF packet that lists what is in a router's link state database, so a neighbor can see what it is missing. Many books write DBD. | 1 OSPF | Enterprise Firewall p324 |
| DEFW | Distributed enterprise firewall | Fortinet's role name for the firewall at a small branch. | 13 Security and hardware | Enterprise Firewall p16 |
| DES | Data Encryption Standard | Old, weak encryption. 3DES applies it three times. Avoid both. | 3 IPsec | Enterprise Firewall p196 |
| DF | Don't fragment | Flag in the IP header that forbids splitting the packet. Path MTU discovery relies on it. | 3 IPsec | Enterprise Firewall p207 |
| DH | Diffie-Hellman | Method that lets two peers agree on a shared key over an open network. The group number sets the strength. | 3 IPsec | Enterprise Firewall p197 |
| DHCP | Dynamic Host Configuration Protocol | Hands out IP addresses and settings automatically. ZTP depends on it. | 11 ZTP and VDOMs | SD-WAN Enterprise p58 |
| DIA | Direct internet access | A branch sends internet traffic straight out of its own link instead of through the hub. | 4 SD-WAN setup | SD-WAN Core p11 |
| DLP | Data loss prevention | Detects and stops sensitive data from leaving the network. | 13 Security and hardware | Enterprise Firewall p293 |
| DNS | Domain Name System | Turns names into IP addresses. | General networking | Enterprise Firewall p10 |
| DoS / DDoS | Denial of service / distributed denial of service | Flooding a target so it stops working. Distributed means from many sources at once. | 13 Security and hardware | Enterprise Firewall p10 |
| DPD | Dead peer detection | Checks whether the IPsec peer still answers, so dead tunnels are taken down. | 3 IPsec | Enterprise Firewall p198 |
| DR | Designated router | Router elected on a shared network segment. The others sync with it instead of with each other. | 1 OSPF | Enterprise Firewall p323 |
| DROther | Designated router other | A router on a shared segment that is neither the DR nor the BDR. | 1 OSPF | Enterprise Firewall p132 |
| DSL | Digital subscriber line | Internet over telephone lines. | General networking | SD-WAN Core p10 |
| DVLAN | Double VLAN | Two VLAN tags on one frame (802.1ad or 802.1Q), which NP7 and SP5 can handle in hardware. | 13 Security and hardware | Enterprise Firewall p299 |
| DVMDB | Device manager database | FortiManager's record of its devices. Jinja scripts can read values from it, such as DVMDB.name. | 10 FortiManager | SD-WAN Enterprise p30 |
| EAP | Extensible Authentication Protocol | Framework for authenticating users. IKEv2 uses it for user logins. | 3 IPsec | Enterprise Firewall p196 |
| EBGP | External BGP | A BGP session between routers in different autonomous systems. Also written eBGP. | 2 BGP | Enterprise Firewall p334 |
| ECMP | Equal-cost multi-path | Using several equally good routes to the same destination at the same time. | 2 BGP | Enterprise Firewall p143 |
| ECP | Elliptic curve groups modulo a prime | Diffie-Hellman groups based on elliptic curves. Similar strength to MODP with much shorter keys. | 3 IPsec | Enterprise Firewall p197 |
| EGP | Exterior gateway protocol | Any routing protocol that works between autonomous systems. BGP4 is the one in use today. | 2 BGP | Enterprise Firewall p334 |
| EMS | Endpoint Management Server | FortiClient EMS manages FortiClient on users' computers and reports to the Security Fabric. | 12 HA and Fabric | Enterprise Firewall p275 |
| ESP | Encapsulating Security Payload | The IPsec protocol that carries the encrypted traffic. IP protocol 50, or UDP 4500 with NAT-T. | 3 IPsec | SD-WAN Enterprise p97 |
| FAZ | FortiAnalyzer | Common short form for Fortinet's logging and reporting product. | 10 FortiManager | Not in the guides |
| FCoE | Fibre Channel over Ethernet | Storage traffic carried on Ethernet. | General networking | Enterprise Firewall p59 |
| FCS | Frame check sequence | Check value at the end of an Ethernet frame that reveals damage. | General networking | Enterprise Firewall p59 |
| FDN | FortiGuard Distribution Network | Fortinet's servers that deliver updates and answer rating queries. | 10 FortiManager | Not in the guides |
| FDS | FortiGuard Distribution Server | One server that delivers FortiGuard updates. FortiManager can act as a local one. | 10 FortiManager | Enterprise Firewall p74 |
| FEC | Forward error correction | Sends extra repair packets so the far end can rebuild lost ones. Costs bandwidth, helps on lossy links. | 3 IPsec | Enterprise Firewall p203 |
| FGCP | FortiGate Clustering Protocol | The standard HA method: FortiGates form one cluster with a primary, and sync configuration and sessions. | 12 HA and Fabric | Enterprise Firewall p90 |
| FGFM | FortiGate to FortiManager protocol | The management tunnel between a FortiGate and FortiManager, on TCP 541. | 10 FortiManager | Enterprise Firewall p44 |
| FGSP | FortiGate Session Life Support Protocol | Shares sessions between separate FortiGates or clusters. An external device does the load balancing and failover. | 12 HA and Fabric | Enterprise Firewall p107 |
| FGT | FortiGate | Common short form in host names and output. | 10 FortiManager | Enterprise Firewall p65 |
| FIB | Forwarding information base | The final table the FortiGate uses to forward packets, built from the best routes in the RIB. | 6 SD-WAN routing | SD-WAN Core p103 |
| FMG | FortiManager | Common short form for Fortinet's central management product. | 10 FortiManager | Not in the guides |
| FQDN | Fully qualified domain name | A complete host name, such as www.example.com. | General networking | Enterprise Firewall p381 |
| FSSO | Fortinet Single Sign-On | Learns who is logged in, for example from Active Directory, so policies can use user names. | 12 HA and Fabric | Enterprise Firewall p258 |
| FTP / FTPS | File Transfer Protocol / FTP Secure | Transfers files. FTPS adds TLS encryption. | General networking | Enterprise Firewall p109 |
| FWaaS | Firewall as a service | Firewall delivered from the cloud instead of a box on site. | 13 Security and hardware | Enterprise Firewall p10 |
| GCM | Galois/Counter Mode | A way of running AES that encrypts and checks integrity in one step. | 3 IPsec | Enterprise Firewall p196 |
| GRE | Generic Routing Encapsulation | Simple tunnel protocol with no encryption of its own. | 3 IPsec | Enterprise Firewall p209 |
| GUI | Graphical user interface | Managing a device through windows and menus, here the web page. | General networking | Enterprise Firewall p34 |
| HA | High availability | Using two or more devices so service continues if one fails. | 12 HA and Fabric | Enterprise Firewall p83 |
| HC | Health check | Short label used in example names. The CLI term is config health-check, which the GUI calls a performance SLA. | 4 SD-WAN setup | SD-WAN Core p38 |
| HMAC | Hash-based message authentication code | A keyed hash that proves a packet was not changed and came from the right peer. | 3 IPsec | Enterprise Firewall p196 |
| HPE | Host protection engine | Limits packets heading for the CPU, so a flood cannot overload the FortiGate. | 13 Security and hardware | Enterprise Firewall p290 |
| HTTP / HTTPS | Hypertext Transfer Protocol / HTTP Secure | The protocol of the web. HTTPS adds TLS encryption. | General networking | Enterprise Firewall p64 |
| IBGP | Internal BGP | A BGP session between routers in the same autonomous system. Also written iBGP. | 2 BGP | Enterprise Firewall p334 |
| ICAP | Internet Content Adaptation Protocol | Sends web content to another server for scanning or changing. | 13 Security and hardware | Enterprise Firewall p39 |
| ICMP | Internet Control Message Protocol | Used by ping and for error messages such as "fragmentation needed". | General networking | SD-WAN Enterprise p177 |
| IdP | Identity provider | The system that checks the login in SAML. The root FortiGate can be one. | 12 HA and Fabric | Enterprise Firewall p267 |
| IEEE | Institute of Electrical and Electronics Engineers | Writes the 802 standards, such as 802.1Q for VLANs. | General networking | Enterprise Firewall p57 |
| IETF | Internet Engineering Task Force | Writes the RFCs. | General networking | Enterprise Firewall p162 |
| IGP | Interior gateway protocol | Any routing protocol used inside one autonomous system, such as OSPF or RIP. | 2 BGP | Enterprise Firewall p336 |
| IKE | Internet Key Exchange | Protocol that sets up IPsec: authenticates the peers and agrees keys. Versions 1 and 2, on UDP 500 or 4500. | 3 IPsec | Enterprise Firewall p196 |
| IoC | Indicator of compromise | Evidence that a device may be infected or breached. | 12 HA and Fabric | Enterprise Firewall p275 |
| IP | Internet Protocol | Addresses and delivers packets. Versions 4 and 6. | General networking | Enterprise Firewall p59 |
| IPIP | IP-in-IP | Tunnel that puts one IP packet inside another, with no encryption. | 3 IPsec | SD-WAN Enterprise p168 |
| IPS | Intrusion prevention system | Looks for known attacks in traffic and blocks them. | 13 Security and hardware | Enterprise Firewall p19 |
| IPSA | IPS acceleration | Moves IPS pattern matching from the CPU to the CP chip. | 13 Security and hardware | Enterprise Firewall p287 |
| IPsec | Internet Protocol Security | The set of standards for encrypted VPN tunnels. | 3 IPsec | Enterprise Firewall p14 |
| IS-IS | Intermediate System to Intermediate System | Link state routing protocol, similar in idea to OSPF. Common in provider networks. | 2 BGP | Enterprise Firewall p141 |
| ISDB | Internet Service Database | FortiGuard's list of IP addresses and ports for well-known services. Used in policies, routes and SD-WAN rules. | 5 SD-WAN rules | SD-WAN Core p8 |
| ISF | Internal switch fabric | The switch chip between the FortiGate's ports and its processors. | 13 Security and hardware | Enterprise Firewall p285 |
| ISFW | Internal segmentation firewall | Fortinet's role name for a firewall between parts of the internal network. | 13 Security and hardware | Enterprise Firewall p17 |
| ISP | Internet service provider | The company that provides the internet link. | General networking | Enterprise Firewall p262 |
| JSON | JavaScript Object Notation | Text format for structured data, used by the FortiManager API. | 10 FortiManager | Enterprise Firewall p39 |
| L2TP | Layer 2 Tunneling Protocol | Tunnel protocol for remote access, normally protected by IPsec. | General networking | Enterprise Firewall p14 |
| LACP | Link Aggregation Control Protocol | Protocol (802.3ad) that negotiates and monitors a LAG. | 11 ZTP and VDOMs | Enterprise Firewall p62 |
| LAG | Link aggregation group | Several physical links bundled into one logical link. | 11 ZTP and VDOMs | SD-WAN Core p57 |
| LAN | Local area network | The network inside one site. | General networking | Enterprise Firewall p10 |
| LBO | Local breakout | Another name for DIA. | 4 SD-WAN setup | SD-WAN Core p11 |
| LDAP | Lightweight Directory Access Protocol | Looks up users and groups in a directory such as Active Directory. | General networking | Enterprise Firewall p39 |
| LISP / EID / RLOC | Locator/ID Separation Protocol / endpoint identifier / routing locator | Splits an address into who a device is (EID) and where it is (RLOC). The guide mentions it only for its 36-byte overhead. | General networking | Enterprise Firewall p209 |
| LLDP | Link Layer Discovery Protocol | Lets neighboring devices announce who they are. | General networking | Enterprise Firewall p59 |
| LSA | Link state advertisement | One piece of OSPF topology information. The type number says what it describes, such as a router's own links (type 1). | 1 OSPF | Enterprise Firewall p311 |
| LSAck | Link state acknowledgment | OSPF packet confirming that an LSA arrived. | 1 OSPF | Enterprise Firewall p321 |
| LSDB | Link state database | The collection of all LSAs a router holds. Every router in an area must hold the same one for that area. | 1 OSPF | Enterprise Firewall p126 |
| LSR | Link state request | OSPF packet asking a neighbor for LSAs that are missing or out of date. | 1 OSPF | Enterprise Firewall p321 |
| LSU | Link state update | OSPF packet that carries the actual LSAs. | 1 OSPF | Enterprise Firewall p311 |
| LTE | Long-Term Evolution | 4G mobile data, often used as a backup WAN link. | 4 SD-WAN setup | SD-WAN Core p10 |
| LTP | Low-touch provisioning | Someone sets a few basics on the new FortiGate on site, then FortiManager does the rest. | 11 ZTP and VDOMs | SD-WAN Enterprise p58 |
| MAC | Media access control | A MAC address is the hardware address of a network interface. | General networking | Enterprise Firewall p59 |
| MACsec | Media Access Control Security | Encryption on a single Ethernet link. | General networking | Enterprise Firewall p59 |
| MCLAG | Multichassis link aggregation | A LAG spread over two switches that act as one, so either switch can fail. | 11 ZTP and VDOMs | Enterprise Firewall p63 |
| MD5 | Message Digest 5 | Old hash algorithm, now considered weak. | 3 IPsec | Enterprise Firewall p196 |
| MED | Multi-exit discriminator | BGP value that suggests to a neighboring AS which entry point to use. Lowest wins. | 2 BGP | Enterprise Firewall p344 |
| MF | More fragments | IP header flag set on every fragment except the last. | 3 IPsec | Enterprise Firewall p207 |
| ML | Machine learning | Software that learns patterns from data, used here for malware detection. | 13 Security and hardware | Enterprise Firewall p10 |
| MODP | Modular exponential | The classic Diffie-Hellman groups based on large prime numbers, such as group 14 (2048-bit). | 3 IPsec | Enterprise Firewall p197 |
| MOS | Mean opinion score | Voice quality score. Higher is better. FortiGate estimates it from latency, jitter, packet loss and codec. | 4 SD-WAN setup | SD-WAN Core p79 |
| MP-BGP | Multiprotocol BGP | BGP extended to carry more than plain IPv4 routes, such as VPNv4 routes. | 2 BGP | SD-WAN Enterprise p168 |
| MPLS | Multiprotocol label switching | Private WAN service from a provider that forwards by labels. | 4 SD-WAN setup | SD-WAN Core p10 |
| MSS | Maximum segment size | The most TCP data allowed in one segment. Lowering it avoids fragmentation inside tunnels. | 3 IPsec | Enterprise Firewall p211 |
| MSSP | Managed security service provider | A company that runs security and SD-WAN for other companies. | 7-8 Overlay design | SD-WAN Enterprise p155 |
| MTU | Maximum transmission unit | The largest packet an interface can send, usually 1500 bytes. A mismatch can stop OSPF neighbors from reaching Full. | 3 IPsec | Enterprise Firewall p207 |
| NAC | Network access control | Decides which devices may join the network. | General networking | SD-WAN Enterprise p154 |
| NAT | Network address translation | Changes the source or destination address of packets. | General networking | Enterprise Firewall p71 |
| NAT-T | NAT traversal | Wraps ESP in UDP 4500 so IPsec works through a NAT device. | 3 IPsec | SD-WAN Enterprise p97 |
| NGFW | Next-generation firewall | Firewall that also understands applications, users and content, not only ports. | 13 Security and hardware | Enterprise Firewall p17 |
| NP | Network processor | Chip that forwards accepted sessions without using the CPU, such as NP6 or NP7. | 13 Security and hardware | Enterprise Firewall p282 |
| NPU | Network processing unit | Another name for the NP. It is the word used in the CLI, such as diagnose npu np7. | 13 Security and hardware | Enterprise Firewall p297 |
| NSSA | Not-so-stubby area | A stub area that is still allowed to have an ASBR, so it can bring in its own external routes. | 1 OSPF | Enterprise Firewall p128 |
| NTP | Network Time Protocol | Keeps clocks in sync. | General networking | SD-WAN Core p103 |
| NVGRE | Network Virtualization using Generic Routing Encapsulation | Carries layer 2 networks in GRE. The guide mentions it only for its 42-byte overhead. | General networking | Enterprise Firewall p209 |
| OaaS | Overlay as a Service | Fortinet service that hosts and runs the SD-WAN hubs for you. You keep and manage your own branch devices. | 7-8 Overlay design | SD-WAN Enterprise p134 |
| OIF | Outgoing interface | The interface a packet leaves through. | 6 SD-WAN routing | SD-WAN Core p183 |
| OSI | Open Systems Interconnection | The seven-layer model of networking. | General networking | Enterprise Firewall p12 |
| OSPF | Open Shortest Path First | Routing protocol used inside one organization. Each router builds a map of the network and works out the lowest-cost paths. | 1 OSPF | Enterprise Firewall p126 |
| PCAP | Packet capture | A recording of network packets to study in a tool such as Wireshark. | 13 Security and hardware | Enterprise Firewall p164 |
| PFS | Perfect forward secrecy | Runs a new Diffie-Hellman exchange for phase 2 keys, so one leaked key does not expose other sessions. | 3 IPsec | Enterprise Firewall p197 |
| PHP | PHP: Hypertext Preprocessor | A web programming language, used in the guide's IPS example. | General networking | Enterprise Firewall p179 |
| PIM | Protocol Independent Multicast | Routing protocol for multicast traffic (one sender, many receivers). | 2 BGP | SD-WAN Enterprise p192 |
| PKI | Public key infrastructure | The whole system of keys, certificates and CAs. | 13 Security and hardware | Enterprise Firewall p39 |
| PMTUD | Path MTU discovery | Finds the largest packet size that fits the whole path without fragmenting. | 3 IPsec | Enterprise Firewall p208 |
| PoP | Point of presence | A provider's local site that users or branches connect to. Also written POP. | 7-8 Overlay design | SD-WAN Core p14 |
| PPP / PPPoE | Point-to-Point Protocol / PPP over Ethernet | Login method on many DSL links. PPPoE adds 8 bytes, so the MTU becomes 1492. | General networking | Enterprise Firewall p86 |
| PSK | Pre-shared key | A shared password that both VPN peers are configured with. | 3 IPsec | SD-WAN Enterprise p194 |
| PTMP | Point-to-multipoint | One interface that serves many peers, as a hub's dial-up tunnel does. | 7-8 Overlay design | SD-WAN Enterprise p99 |
| QinQ | 802.1Q in 802.1Q | A VLAN tag inside another VLAN tag, so a provider can carry a customer's VLANs. The standard is 802.1ad. | 11 ZTP and VDOMs | Enterprise Firewall p59 |
| QoS | Quality of service | Giving some traffic priority or guaranteed bandwidth. | 5 SD-WAN rules | SD-WAN Core p93 |
| RADIUS | Remote Authentication Dial-In User Service | Central server that checks user logins. | General networking | Enterprise Firewall p39 |
| RBAC | Role-based access control | Access rights based on a person's role. | 13 Security and hardware | SD-WAN Core p24 |
| RCE | Remote code execution | An attack that runs the attacker's commands on your server. | 13 Security and hardware | Enterprise Firewall p180 |
| REST | Representational State Transfer | The common style for web APIs. FortiGate has a REST API. | 10 FortiManager | Enterprise Firewall p259 |
| RFC | Request for Comments | A numbered internet standard document. | General networking | Enterprise Firewall p133 |
| RIA | Remote internet access | A site reaches the internet through a remote hub instead of locally. | 7-8 Overlay design | SD-WAN Enterprise p156 |
| RIB | Routing information base | The routing table: the routes a router has learned and selected. | 2 BGP | Enterprise Firewall p141 |
| RIP | Routing Information Protocol | Older routing protocol that picks paths by hop count. RIPng is the IPv6 version. | 2 BGP | Enterprise Firewall p126 |
| RPF | Reverse path forwarding | Check that drops a packet if the firewall has no valid route back to its source on that interface. | 6 SD-WAN routing | Enterprise Firewall p290 |
| RR | Route reflector | IBGP router that passes routes between its clients, so every router does not need a session with every other one. | 2 BGP | Enterprise Firewall p149 |
| RTT | Round-trip time | Time for a packet to go there and for the answer to come back. | 4 SD-WAN setup | SD-WAN Core p74 |
| SA | Security association | The agreed settings and keys for one secure connection. IKE has its own SA, and each IPsec direction has one. | 3 IPsec | Enterprise Firewall p199 |
| SaaS | Software as a service | Applications used over the internet, such as email or CRM in the cloud. | 5 SD-WAN rules | SD-WAN Core p21 |
| SAML | Security Assertion Markup Language | Standard that lets one login work across many systems. | 12 HA and Fabric | Enterprise Firewall p267 |
| SAN | Subject alternative name | Certificate field that lists every host name the certificate is valid for. | 13 Security and hardware | Enterprise Firewall p168 |
| SASE | Secure Access Service Edge | Networking and security delivered together from the cloud. FortiSASE is Fortinet's product. | 4 SD-WAN setup | SD-WAN Core p15 |
| SCEP | Simple Certificate Enrollment Protocol | Lets devices request and renew certificates automatically. | 13 Security and hardware | Enterprise Firewall p205 |
| SCTP | Stream Control Transmission Protocol | Transport protocol like TCP, used mostly by telecom systems. | General networking | Enterprise Firewall p107 |
| SD-Branch | Software-defined branch | Managing a branch's firewall, switches, access points and WAN together. | 11 ZTP and VDOMs | SD-WAN Enterprise p55 |
| SD-WAN | Software-defined wide area network | Treats several WAN links as one and picks a link for each session by rules and measured quality. | 4 SD-WAN setup | SD-WAN Core p8 |
| SDN | Software-defined networking | Network controlled by software. SDN connectors import changing addresses from clouds. | 12 HA and Fabric | Enterprise Firewall p258 |
| SHA | Secure Hash Algorithm | Family of hash algorithms. SHA-256 and other SHA-2 types are the current choice, SHA-1 is weak. | 3 IPsec | Enterprise Firewall p196 |
| SIA | Secure internet access | Internet traffic goes through a central security point first. The guide uses it for hub breakout and for FortiSASE. | 4 SD-WAN setup | SD-WAN Core p13 |
| SIP | Session Initiation Protocol | Sets up voice and video calls. | General networking | Enterprise Firewall p109 |
| SLA | Service-level agreement | In SD-WAN, the limits for latency, jitter and packet loss that a link must meet. | 4 SD-WAN setup | SD-WAN Core p67 |
| SMB | Server Message Block | Windows file sharing. | General networking | Enterprise Firewall p262 |
| SMTP / SMTPS | Simple Mail Transfer Protocol / SMTP Secure | Sends email. SMTPS adds TLS encryption. | General networking | Enterprise Firewall p162 |
| SNAT | Source network address translation | Changes the source address, usually so private addresses can use the internet. It affects what happens when a route changes. | 6 SD-WAN routing | SD-WAN Core p205 |
| SNI | Server Name Indication | The host name a client sends in the clear at the start of TLS. Certificate inspection can read it. | 13 Security and hardware | Enterprise Firewall p166 |
| SNMP | Simple Network Management Protocol | Lets monitoring systems read a device's status. | General networking | SD-WAN Enterprise p33 |
| SoC | System on a chip | Processor for smaller FortiGates that combines CPU, NP and CP functions. SP5 is the latest and shows as SOC5 in output. | 13 Security and hardware | Enterprise Firewall p283 |
| SP | Service provider | In SAML, the system you want to log in to, which trusts the IdP. In the hardware lesson, SP is the security processor (SP5). | 12 HA and Fabric | Enterprise Firewall p267 |
| SPA | Secure private access | Remote FortiSASE users reach the company's private applications. | 4 SD-WAN setup | SD-WAN Core p15 |
| SPF | Shortest path first | The calculation (Dijkstra's algorithm) OSPF runs on the LSDB to find the best paths. | 1 OSPF | Enterprise Firewall p310 |
| SPI | Security Parameter Index | Number in each ESP packet that tells the receiver which SA to use. | 3 IPsec | Enterprise Firewall p303 |
| SPU | Security processing unit | Umbrella name for all Fortinet acceleration chips. | 13 Security and hardware | Enterprise Firewall p282 |
| SSA | Secure SaaS access | Remote FortiSASE users reach cloud applications securely. | 4 SD-WAN setup | SD-WAN Core p15 |
| SSH | Secure Shell | Encrypted command-line access. | General networking | Enterprise Firewall p39 |
| SSID | Service set identifier | The name of a wireless network. | 11 ZTP and VDOMs | Enterprise Firewall p65 |
| SSL | Secure Sockets Layer | The old name for TLS. "SSL inspection" today means inspecting TLS. | 13 Security and hardware | Enterprise Firewall p166 |
| SSO | Single sign-on | Log in once and use several systems. | 12 HA and Fabric | Enterprise Firewall p267 |
| STIX | Structured Threat Information Expression | Standard format for sharing threat information. External threat feeds can use it. | 12 HA and Fabric | Enterprise Firewall p259 |
| STP | Spanning Tree Protocol | Blocks spare switch links to prevent layer 2 loops. | 11 ZTP and VDOMs | Enterprise Firewall p66 |
| STT | Stateless Transport Tunneling | Overlay tunnel protocol. The guide mentions it only for its 54-byte overhead. | General networking | Enterprise Firewall p209 |
| SYN / ACK / RST | Synchronize / acknowledge / reset | TCP flags: open a connection, confirm receipt, end it at once. | General networking | Enterprise Firewall p101 |
| TACACS+ | Terminal Access Controller Access-Control System Plus | Central login server, often used for administrators. | General networking | Enterprise Firewall p39 |
| TCL | Tool Command Language | Scripting language that FortiManager can run besides CLI and Jinja scripts. | 10 FortiManager | Enterprise Firewall p26 |
| TCP | Transmission Control Protocol | Reliable, connection-based transport. | General networking | Enterprise Firewall p101 |
| TLS | Transport Layer Security | The encryption behind HTTPS. | 13 Security and hardware | Enterprise Firewall p164 |
| TOS | Type of service | Field in the IP header that marks priority. An SD-WAN rule can match on it. | 5 SD-WAN rules | SD-WAN Core p136 |
| TTE | Time-Triggered Ethernet | Ethernet with fixed timing. It appears only in the guide's EtherType list. | General networking | Enterprise Firewall p59 |
| TTL | Time to live | Counter that drops by one at each router, so lost packets do not loop forever. | General networking | Enterprise Firewall p208 |
| TWAMP | Two-Way Active Measurement Protocol | Probe protocol that measures link quality accurately. FortiGate can be client or server. | 4 SD-WAN setup | SD-WAN Core p71 |
| UDP | User Datagram Protocol | Fast transport with no delivery guarantee. | General networking | Enterprise Firewall p60 |
| URI / URL | Uniform Resource Identifier / Locator | The address of something on the web. | General networking | Enterprise Firewall p10 |
| UTM | Unified threat management | The set of security profiles on a FortiGate: antivirus, web filter, IPS, application control and others. | 13 Security and hardware | Enterprise Firewall p9 |
| VDOM | Virtual domain | One FortiGate split into several independent virtual firewalls. | 11 ZTP and VDOMs | Enterprise Firewall p57 |
| VIP | Virtual IP | FortiGate object that forwards an external address to an internal server (destination NAT). | 13 Security and hardware | Enterprise Firewall p179 |
| VLAN | Virtual local area network | Separate layer 2 networks on the same switches, marked by a tag. | 11 ZTP and VDOMs | Enterprise Firewall p58 |
| VLINK | Virtual link | In OSPF, a logical link that joins an area to the backbone through another area. In the hardware lesson, NPU VLINK means an accelerated link between VDOMs. | 1 OSPF | Enterprise Firewall p297 |
| VM | Virtual machine | A computer that runs as software. | General networking | Enterprise Firewall p10 |
| VNI | VXLAN network identifier | The 24-bit ID of a VXLAN segment. It allows about 16 million segments. | 11 ZTP and VDOMs | Enterprise Firewall p60 |
| VoIP | Voice over IP | Phone calls over a data network. | General networking | SD-WAN Enterprise p271 |
| VPN | Virtual private network | A private, usually encrypted, connection across a shared network. | 3 IPsec | Enterprise Firewall p10 |
| VPNv4 | VPN IPv4 address family | BGP route type that keeps the same IPv4 prefix separate for each VRF. | 2 BGP | SD-WAN Enterprise p168 |
| VRF | Virtual routing and forwarding | Separate routing tables on one device, so segments stay apart even with overlapping addresses. | 2 BGP | SD-WAN Enterprise p167 |
| VRRP | Virtual Router Redundancy Protocol | Standard protocol where routers share one virtual gateway address. Works with other vendors. | 12 HA and Fabric | Enterprise Firewall p83 |
| VXLAN | Virtual eXtensible LAN | Carries layer 2 networks over a layer 3 network inside UDP packets. | 11 ZTP and VDOMs | Enterprise Firewall p60 |
| WAN | Wide area network | The links that connect sites to each other and to the internet. | 4 SD-WAN setup | SD-WAN Core p7 |
| XCBC | Extended cipher block chaining | An AES-based integrity check offered in IKEv2 (AES-XCBC). | 3 IPsec | Enterprise Firewall p196 |
| ZTNA | Zero trust network access | Checks user and device for every application access, instead of trusting the network. | 13 Security and hardware | Enterprise Firewall p10 |
| ZTP | Zero-touch provisioning | A new FortiGate is plugged in on site and gets its whole configuration from FortiManager by itself. | 11 ZTP and VDOMs | SD-WAN Enterprise p58 |

## Notes

| Item | Note |
| --- | --- |
| Topic | The number is the block in your study plan. General networking has no block of its own. |
| Guide page | A useful PDF page in one of your three study guides, usually where the term is explained or first used. Some pages only mention it. |
| Meanings | The one-line meanings are Claude's own wording. Where the guides use a term without spelling it out, the expansion is the standard one. |
| Not in the guides | FMG, FAZ and FDN are common in Fortinet documentation and forums, so they are included. |
| LSR, LSU, LSAck | The guide writes these names in full and never abbreviates them. OSPF material elsewhere usually does. |
| FGSP | The Enterprise Firewall guide says FortiGate Session Life Support Protocol. The SD-WAN Enterprise guide (p148) says FortiGate Support Protocol. Fortinet's 7.6 documentation uses the first: https://docs.fortinet.com/document/fortigate/7.6.0/fortinet-carrier-grade-nat-field-reference-architecture-guide/312082/fortigate-session-life-support-protocol-fgsp-cgnat |
| DVLAN | The guide says dynamic virtual LAN on p295, but p299 describes double VLAN. Fortinet's hardware documentation says double VLAN: https://docs.fortinet.com/document/fortigate/7.2.8/hardware-acceleration/171822 (a 7.2 page). |
| TWAMP | The SD-WAN Core guide says Measurement on one page and Management on p73. RFC 5357 says Measurement: https://www.rfc-editor.org/info/rfc5357 |
| EMS | The Enterprise Firewall guide says Enterprise Management Server on p258 and Endpoint Management Server on p275. Current Fortinet documentation says Endpoint: https://docs.fortinet.com/document/forticlient/7.4.8/ems-administration-guide/24450/introduction |
| FDS | The Enterprise Firewall guide says Distribution Server on p74 and Distribution Center on p173. The list uses Server. This one was not confirmed in Fortinet's documentation. |

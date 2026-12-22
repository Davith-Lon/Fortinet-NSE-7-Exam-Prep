# Progress tracker

> Copy of the [live version](https://claude.ai/artifact/PY8RWUKN5McFryCiJBDC2T), taken 2026-12-22. Edit the live version, not this file. The link opens only for people with access to it.

**Weighted progress: 0%** on 2026-12-22. This is the average of the five exam areas, each counted by the midpoint of its exam weight.

☑ is done, ☐ is not done, and n/a means the stage does not apply. "I" and "my" in the notes mean Claude, who built the tracker.

## Progress by exam area

| Area | Exam weight | Topics | Read | Explained | Configured | Quizzed | All stages |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 System and SD-WAN setup | 20–30% | 34 | 0% | 0% | 0% | 0% | 0% |
| 2 Central management | 15–25% | 15 | 0% | 0% | 0% | 0% | 0% |
| 3 Security profiles | 5–15% | 10 | 0% | 0% | 0% | 0% | 0% |
| 4 Rules and routing | 25–35% | 35 | 0% | 0% | 0% | 0% | 0% |
| 5 Advanced IPsec | 25–35% | 41 | 0% | 0% | 0% | 0% | 0% |

## Coverage in the guides

| Coverage | Topics |
| --- | --- |
| Covered | 121 |
| Partly covered | 6 |
| My guess | 5 |
| Gap | 3 |

## Topics

### 1 System and SD-WAN setup

#### Implement the Security Fabric

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Fabric connectors vs external connectors | ☐ | ☐ | ☐ | ☐ | Firewall L9, p256–259 | Covered |  |
| Automation stitches: triggers and actions | ☐ | ☐ | ☐ | ☐ | Firewall L9, p268–269 | Covered |  |
| Automation use case: CLI scripts on high CPU | ☐ | ☐ | ☐ | ☐ | Firewall L9, p270–273 | Covered |  |
| Automation use case: configuration backup | ☐ | ☐ | ☐ | ☐ | Firewall L9, p274 | Covered |  |
| IoC detection and automated quarantine | ☐ | ☐ | ☐ | ☐ | Firewall L9, p275–276 | Covered |  |
| SAML single sign-on across the Fabric | ☐ | ☐ | ☐ | ☐ | Firewall L9, p267 | Covered |  |
| FortiNAC with dynamic firewall addresses | ☐ | ☐ | ☐ | ☐ | Firewall L9, p265–266 | Covered |  |
| FortiNDR in the Fabric | ☐ | ☐ | ☐ | ☐ | Firewall L9, p263–264 | Covered |  |

#### Configure HA cluster modes

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FGCP modes, requirements and primary election | ☐ | ☐ | ☐ | ☐ | Firewall L4, p84–88 | Covered |  |
| Heartbeat Ethernet types and sync optimization | ☐ | ☐ | ☐ | ☐ | Firewall L4, p89 | Covered |  |
| Virtual clustering | ☐ | ☐ | ☐ | ☐ | Firewall L4, p90 | Covered |  |
| VDOM partitioning for high traffic volumes | ☐ | ☐ | ☐ | ☐ | Firewall L4, p91–92 | Covered |  |
| Virtual MAC addresses and failover | ☐ | ☐ | ☐ | ☐ | Firewall L4, p93–100 | Covered |  |
| Active-active load balancing | ☐ | ☐ | ☐ | ☐ | Firewall L4, p101–105 | Covered |  |
| FGSP basics and session synchronization | ☐ | ☐ | ☐ | ☐ | Firewall L4, p106–110 | Covered |  |
| Encrypting FGSP session sync with IPsec | ☐ | ☐ | ☐ | ☐ | Firewall L4, p111 | Covered |  |
| Inspecting asymmetric traffic at layer 2 | ☐ | ☐ | ☐ | ☐ | Firewall L4, p112 | Covered |  |
| Inspecting asymmetric traffic at layer 3 and in cloud | ☐ | ☐ | ☐ | ☐ | Firewall L4, p113 | Covered |  |
| FGSP standalone configuration sync | ☐ | ☐ | ☐ | ☐ | Firewall L4, p114–115 | Covered |  |
| FGSP coverage and limits | ☐ | ☐ | n/a | ☐ | Firewall L4, p116 | Covered |  |
| Choosing between FGCP, FGSP and VRRP | ☐ | ☐ | n/a | ☐ | Firewall L4, p117–120 | Covered |  |

#### Implement VLANs and VDOMs

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VLANs on FortiGate and tagging | ☐ | ☐ | ☐ | ☐ | Firewall L3, p56–61 | Covered |  |
| Segmenting networks with VLANs | ☐ | ☐ | ☐ | ☐ | Firewall L3, p62–63; exercise p352–361 | Covered |  |
| Virtual LAN switch | ☐ | ☐ | ☐ | ☐ | Firewall L3, p64–66 | My guess | I mapped this to the guide's hardware and software switch pages. The guide does not use the exam page's term. |
| VDOM types and modes | ☐ | ☐ | ☐ | ☐ | Firewall L3, p67–74, p77–79 | Covered |  |
| Internet access through inter-VDOM routing | ☐ | ☐ | ☐ | ☐ | Firewall L3, p75–76 | Covered |  |

#### Deploy an enterprise SD-WAN setup

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SD-WAN fundamentals and architecture | ☐ | ☐ | n/a | ☐ | SD-WAN Core L1, p8–10 | Covered |  |
| Choosing SD-WAN use cases | ☐ | ☐ | n/a | ☐ | SD-WAN Core L1, p11–17 | Covered |  |
| Basic components: members, zones and rules | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L1, p29–38; SD-WAN Core L2, p56–63 | Covered |  |
| DIA topologies and best practices | ☐ | ☐ | n/a | ☐ | SD-WAN Core L1, p20–25 | Covered |  |
| Basic DIA setup | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L1, p28–42 | Covered |  |
| Performance SLAs and member health | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L1, p48; SD-WAN Core L2, p66–82 | Covered |  |
| Traffic distribution and SD-WAN widgets | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L2, p70–78; SD-WAN Core L1, p45–47 | Covered |  |
| SD-WAN traffic logs and events | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L2, p83–86; SD-WAN Core L1, p49–50 | Covered |  |

### 2 Central management

#### Implement branch configuration deployments

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Zero-touch provisioning basics | ☐ | ☐ | n/a | ☐ | SD-WAN Ent L2, p57–59; Firewall L2, p43–44 | Covered |  |
| Deploying a branch with ZTP | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L2, p60–61 | Covered |  |
| Device blueprints and CSV import | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L2, p62–67 | Covered |  |

#### Use SD-WAN Manager and overlay orchestration

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FortiManager layers and features for SD-WAN | ☐ | ☐ | n/a | ☐ | SD-WAN Ent L1, p8–12; SD-WAN Core L6, p222–226 | Covered |  |
| SD-WAN Manager | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L1, p14–16; SD-WAN Core L6, p227–229 | Covered |  |
| Planning an SD-WAN deployment and its key elements | ☐ | ☐ | n/a | ☐ | SD-WAN Ent L1, p17 | Covered |  |
| New deployment with a dedicated FortiManager | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L1, p17–18 | My guess | The guide has no section with this title. These are the closest pages. |
| Converting an existing topology | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L1, p19, p31; SD-WAN Core L6, p243 | Partly covered | The guide covers single hub to dual or multi-hub, and importing device settings. It has little on moving a non-SD-WAN network. |
| Metadata variables | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L1, p25–30; Firewall L2, p40; SD-WAN Core L6, p240–242 | Covered |  |
| SD-WAN zones, SLAs and rules on FortiManager | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L1, p39–43; SD-WAN Core L6, p234–237 | Covered |  |
| Provisioning templates and template groups | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L1, p13, p20, p31–34; SD-WAN Core L6, p244–245 | Covered |  |
| IPsec templates available on FortiManager | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L3, p116–120; Firewall L7, p212–214 | Covered |  |
| Hub-and-spoke VPNs with IPsec templates | ☐ | ☐ | ☐ | ☐ | Firewall L7, p213–216; SD-WAN Ent L3, p118–120; exercise Firewall p362–371 | Covered |  |
| IPsec interfaces as SD-WAN members | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L2, p57–63; SD-WAN Ent L1, p38–39 | My guess | No page has this title. These cover overlay members, zones and normalized interfaces. |
| SD-WAN overlay template | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L1, p46–51; SD-WAN Core L6, p249–254 | Covered |  |

### 3 Security profiles

#### Manage SSL/SSH inspection profiles

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Protecting SSL servers vs multiple clients to multiple servers | ☐ | ☐ | ☐ | ☐ | Firewall L6, p169, p183, p186 | Partly covered | The guide shows each option inside a use case and never compares them. See https://docs.fortinet.com/document/fortigate/7.6.6/administration-guide/55107/protecting-an-ssl-server |
| Certificate inspection vs full inspection | ☐ | ☐ | ☐ | ☐ | Firewall L6, p166 | Covered |  |
| Server certificate SNI check | ☐ | ☐ | ☐ | ☐ | Firewall L6, p167–168 | Covered |  |
| Certificate errors on FortiGate | ☐ | ☐ | ☐ | ☐ | None | Gap | Not in the three guides. Start with https://docs.fortinet.com/document/fortigate/7.6.0/administration-guide/709167/configuring-an-ssl-ssh-inspection-profile |
| HTTP and HTTPS code injection | ☐ | ☐ | ☐ | ☐ | Firewall L6, p179–184 | Covered |  |

#### Combine web filter, application control, IPS and ISDB

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Web filter vs application control vs ISDB | ☐ | ☐ | ☐ | ☐ | Firewall L6, p171–173 | Covered |  |
| Effect of security profiles on performance | ☐ | ☐ | n/a | ☐ | Firewall L6, p188; Firewall L10, p304–305 | Covered |  |
| IPS: protecting server and client targets | ☐ | ☐ | ☐ | ☐ | Firewall L6, p176–177 | Covered |  |
| IPS: handling false positives | ☐ | ☐ | ☐ | ☐ | Firewall L6, p178 | Covered |  |
| IPS sensors based on CVE patterns | ☐ | ☐ | ☐ | ☐ | None | Gap | Not in the three guides. Start with https://docs.fortinet.com/document/fortigate/7.6.6/administration-guide/535363/ips-signature-filter-options |

### 4 Rules and routing

#### Implement OSPF

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OSPF basics: areas, LSAs, adjacency and cost | ☐ | ☐ | ☐ | ☐ | Firewall L5, p126–129; supplement p308–331 | Covered | In progress, Dec 21, 2026. Done with Claude: neighbor states, DR and BDR election, router roles, LSA types 1 to 5. Still to do: area types, cost, network types. No stage ticked until the whole topic is done. |
| OSPF filtering and redistribution | ☐ | ☐ | ☐ | ☐ | Firewall L5, p130–131 | Covered |  |
| OSPF over IPsec | ☐ | ☐ | ☐ | ☐ | Firewall L5, p134 | Covered |  |
| OSPF ECMP | ☐ | ☐ | ☐ | ☐ | Firewall L5, p133 | Covered |  |
| OSPF virtual links and verification commands | ☐ | ☐ | ☐ | ☐ | Firewall L5, p132, p135–136 | My guess | The exam page lists only "use cases" here. I took the guide's remaining use case. |

#### Implement BGP

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BGP basics: attributes, RIBs and route selection | ☐ | ☐ | ☐ | ☐ | Firewall L5, p138, p141–142; supplement p332–345 | Covered |  |
| BGP filtering and redistribution | ☐ | ☐ | ☐ | ☐ | Firewall L5, p139–140; supplement p346–348 | Covered |  |
| BGP ECMP | ☐ | ☐ | ☐ | ☐ | Firewall L5, p143 | Covered |  |
| Loopback interfaces as BGP source | ☐ | ☐ | ☐ | ☐ | Firewall L5, p144 | Covered |  |
| BGP neighbor groups | ☐ | ☐ | ☐ | ☐ | Firewall L5, p145–146 | Covered |  |
| Route reflectors | ☐ | ☐ | ☐ | ☐ | Firewall L5, p149; supplement p337–339; SD-WAN Ent L3, p125 | Covered |  |
| BFD and BGP timers | ☐ | ☐ | ☐ | ☐ | Firewall L5, p148, p150 | Covered |  |
| BGP graceful restart | ☐ | ☐ | ☐ | ☐ | Firewall L5, p151 | Covered |  |

#### Design SD-WAN rules

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Creating user-defined SD-WAN rules | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L3, p100–102, p110–112 | Covered |  |
| Rule lookup order and fib-best-match | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L3, p113; SD-WAN Core L5, p185–186 | Covered |  |
| SD-WAN and local-out traffic | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L3, p103 | Covered |  |
| Implicit rule and its load balancing | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L3, p104–105, p114 | Covered |  |
| Checking rule status | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L3, p115 | Covered |  |
| Matching criteria | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L3, p119 | Covered |  |
| Internet services as destinations | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L3, p120–121 | Covered |  |
| Application steering and the learning phase | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L3, p122–128 | Covered |  |
| Manual strategy and member selection | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L4, p134–141 | Covered |  |
| Best quality strategy and member selection | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L4, p144–157 | Covered |  |
| Lowest cost (SLA) strategy and member selection | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L4, p160–173 | Covered |  |
| Advantage given to higher-priority members | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L4, p138–139, p149–150 | Covered |  |

#### Configure SD-WAN routing

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Key SD-WAN routing principles | ☐ | ☐ | n/a | ☐ | SD-WAN Core L5, p180 | Covered |  |
| Policy routes | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L5, p181–183, p187–188 | Covered |  |
| Route lookup process | ☐ | ☐ | n/a | ☐ | SD-WAN Core L5, p184–186 | Covered |  |
| Static routes for members | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L5, p193–194 | Covered |  |
| Static routes for zones | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L5, p194–196 | Covered |  |
| Probe routes for members | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L5, p197 | Covered |  |
| Session table, protocol states and flags | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L5, p201–206 | Covered |  |
| Session re-evaluation and its triggers | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L5, p204–210 | Covered |  |
| SNAT sessions after a route change | ☐ | ☐ | ☐ | ☐ | SD-WAN Core L5, p211–216 | Covered |  |
| Routing design and choice of protocol | ☐ | ☐ | n/a | ☐ | SD-WAN Ent L3, p109–111; SD-WAN Core L5, p189 | Covered |  |

### 5 Advanced IPsec

#### Implement IPsec with IKEv2

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Designing IPsec topologies | ☐ | ☐ | n/a | ☐ | Firewall L7, p195 | Covered |  |
| IKEv2 features and key exchange | ☐ | ☐ | ☐ | ☐ | Firewall L7, p196–197; SD-WAN Ent L3, p98 | Covered |  |
| Dead peer detection modes | ☐ | ☐ | ☐ | ☐ | Firewall L7, p198 | Covered |  |
| NAT and IPsec interfaces without an IP address | ☐ | ☐ | ☐ | ☐ | Firewall L7, p202 | Covered |  |
| OpenSSL with IPsec VPNs | ☐ | ☐ | ☐ | ☐ | None | Gap | The Firewall guide covers certificate authentication on p204–205, not OpenSSL. Start with https://community.fortinet.com/t5/FortiGate/Technical-Tip-Generate-and-sign-certificates-using-OpenSSL-in/ta-p/208899 |
| IPsec aggregate for redundancy and load balancing | ☐ | ☐ | ☐ | ☐ | Firewall L7, p200 | Covered |  |
| Overlapping routes at remote sites | ☐ | ☐ | ☐ | ☐ | Firewall L7, p201 | Covered |  |
| MTU problems and fragmentation in tunnels | ☐ | ☐ | ☐ | ☐ | Firewall L7, p206–209 | Covered |  |
| Tuning MTU and TCP MSS | ☐ | ☐ | ☐ | ☐ | Firewall L7, p210–211 | Covered |  |
| Metadata variables in IPsec templates | ☐ | ☐ | ☐ | ☐ | Firewall L7, p213, p217 | Covered |  |
| Autorouting in IPsec templates | ☐ | ☐ | ☐ | ☐ | Firewall L7, p217 | Partly covered | The guide has one table row on manual or automatic routing. |
| Single and dual hub-and-spoke IPsec templates | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L3, p118–120; Firewall L7, p213 | Partly covered | I found the hub and branch templates, but no worked dual-hub example that uses IPsec templates alone. |
| VPN Manager vs IPsec templates | ☐ | ☐ | ☐ | ☐ | Firewall L7, p217–218 | Covered |  |
| IPsec hardware offload and the NPU flag | ☐ | ☐ | ☐ | ☐ | Firewall L10, p300–302 | Covered |  |
| Forward error correction | ☐ | ☐ | ☐ | ☐ | Firewall L7, p203; SD-WAN Ent appendix, p267–271 | Covered |  |

#### Configure multihub, multiregion and large deployments

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Dual-hub topologies and use cases | ☐ | ☐ | n/a | ☐ | SD-WAN Ent L4, p148–149 | Covered |  |
| Dual-hub options in the overlay template | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L4, p162–163 | Covered |  |
| Multi-hub and large topology configuration | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L4, p164–166 | Covered |  |
| Advanced BGP options: route tags | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L4, p173–175 | Covered |  |
| Hub-to-edge steering with remote health probes | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L4, p176–178; SD-WAN Core L2, p91–92 | Covered |  |
| BGP and SD-WAN self-healing | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L4, p179–184 | Covered |  |
| Routing options for dual-hub topologies | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L3, p109–111; SD-WAN Ent L4, p163, p166 | My guess | The guide spreads this over two lessons. |
| Multiregion topologies and use cases | ☐ | ☐ | n/a | ☐ | SD-WAN Ent L4, p150–151 | Covered |  |
| Multiregion IPsec and routing | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L4, p152–153 | Covered |  |
| Common MSSP deployments | ☐ | ☐ | n/a | ☐ | SD-WAN Ent L4, p155–158 | Covered |  |
| VRF-aware overlays | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L4, p167–169 | Covered |  |

#### Implement ADVPN

| Topic | Read | Explained | Configured | Quizzed | Lesson and pages | Coverage | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| How ADVPN works and what it requires | ☐ | ☐ | n/a | ☐ | SD-WAN Ent L5, p191–192; Firewall L8, p224–226 | Covered |  |
| Shortcut negotiation messages | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L5, p193–195; Firewall L8, p227 | Covered |  |
| ADVPN single hub with IBGP | ☐ | ☐ | ☐ | ☐ | Firewall L8, p229–234 | Covered |  |
| ADVPN dual hub with IBGP | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L5, p195; SD-WAN Ent L4, p162–163 | Partly covered | SD-WAN Ent p195 explains two hubs with IBGP. The only configured two-hub example I found is in the Firewall guide, and it uses EBGP between the hubs. |
| ADVPN dual hub with IBGP and EBGP | ☐ | ☐ | ☐ | ☐ | Firewall L8, p235–237 | Covered |  |
| ADVPN with FortiManager IPsec templates | ☐ | ☐ | ☐ | ☐ | Firewall L8, p238–239 | Covered |  |
| ADVPN with FortiManager VPN Manager | ☐ | ☐ | ☐ | ☐ | Firewall L7, p217–218 | Partly covered | The guide compares VPN Manager with templates but does not configure ADVPN there. |
| ADVPN in the SD-WAN overlay template | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L5, p208, p214 | Covered |  |
| Designing networks with SD-WAN and ADVPN | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L5, p201–210; Firewall L8, p243–247 | Covered |  |
| ADVPN 1.0 challenges and what 2.0 changes | ☐ | ☐ | n/a | ☐ | SD-WAN Ent L5, p196–198, p204–207; Firewall L8, p248–250 | Covered |  |
| ADVPN 2.0 overlay placeholders | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L5, p215–217 | Covered |  |
| Shortcut timeout, failback delay and dependent shortcuts | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L5, p231–233 | Covered |  |
| BGP on loopback design | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L3, p110, p120, p123–124; SD-WAN Ent L5, p203, p237; Firewall L8, p244 | Covered |  |
| ADVPN without route reflection: dynamic BGP | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L5, p235–239; SD-WAN Ent L3, p129–130 | Covered |  |
| Alternative designs: phase 2 selectors | ☐ | ☐ | ☐ | ☐ | SD-WAN Ent L5, p240–241 | Covered |  |

## About the tracker

| Item | Details |
| --- | --- |
| Read | You read the listed pages. If you already know a topic, try Explained and Quizzed first. If you pass both without the guide, tick Read too and move on. |
| Explained | You explained it from memory, without the guide, including why it is designed that way and how it fails. |
| Configured | No lab needed. Write the configuration from memory, predict what its verification command would show, then check both against the listed pages. If you get a lab later, build it there instead. "n/a" marks topics that are a concept or a design choice. Those marks are my judgment, and they are left out of the percentages. Replace one with FALSE if you want to count it. |
| Quizzed | You answered scenario questions on it correctly. |
| Page numbers | The number printed at the foot of the page, which is also the PDF page number. |
| Coverage | Covered: a guide teaches it. Partly covered: a guide mentions it but leaves out something the exam page names. My guess: I chose the closest pages. Gap: not found in any of the three guides. |
| Topic list | From the exam page's tasks and details, read from a copy dated 2026-12-20. I read it through a tool that summarizes, so the wording is mine and small details could differ. Repeated entries are merged. |
| One oddity on the exam page | The copy listed the dual-hub, multiregion, MSSP and VRF topics under both the IKEv2 task and the multihub task. They appear once here, under multihub. |
| Exam page | https://training.fortinet.com/local/staticpage/view.php?page=secure_networking_architect_exam |
| Firewall | Enterprise Firewall 7.6 Administrator. L1 Network Security Architecture, L2 Central Management, L3 VLANs and VDOMs, L4 High Availability, L5 Dynamic Routing Protocols, L6 Security Profiles, L7 IPsec, L8 Auto-Discovery VPN, L9 Security Fabric, L10 Hardware Acceleration, then the Dynamic Routing Supplement and use case exercises. |
| SD-WAN Ent | SD-WAN 7.6 Enterprise Administrator. L1 Centralized Management, L2 SD-Branch and Zero-Touch Provisioning, L3 Overlay Design and Best Practices, L4 Dual-Hub and Multiregion Topologies, L5 ADVPN, then the monitoring and troubleshooting appendix. |
| SD-WAN Core | SD-WAN Core 7.6 Administrator. L1 Introduction, L2 Members, Zones, and Performance SLAs, L3 Define and Configure Rules, L4 Rule Strategies in Action, L5 Routing and Sessions, L6 Centralized Management, then the troubleshooting appendix. |

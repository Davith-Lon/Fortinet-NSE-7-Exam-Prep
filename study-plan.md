# NSE 7 Secure Networking 7.6 Architect study plan

Dec 22, 2026 · danWAN

> Copy of the [live version](https://claude.ai/artifact/U4d4LzFJue52yRfzUCgmyH), taken 2026-12-22. Edit the live version, not this file. The link opens only for people with access to it.

Fourteen blocks cover every exam area from the ground up. At 5 hours a week the full plan takes about 23 weeks, and it gets shorter each time you prove you already know a block.

## Your setup

- **Pace:** 5 hours a week at minimum. Extra hours pull the finish date forward.
- **Starting point:** from scratch, in order, with nothing skipped on assumption.
- **Lab:** none, so every practice task uses only the three guides and written work.
- **Exam date:** not booked. Decide after checkpoint 2.

Working without a lab leaves one gap: speed with the CLI and FortiManager screens. Fortinet recommends two years of hands-on experience with each product. The output predictions in every block narrow that gap but do not close it.

## How each block works

1. **Start cold.** Answer the four recall questions without notes, then ask Claude for two new scenarios on the block.
2. **Let the score set the pace.**
   - All six right, with sound reasons: do the practice task and move on. An 8-hour block drops to about 3 hours.
   - Four or five right: read only the pages behind what you missed, then practise.
   - Three or fewer right: work through the whole block.
3. **Predict before you read.** Cover the explanation under each CLI output and say what it shows.
4. **Finish closed-book.** Answer the four questions again, plus those from the previous block. Carry any miss forward.

A lucky guess counts as a miss. The exam tests why a design works, so an answer without a reason has not saved you any time.

Page numbers match both the printed page and the PDF page. The guides are shortened to **EF** (Enterprise Firewall Administrator), **SD-E** (SD-WAN Enterprise Administrator) and **SD-C** (SD-WAN Core Administrator).

## Where the time goes

| Exam area | Exam weight | Hours in this plan | Share of topic hours |
| --- | --- | --- | --- |
| Rules and routing | 25–35% | 32 | 31.4% |
| Advanced IPsec | 25–35% | 28 | 27.5% |
| System and SD-WAN setup | 20–30% | 21 | 20.6% |
| Central management | 15–25% | 15 | 14.7% |
| Security profiles | 5–15% | 6 | 5.9% |

Central management lands just under its range at 14.7%, so spend spare time there first. The other 10 hours are the final review (8) and hardware acceleration (2), which the exam page’s task list does not name.

## Plan at a glance

| Block | Focus | Exam area and hours | Weeks at 5 hours |
| --- | --- | --- | --- |
| 1 | OSPF | Routing 8 | 1–2 |
| 2 | BGP | Routing 8 | 2–4 |
| 3 | IPsec and IKEv2 | IPsec 8 | 4–5 |
| 4 | SD-WAN setup and health checks | System and SD-WAN setup 8 | 5–7 |
| 5 | SD-WAN rules and strategies | Routing 8 | 7–8 |
| 6 | SD-WAN routing and sessions | Routing 8 | 9–10 |
| 7 | Overlay design with IPsec and BGP | IPsec 6, central management 2 | 10–12 |
| 8 | Dual-hub and multiregion | IPsec 6, central management 2 | 12–13 |
| 9 | ADVPN 1.0 and 2.0 | IPsec 8 | 13–15 |
| 10 | FortiManager and overlay orchestration | Central management 8 | 15–16 |
| 11 | Zero-touch provisioning, VLANs and VDOMs | Central management 3, system 5 | 17–18 |
| 12 | High availability and Security Fabric | System 8 | 18–20 |
| 13 | Security profiles, hardware acceleration | Security 6, hardware 2 | 20–21 |
| 14 | Review and timed mock | All areas 8 | 21–23 |

The week column is the slowest case, with every block done in full. Starting on Monday 28 December 2026, that finishes around 6 June 2027.

The order follows dependencies. ADVPN needs BGP, IPsec and SD-WAN rules, and FortiManager templates make more sense once you know the configuration they generate.

## Blocks 1 to 3: routing and IPsec first

### Block 1: OSPF

- **Topics:** LSA types and areas, adjacency failures, external metrics, network type on a dial-up hub, redistribution and filtering, ECMP, virtual links.
- **Read:** EF p5–21 for the firewall roles used throughout, then EF p307–331 (OSPF from the basics), then EF p123–136.
- **Practise:** For each adjacency requirement on EF p322, write the symptom of a mismatch and the command from EF p132 that would show it. Then draw two areas with one ASBR and mark which LSA types appear in each.
- **Recall:**
  - What tells a router in area 1 how to reach an ASBR in area 0, and which router originates it? (EF p329)
  - The same prefix arrives as E1 and E2. Which wins, and how is each metric calculated? (EF p331)
  - Why does a hub with `net-device` disabled need the point-to-multipoint network type? (EF p129)
  - What does `rfc1583-compatible` change, and when would you enable it? (EF p133)

### Block 2: BGP

- **Topics:** Path selection, IBGP split horizon and route reflection, neighbour groups and ranges, loopback peering, multipath, BFD, graceful restart, FortiManager BGP templates.
- **Read:** EF p332–348 (BGP from the basics), then EF p137–158.
- **Practise:** Take the configurations on EF p144 and p146. List every reason each peer could stay down, and the command from EF p142 that proves it. Then write a route reflector hub configuration for two spokes from memory and compare it with EF p232.
- **Recall:**
  - List the route selection tie-breakers in order, down to MED. (EF p344)
  - A prefix under `config network` is not advertised. Why, and which setting changes that? (EF p347)
  - BGP is sourced from a loopback. What must the firewall policy allow? (EF p144)
  - Which tools fix slow failure detection, HA failover and too many IBGP peers? (EF p148–151)

### Block 3: IPsec and IKEv2

- **Topics:** IKEv2 against IKEv1, Diffie-Hellman groups, DPD modes, phase 2 selectors, overlapping routes, tunnel aggregation, MTU and MSS, certificates, FortiManager IPsec templates.
- **Read:** SD-E p97–98 for a short IPsec and IKE review, then EF p192–221.
- **Practise:** Two spokes with the same LAN subnet dial in to one hub. For each `route-overlap` value, write which tunnel stays up and what the hub routing table holds, then check EF p201. Next, predict the result of each ping on EF p208 before you read it.
- **Recall:**
  - A second spoke connects with a subnet already in use. What happens by default, and what does an SD-WAN hub need instead? (EF p201)
  - Choose a DPD mode for a hub with hundreds of mostly idle spokes, and defend it. (EF p198)
  - When would you change interface MTU, policy MSS or the phase 1 fragmentation MTU? (EF p209–211)
  - What do IPsec templates offer that VPN Manager does not? (EF p217)

**Checkpoint 1:** ten mixed scenario questions on blocks 1 to 3. Score under 8 and you repeat the weakest topic before block 4.

## Blocks 4 to 9: SD-WAN, overlays and ADVPN

### Block 4: SD-WAN setup and health checks

- **Topics:** Direct internet access design, members and zones, zone-based policy, active and passive monitoring, SLA targets, static route updates, cascade interfaces, SLA data embedded in probes.
- **Read:** SD-C p5–96.
- **Practise:** Study the healthy output on SD-C p87. Write what changes in the health check and the routing table when port2 and HUB1-VPN1 die, then check SD-C p88.
- **Recall:**
  - What does passive monitoring cost you in dead-member detection and hardware acceleration? (SD-C p74)
  - `update-static-route` fires on an underlay. What can happen to a tunnel built over it? (SD-C p86)
  - When should FortiGate shut down a LAN interface, and what must be configured? (SD-C p89)
  - Why keep underlays and overlays in separate zones? (SD-C p58)

### Block 5: SD-WAN rules and strategies

- **Topics:** Implicit rule, matching criteria, application steering, manual, best quality and lowest cost (SLA) strategies, load balancing, SLA maps, tie-breakers.
- **Read:** SD-C p97–176.
- **Practise:** Cover the explanations on SD-C p149, p154 and p165. Name the preferred member from the output alone, and calculate the adjusted latency where it applies.
- **Recall:**
  - A member at 101.3 ms loses to one at 102.9 ms. Why? (SD-C p149)
  - What are the two meanings of `sla_map=0x0`? (SD-C p163)
  - Separate member priority, member cost and the order in `priority-members`. (SD-C p138–139)
  - Why can the first session of an application use the wrong member, and what does SNAT change? (SD-C p128)

### Block 6: SD-WAN routing and sessions

- **Topics:** Policy route precedence, SD-WAN rule lookup, the need for a valid route, zone static routes, dirty sessions, SNAT sessions, sessions that cross FortiGates, debug flow.
- **Read:** SD-C p177–219, then SD-E p245–266 for the command set.
- **Practise:** Work the fault on SD-C p294–306. Read only p294, write your hypothesis and the commands you would run, then turn one page at a time.
- **Recall:**
  - Traffic matches an SD-WAN rule, but FortiGate skips the rule. Give both route-related reasons. (SD-C p185)
  - Where do regular policy routes rank against SD-WAN rules? (SD-C p180)
  - A TCP session moves from Hub1 to Hub2 and drops. Why, and what risk does the fix add? (SD-C p214)
  - Which sessions are not re-evaluated after a routing change by default? (SD-C p211)

### Block 7: overlay design with IPsec and BGP

- **Topics:** Mode config against interface IP exchange, `net-device`, network ID, BGP per overlay against BGP on loopback, route reflection against dynamic BGP, additional paths, forward error correction, Overlay as a Service.
- **Read:** SD-E p93–132 and p267–275. Skim SD-E p133–144.
- **Practise:** Sketch BGP per overlay and BGP on loopback for two hubs, three overlays and 50 spokes. Count BGP sessions per hub and tunnel subnets, then check your logic against SD-E p110. Predict the spoke routing table on SD-E p128 before you read it.
- **Recall:**
  - The hub reflects only one path per prefix. Which hub and spoke settings fix it? (SD-E p126–127)
  - Why is `net-device` disabled on the hub and enabled on the spokes? (SD-E p108)
  - Why does BGP on loopback remove the need for additional paths? (SD-E p203)
  - When is dynamic BGP a better choice than route reflection? (SD-E p111, p129)

### Block 8: dual-hub and multiregion

- **Topics:** Primary and secondary hub modes, hub-to-hub tunnels, IBGP within regions and EBGP between them, address and router ID planning, VRF segmentation, steering from hub to spoke, BGP self-healing.
- **Read:** SD-E p145–187.
- **Practise:** Design two regions with dual hubs, three overlays and 60 spokes each. Set AS numbers, overlay subnets, summarisation and hub-side steering. Then ask Claude to attack the design.
- **Recall:**
  - What differs on the spoke between the two dual-hub modes? (SD-E p163)
  - How many spokes fit in a /24 overlay network with two hubs and three overlays? (SD-E p166)
  - What must the hub support for remote health probing, and what for BGP self-healing? (SD-E p177, p181)
  - Where do you usually summarise in a multiregion design, and where not? (SD-E p153)

### Block 9: ADVPN 1.0 and 2.0

- **Topics:** Shortcut negotiation, sender, receiver and forwarder roles, overlay stickiness, edge discovery, path management, transport groups, shortcut lifetime, non-ADVPN spokes, dynamic BGP.
- **Read:** EF p222–253, then SD-E p188–244.
- **Practise:** Cover the text on SD-E p224–227 and narrate the IKE debug output from each device’s side. Then write what ADVPN 1.0 and 2.0 each do when the shortcut’s link degrades, and check SD-E p205–207.
- **Recall:**
  - Give the six steps of shortcut setup in order and say which device acts in each. (EF p227)
  - In a dual-region design, which hub overlays need `auto-discovery-forwarder`? (SD-E p195)
  - Shortcuts come up but are marked dead. What is missing on the spokes? (SD-E p209)
  - Which UDP port does ADVPN 2.0 use for WAN link information, and where must it be allowed? (SD-E p206–207)

**Checkpoint 2:** ten mixed scenario questions, at least six on IPsec, overlays and ADVPN. Score under 8 and you repeat block 7 or 9 before moving on.

## Blocks 10 to 14: management, system, security and review

### Block 10: FortiManager and overlay orchestration

- **Topics:** ADOMs, device layer against policy layer, scripts, templates, metadata variables, per-device mapping, low-touch provisioning, SD-WAN Manager, the overlay template.
- **Read:** EF p22–53, then SD-E p5–54.
- **Practise:** Do EF Exercise 2 on paper, a hub-and-spoke ADVPN with IBGP built from FortiManager. Read the goals on EF p362–364, write the build as ordered steps, then compare with p365–377. This also revisits blocks 2, 3 and 9.
- **Recall:**
  - You run a script on the policy package, then another directly on FortiGate. What is out of sync each time? (EF p42)
  - What happens to a pre-run CLI template after the quick install? (EF p44)
  - When is per-device SD-WAN management the right choice? (SD-E p12)
  - What must you define before running the overlay template, and what does it generate? (SD-E p17, p51)

### Block 11: zero-touch provisioning, VLANs and VDOMs

- **Topics:** Device blueprints, CSV import, SD-WAN monitoring, speed tests, VLAN and switch options, VDOM types, inter-VDOM routing, transparent mode, LAN extension.
- **Read:** SD-E p55–92, then EF p54–81.
- **Practise:** Do EF Exercise 1 on paper, which segments an HR network with VDOMs and OSPF. Read the goals on EF p352–353 and draw the VDOMs, links, OSPF areas and policies. Compare with p354–361. This also revisits block 1.
- **Recall:**
  - A new branch FortiGate connects and no blueprint matches. What does FortiManager do? (SD-E p62)
  - What can Enforce Device Configuration break? (SD-E p64)
  - Which VDOM types carry traffic, and how many admin VDOMs can exist? (EF p79)
  - A transparent VDOM carries three VLANs. How do you keep their broadcast domains apart? (EF p77)

### Block 12: high availability and Security Fabric

- **Topics:** Primary election, virtual clustering, virtual MAC addresses, active-active flow, FGSP and asymmetric traffic, VRRP, Fabric connectors, logging, SAML single sign-on, automation stitches.
- **Read:** EF p82–122, then EF p254–278.
- **Practise:** Invent four cluster states with different monitored ports, uptimes and priorities. Name the primary with override disabled and enabled, then check EF p87–88. Finish with EF Exercise 3 on paper (goals p378–379, solution p380–386).
- **Recall:**
  - A priority 200 unit returns after a reboot with override disabled. Who is primary, and why? (EF p87)
  - Two clusters share a broadcast domain and traffic fails. What do you check first? (EF p95)
  - How does FGSP return asymmetric traffic to the session owner with and without layer 2 access? (EF p112–113)
  - The root FortiGate goes down. Do the other Fabric members still log to FortiAnalyzer? (EF p261)

### Block 13: security profiles, then hardware acceleration

- **Topics:** Certificate against full inspection, SNI, web filter, application control and ISDB, IPS tuning, protecting servers, NP and CP offload, reasons a session is not offloaded.
- **Read:** EF p159–191 first. EF p279–306 comes last because the exam page’s task list does not name it.
- **Practise:** Write the policy, inspection profile, certificate choice and IPS signature order to protect one HTTPS server. Predict which logs appear with certificate inspection only, then check EF p176–184.
- **Recall:**
  - What can FortiGate still see with certificate inspection only? (EF p166)
  - Compare web filter, application control and ISDB by OSI layer and inspection mode. (EF p172)
  - Where must a false-positive exception sit in the IPS sensor? (EF p178)
  - What do `npu_flag=00`, `03` and `20` tell you about a tunnel? (EF p301)

### Block 14: review and timed mock

- **Topics:** Only what you missed in the two checkpoints and the recall questions.
- **Read:** The cited pages for each missed question. No new material.
- **Practise:** Solve the unseen SD-WAN faults in SD-E. Read only the problem pages first (p279, p284, p292, p298, p304, p312) and write a root cause for each before you turn the page.
- **Recall:** Ask Claude for 45 original scenario questions in 75 minutes, split by exam weight. The real exam has 40 to 50 questions in 75 minutes. Aim for 80% in every area; that target is this plan’s own, not Fortinet’s pass mark.

## When to book the exam

Book after you pass checkpoint 2, for a date about 10 weeks later. By then your own pace is known, and blocks 10 to 14 take about 8 weeks at 5 hours a week. Before you pay, check the exam page for a last delivery date, because Fortinet retires exams by version.

## Sources

- [Fortinet exam page: NSE 7 Secure Networking 7.6 Architect](https://training.fortinet.com/local/staticpage/view.php?page=secure_networking_architect_exam), for weights, tasks, question count and time. Read from a copy dated 20 December 2026.
- Enterprise Firewall 7.6 Administrator Study Guide (EF), in the project files.
- SD-WAN 7.6 Enterprise Administrator Study Guide (SD-E), in the project files.
- SD-WAN 7.6 Core Administrator Study Guide (SD-C), in the project files.

The hours, the order, the checkpoints and the pass targets are this plan’s own judgement.

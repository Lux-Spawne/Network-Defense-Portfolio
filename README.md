# Network-Defense-Portfolio

## Overview
This project documents my journey in building (and testing) a secure network. I built this with the main purpose of showing that I understand the networking concepts I've learned in my time so far in the Cybersecurity with AI Tools program at Per Scholas, while displaying it in a manner that allows you, the reader, to see my hands-on work.

## Topologies
The topology images will showcase the logical view of the networks I build from phase 1 to phase 4. This allows the reader to see the chronological progress I will make on building the secure network in a visual format. In the [topology folder](topology/) you can find images of the initial topology before device configurations if interested (broken up by phase).

![Topology for Phase 1](topology/images/phase-1-finished-topology.png)

The topology depicted above is my phase 1 build of the initial network. Phase 1 purpose: setting up initial router configuration management, configuring the other devices, and securing remote access.

![Topology for Phase 2](topology/images/phase-2-finished-topology.png)

The topology depicted above is my phase 2 build of the network, adding: AAA-Srv, RADIUS-Srv and the Staff LAN on G0/0/1. Phase 2 purpose: centralizing router logins and comparing a host firewall with a network ACL. Then writing, placing, and editing ACLs.

<!--![Topology for Day 3](topology/Day-3.png)

The topology depicted above is my day 3 build of the network, adding: an Edge-FW between Corp-R1 and an outside network with a web server and an attacker PC. Day 3 purpose: seeing the danger (outside
hosts can reach inside), trying a stateless fix with an ACL, building a stateful zone-based policy (ZPF) firewall, then publishing one inside server to the outside (for testing purposes).

![Topology for Day 4](topology/Day-4.png) TBA-->


## Technologies Used
- Cisco Packet Tracer
<!--- [Tool 2]
- [Tool 3]-->

## What This Project Will Demonstrate
- Configuration management on a router
- Testing the difference in utilizing SSH over Telnet
- Centralizing logins with TACACS+ and RADIUS
- Testing the differences between host firewall versus router ACL
- Configuring standard ACL and VTY access-class before replacing with extended ACL near the source
- Configuring a stateless ACL, then building a stateful zone-based policy firewall
- Configuring a log server with NTP, Syslog and NetFlow collector services
- Protection of data (keys, hashes, HTTPS)
- Switching on an intrusion prevention signature, and classification of the alerts I created

## How to Deploy / Reproduce
See the [configurations](./configs/) folder for the respective command's/device's settings used on for each phase.

### Key Findings / Results
See my list of [key findings](key-findings.md), broken down by each phase.

### Testing
See my [test](./test/) folder for the different tests I ran, broken down by each phase.

### Packet Tracer File
See the [packet tracer](./packet-tracers) folder for the actual packet tracers, broken down by each phase.

## What I Learned
See my document containing [lessons learned](lessons-learned.md), broken down by each phase.

## What I'd Improve
This section will be used to note down things that I would improve in my thinking processes or handling of certain situations.

### Phase 1 - What I'd Improve
When I came across the issue regarding linking files contained in folders other than the one I was working in, I should have just looked up how to fix it. While there isn't anything inherently wrong with trying out fixes on my own before looking for an answer, in the "real world", time is money. I should not have wasted time getting slightly irritated on trying to figure out alone what the issue was with my links. I know what I was looking for (which is half the battle) and in looking it up, was able to not only fix the issue link, but recall the formatting and use it elsewhere in my portfolio.

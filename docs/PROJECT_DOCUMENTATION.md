# Project Documentation
## Enterprise Network Design and Security Audit

**Module:** CST4562  
**Institution:** Middlesex University  
**Project scenario:** MSS Ltd — a simulated medium-sized organisation  
**Project type:** Collaborative group coursework  
**Year:** 2026

## 1. Project summary

The project designed and evaluated a Local Area Network (LAN) for MSS Ltd, an organisation operating across three floors. The proposed network supports 60 workstations across Marketing, Sales and General Support, while providing access to shared services and departmental databases.

The work had two connected parts: designing and implementing the enterprise network in Cisco Packet Tracer, and assessing the proposed environment for security weaknesses using network configuration reviews and a controlled security-testing lab.

The project was completed collaboratively by five students. The repository acknowledges the team as a whole and does not publish student identification numbers.

## 2. Requirements and proposed architecture

The scenario specified three departments:

| Department | Floor | Workstations |
|---|---:|---:|
| Marketing | 1 | 20 |
| Sales | 2 | 25 |
| General Support | 3 | 15 |
| **Total** | | **60** |

The design uses a two-tier hierarchical star architecture. Floor access switches connect workstations and local devices to a Layer 3 core switch. The core provides inter-VLAN routing and acts as the gateway for the departmental networks.

### Design decisions

- **Segmentation:** VLANs separate management, Marketing, Sales, Support, server and guest traffic.
- **Routing and access control:** The Layer 3 core switch handles inter-VLAN routing. Extended ACLs restrict traffic between user departments and limit access to management and server resources.
- **Cabling:** Cat6a copper is proposed for horizontal workstation connections; OM4 multimode fibre is proposed for the inter-floor backbone.
- **Server services:** The design consolidates eight server roles into virtual machines hosted on three physical servers using VMware ESXi.
- **Availability:** The proposal includes UPS protection, RAID storage, database replication, a 3-2-1 backup approach and a 4G/LTE internet failover connection.
- **Edge and access security:** The design includes an edge firewall, port security, disabled unused switch ports, DHCP Snooping, Dynamic ARP Inspection and WPA3 for wireless access.

### VLAN and addressing plan

The report's logical addressing plan is summarised below.

| VLAN | Purpose | Subnet |
|---:|---|---|
| 10 | Network management | 192.168.10.0/24 |
| 20 | Marketing users | 192.168.20.0/24 |
| 30 | Sales users | 192.168.30.0/24 |
| 40 | Support users | 192.168.40.0/24 |
| 51–56 | Application and server networks | 192.168.51.0/24–192.168.56.0/24 |
| 99 | Guest Wi-Fi | 192.168.99.0/24 |

The intention is to allow access to authorised shared services while preventing unrestricted lateral communication between departmental workstations.

## 3. Implementation and validation

Cisco Packet Tracer was used to build and test the network scenario, including the floor layouts, switching, VLANs, routing and access-control behaviour.

The project report describes configuration reviews using commands such as `show vlan brief`, `show interface trunk` and `show access-lists`. Connectivity tests were also used to check departmental isolation, access to shared services and guest network restrictions.

The report records that testing revealed both successful controls and areas requiring improvement. The security findings below were used to guide the remediation work.

## 4. Vulnerability assessment

A separate controlled lab was used for practical security testing. Kali Linux was used as the testing workstation, with intentionally vulnerable lab targets including Metasploitable and a Windows 7 virtual machine. These systems were used to demonstrate risks in a contained environment rather than to test a production network.

| Tool | How it was used |
|---|---|
| Nmap | Service and port enumeration on lab targets |
| Metasploit Framework | Validation of known vulnerabilities on intentionally vulnerable targets |
| Nikto | Web server configuration and exposure checks |
| Wireshark | Inspection of captured network traffic, including clear-text FTP credentials |
| VyOS | Firewall rule validation in the lab |

### Findings and recommended remediation

| Finding | Risk stated in report | Remediation described |
|---|---|---|
| VLAN 60 was active on trunk links despite not appearing in the design plan. | Medium | Remove the unused VLAN from trunk allowed lists. |
| Guest ACL restrictions covered 192.168.0.0/16 but not the other RFC 1918 private ranges. | Medium | Add rules to block 10.0.0.0/8 and 172.16.0.0/12 from the guest network. |
| Internal web and database encryption was not explicitly enforced in the proposed service design. | Medium | Require HTTPS/TLS and replace clear-text protocols such as FTP with SFTP or FTPS. |
| Disabled unused switch ports remained assigned to the default VLAN 1. | Low | Move unused ports to a dedicated, non-routed parking VLAN. |
| A simulated Windows endpoint was exposed to legacy SMBv1 / missing MS17-010 patch risks. | High | Apply the relevant security updates, disable SMBv1 and restrict unnecessary SMB traffic. |

The report describes follow-up checks after configuration changes, including trunk VLAN checks, guest-network private-range restrictions and connectivity checks for authorised services.

## 5. Outcome and learning

The project brought together enterprise network planning, practical Packet Tracer configuration and a structured security assessment. It demonstrated how segmentation, access controls, secure protocols, endpoint patching and firewall rules can work together as layers of defence.

It also reinforced the importance of validating a design rather than relying only on the intended configuration: configuration reviews and controlled testing exposed gaps that could then be addressed through specific remediation actions.

## 6. Project files

- `../packet-tracer/Combined-Floors-Topology.pkt` — Cisco Packet Tracer simulation.
- `../screenshots/README.md` — screenshot gallery with captions for the network design, configuration and lab-testing evidence.
- `../README.md` — repository overview.

Open the `.pkt` file with Cisco Packet Tracer. The security testing described in this document was performed only in a controlled, authorised lab environment.

## 7. Contributors and acknowledgement

This was a collaborative project completed by a team of five students. All team members contributed equally to the overall coursework. The network design, implementation, vulnerability assessment, security testing and written documentation represent the team's combined work.

We acknowledge and thank every member of the group for their contribution and collaboration.

---

*This document is a concise portfolio summary of the coursework report. It is not a replacement for the original academic submission.*

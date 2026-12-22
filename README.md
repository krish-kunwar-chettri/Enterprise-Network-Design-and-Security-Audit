# Enterprise Network Design and Security Audit

A collaborative enterprise networking and security assessment project for a simulated three-floor organisation, MSS Ltd.

![Multi-floor enterprise network topology](screenshots/network-topology.png)

## Project Overview

This project involved designing, implementing and security-auditing a Local Area Network (LAN) for 60 workstations across three departments:

| Department | Floor | Workstations |
|---|---:|---:|
| Marketing | 1 | 20 |
| Sales | 2 | 25 |
| General Support | 3 | 15 |
| **Total** | | **60** |

The aim was to develop a secure, scalable and cost-effective network that supports departmental separation while allowing controlled access to shared company services.

## Network Design

The proposed solution uses a hierarchical star architecture with a central Layer 3 switching layer.

- Departmental VLAN segmentation and inter-VLAN routing.
- Extended Access Control Lists (ACLs) to restrict unauthorised traffic.
- Cat6a horizontal cabling and an OM4 fibre-optic backbone.
- Virtualised server infrastructure.
- Redundancy and backup measures, including UPS, RAID, database replication and internet failover.
- Layer 2 protections including port security, DHCP Snooping and Dynamic ARP Inspection.

The addressing plan separates management, user, server and guest networks. See the [project documentation](docs/PROJECT_DOCUMENTATION.md) for the design summary.

## Security Assessment

A controlled lab environment was used to assess selected vulnerabilities and demonstrate security testing techniques.

| Tool | Use in the project | Evidence |
|---|---|---|
| Nmap | Network reconnaissance and service enumeration | [Screenshot](screenshots/nmap-service-enumeration.png) |
| Metasploit Framework | Validation of known vulnerabilities on lab targets | [vsftpd test](screenshots/metasploit-vsftpd-validation.png) · [privileged access evidence](screenshots/metasploit-root-access-validation.png) |
| Nikto | Web server security assessment | [Screenshot](screenshots/nikto-web-server-assessment.png) |
| Wireshark | Network traffic inspection | Described in the project report |
| VyOS | Firewall configuration and traffic filtering | [Screenshot](screenshots/vyos-firewall-rules.png) |

### Key Findings

1. An unassigned VLAN remained active on backbone trunk links.
2. The guest network ACL did not block all RFC 1918 private address ranges.
3. Encryption for internal web and database traffic was not explicitly specified.
4. Unused switch ports remained assigned to the default VLAN.
5. A simulated Windows endpoint was exposed to legacy SMBv1 / missing MS17-010 patch risks.

### Remediation

The proposed improvements included VLAN pruning, stronger guest ACL restrictions, encrypted protocols such as HTTPS and SFTP, a dedicated parking VLAN for unused ports, Windows security patching, disabling SMBv1 and firewall restrictions on unnecessary traffic.

## Project Evidence

| Area | Evidence |
|---|---|
| Network topology | [View topology](screenshots/network-topology.png) |
| Departmental access control | [View ACL configuration](screenshots/departmental-acl-configuration.png) |
| Trunk security | [View VLAN trunk verification](screenshots/trunk-vlan-verification.png) |
| Web assessment | [View Nikto results](screenshots/nikto-web-server-assessment.png) |
| Firewall | [View VyOS rules](screenshots/vyos-firewall-rules.png) |

See the [complete screenshot gallery](screenshots/README.md) for all selected evidence and captions.

## Repository Contents

- [Cisco Packet Tracer simulation](packet-tracer/Combined-Floors-Topology.pkt) — open with Cisco Packet Tracer.
- [Project documentation](docs/PROJECT_DOCUMENTATION.md) — concise design, implementation, assessment and remediation summary.
- [Screenshot gallery](screenshots/README.md) — selected visual evidence from the coursework report.

## Contributors

This project was completed collaboratively by five students as part of the CST4562 coursework at Middlesex University.

All team members contributed equally to the planning, network design, implementation, vulnerability assessment, security testing and documentation. We acknowledge and appreciate the collective effort and contributions of every team member.

## Academic Context

- **Module:** CST4562
- **Institution:** Middlesex University
- **Project:** Multi-Floor Enterprise Network Design and Security Audit
- **Year:** 2026

---

*Penetration-testing activities documented here were conducted in a controlled, authorised coursework lab using simulated or intentionally vulnerable targets.*

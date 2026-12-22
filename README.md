# Enterprise Network Design and Security Audit

A multi-floor enterprise network design, implementation and security assessment project developed for a simulated organisation, MSS Ltd.

## Project Overview

This project focuses on designing and implementing a secure, scalable and cost-effective enterprise Local Area Network (LAN).

The proposed network supports 60 workstations distributed across three departments and three floors:

- Marketing — 20 workstations
- Sales — 25 workstations
- General Support — 15 workstations

The project also involved evaluating network vulnerabilities, conducting penetration testing and proposing appropriate security remediation measures.

## Network Topology

The proposed network uses a hierarchical star architecture with departmental segmentation and a central Layer 3 switching layer.

![Multi-floor enterprise network topology](screenshots/network-topology.png)

## Network Architecture

The proposed network incorporates:

- Hierarchical Star topology.
- Departmental VLAN segmentation.
- Inter-VLAN routing using a Layer 3 switch.
- Extended Access Control Lists (ACLs).
- Cat6a horizontal cabling and an OM4 fibre-optic backbone.
- Virtualised server infrastructure.
- Network redundancy and backup mechanisms.

## Security Assessment

The simulated network environment was assessed using several security tools:

| Tool | Purpose |
|---|---|
| Nmap | Network reconnaissance and service enumeration |
| Metasploit Framework | Exploitation and vulnerability validation |
| Nikto | Web server security assessment |
| Wireshark | Network traffic inspection |
| VyOS | Firewall configuration and traffic filtering |

## Key Vulnerabilities Identified

The assessment identified five vulnerabilities:

1. Unassigned VLANs remaining active on backbone trunks.
2. Incomplete private IP range restrictions in the guest network ACL.
3. Unencrypted internal network communications.
4. Unused switch ports assigned to the default VLAN.
5. Unpatched Windows endpoints with SMBv1 exposure.

## Security Improvements

Recommended remediation measures included:

- Removing unused VLANs from trunk links.
- Strengthening guest network ACL restrictions.
- Enforcing encrypted communication protocols.
- Introducing a dedicated Blackhole VLAN for unused ports.
- Applying Windows security patches and disabling SMBv1.
- Implementing firewall restrictions against unnecessary traffic.

## Project Documentation

See [the concise project documentation](docs/PROJECT_DOCUMENTATION.md) for the network design, implementation approach, testing tools, findings and remediation summary.

## Project Files

- [Cisco Packet Tracer simulation](packet-tracer/Combined-Floors-Topology.pkt) — open with Cisco Packet Tracer.
- [Screenshot gallery](screenshots/README.md) — selected topology, configuration and security-testing evidence.

## Contributors

This project was completed collaboratively by five students as part of the CST4562 coursework at Middlesex University.

All team members contributed equally to the planning, network design, implementation, vulnerability assessment, security testing and documentation.

We acknowledge and appreciate the collective effort and contributions of every team member.

## Academic Context

- **Module:** CST4562
- **Institution:** Middlesex University
- **Project:** Multi-Floor Enterprise Network Design and Security Audit
- **Year:** 2026

# IP/MPLS Backbone & Network Security Lab

![GNS3](https://img.shields.io/badge/Environment-GNS3-007ACC?style=flat-square)
![Cisco](https://img.shields.io/badge/Networking-Cisco%20IOS-1BA0D7?style=flat-square)
![MPLS](https://img.shields.io/badge/Core-IP%2FMPLS%20%2F%20L3VPN-2E8B57?style=flat-square)
![Security](https://img.shields.io/badge/Security-pfSense%20%2F%20AAA-212121?style=flat-square)
![Monitoring](https://img.shields.io/badge/Monitoring-Zabbix-D40000?style=flat-square)

A multi-site enterprise and service-provider network laboratory designed and implemented using **GNS3**. The project combines an IP/MPLS backbone, VRF-based L3VPN segmentation, campus network redundancy, centralized AAA authentication, firewall high availability, DMZ architecture, and infrastructure monitoring.

> **Academic Project:** TEK-UP University — 2025–2026  
> **Technical Report:** [Download the full project report (PDF)](reports/Rapport_Projet%20_Ramzi%20Ben%20romdhane.pdf)

---

## Project Overview

The objective is to design, deploy, secure, and validate a simulated enterprise network connecting a headquarters site and two remote branches through an IP/MPLS service-provider backbone.

The project is organized around four main components:

- **IP/MPLS Backbone:** OSPF, LDP, MP-BGP VPNv4, and VRF-based L3VPN.
- **Enterprise Network:** VLAN segmentation, inter-VLAN routing, DHCP, EtherChannel, and HSRP.
- **Network Security:** Redundant pfSense firewalls, CARP, DMZ segmentation, and centralized FreeRADIUS authentication.
- **Monitoring:** Zabbix infrastructure monitoring, network discovery, availability checks, and alert management.

## Network Architecture

The GNS3 environment integrates the provider core, headquarters, remote branches, management services, and perimeter security infrastructure.

![Complete GNS3 Network Topology](Screenshhots/Topologie_finale.png)

*Figure 1 — Complete multi-site network architecture simulated in GNS3.*

### Main Components

| Component | Technologies | Purpose |
|---|---|---|
| Provider Backbone | Cisco IOS, OSPF, MPLS, LDP | Core transport and label switching |
| Provider Edge | MP-BGP VPNv4, VRF, RD/RT | Customer routing and VPN isolation |
| Campus Network | VLANs, HSRP, EtherChannel | Segmentation and gateway redundancy |
| Branch Connectivity | CE/PE routing, OSPF | Multi-site network integration |
| Perimeter Security | pfSense, CARP, FRR | Firewalling and high availability |
| DMZ | SMTP, WWW, DNS | Segregation of shared services |
| Centralized AAA | FreeRADIUS | Network device authentication |
| Monitoring | Zabbix, SNMP | Infrastructure visibility and alerting |

## Key Implementations

### 1. IP/MPLS Backbone & L3VPN

Implemented a provider backbone using:

- **OSPF:** Internal routing and loopback reachability.
- **LDP:** Distribution of MPLS labels and LSP establishment.
- **MP-BGP VPNv4:** Exchange of customer VPN routes between PE routers.
- **VRF:** Logical separation of customer routing tables.
- **ECMP:** Redundant equal-cost paths through the provider core.
- **PHP:** Penultimate Hop Popping for label processing.

The customer VRF `SSIR` uses Route Distinguisher `100:1` to support isolated routing across the provider network.

### 2. Enterprise Network & Redundancy

- VLAN segmentation for data and management networks.
- Layer 3 inter-VLAN routing.
- HSRP for default gateway redundancy.
- EtherChannel for link aggregation.
- Connectivity between headquarters and remote branches.

### 3. Network Security & High Availability

- Deployment of two pfSense firewalls.
- CARP virtual IP for firewall redundancy.
- FRR OSPF integration.
- DMZ segmentation for SMTP, web, and DNS services.
- Stateful firewall policies for traffic filtering.
- Centralized AAA authentication using FreeRADIUS.
- SSH administrative access restrictions documented in the project report.

### 4. Infrastructure Monitoring

Zabbix provides centralized monitoring of the simulated infrastructure:

- Network device discovery.
- ICMP availability monitoring.
- Dashboard-based infrastructure visibility.
- Alert generation and recovery tracking.
- Monitoring connectivity across headquarters and remote branches.

## Validation & Results

The infrastructure was validated through routing, forwarding, redundancy, authentication, and monitoring checks.

| Validation Area | Expected Result |
|---|---|
| OSPF | Operational routing adjacencies |
| MPLS / LDP | Established label distribution sessions |
| MP-BGP VPNv4 | Exchange of customer VPN routes |
| VRF | Isolated customer routing tables |
| ECMP | Multiple equal-cost paths across the core |
| HSRP | Active/Standby gateway redundancy |
| CARP | MASTER/BACKUP firewall roles |
| FreeRADIUS | Successful centralized authentication |
| Zabbix | Device discovery and availability monitoring |

### MPLS Connectivity Validation

![MPLS Traceroute](Screenshhots/PE1_traceroute%202.2.2.2%20source%201.1.1.1.png)

*Figure 2 — MPLS traceroute demonstrating the path between provider edge routers.*

### Network Monitoring

![Zabbix Dashboard](Screenshhots/dashboard_zabbix.png)

*Figure 3 — Zabbix dashboard providing centralized network monitoring.*

## Technologies & Tools

| Domain | Technologies |
|---|---|
| Network Simulation | GNS3, Dynamips, QEMU |
| Routing | OSPF, MP-BGP, FRR |
| MPLS | MPLS, LDP, L3VPN, VRF, VPNv4 |
| Switching | VLAN, HSRP, EtherChannel |
| Network Security | pfSense, CARP, Firewall Rules, DMZ |
| Authentication | FreeRADIUS, AAA, SSH |
| Monitoring | Zabbix, SNMP, Syslog, NTP |
| Operating Systems | Cisco IOS, Ubuntu, Kali Linux |

## Repository Structure

```text
IP-MPLS-Backbone-Network-Security/
├── README.md
├── configurations/
│   └── README.md
├── reports/
│   └── Rapport_Projet _Ramzi Ben romdhane.pdf
└── Screenshhots/
    └── ...
```

The `Screenshhots/` directory contains additional topology diagrams, configuration evidence, CLI outputs, firewall screenshots, and monitoring results.

For the complete implementation details and technical evidence, refer to the academic report.

## Skills Demonstrated

- Service Provider Network Architecture
- IP/MPLS Backbone Design and L3VPN
- Advanced Routing and Switching
- Network Segmentation and High Availability
- Firewall Architecture and DMZ Design
- Centralized AAA and Network Access Control
- Network Monitoring and Troubleshooting
- Technical Documentation and Infrastructure Validation

## Disclaimer

This project was developed exclusively in an isolated GNS3 academic laboratory for educational and portfolio purposes.

All network devices, IP addresses, and configurations belong to a simulated environment. No production infrastructure or third-party network was accessed or modified.

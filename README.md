# IP/MPLS Backbone & Network Security Lab

![Environment](https://img.shields.io/badge/Lab-GNS3-007ACC?style=flat-square)
![Platform](https://img.shields.io/badge/Routing-Cisco%20IOS-1BA0D7?style=flat-square)
![MPLS](https://img.shields.io/badge/Core-MPLS%20%2F%20L3VPN-2E8B57?style=flat-square)
![Routing](https://img.shields.io/badge/IGP%2FEGP-OSPF%20%2F%20MP--BGP-4B5563?style=flat-square)
![Firewall](https://img.shields.io/badge/Firewall-pfSense%20%2F%20CARP-212121?style=flat-square)
![AAA](https://img.shields.io/badge/AAA-FreeRADIUS-8B5CF6?style=flat-square)
![Monitoring](https://img.shields.io/badge/Monitoring-Zabbix-D40000?style=flat-square)

An academic multi-site enterprise and service-provider network laboratory implementing an **IP/MPLS backbone**, **VRF-based L3VPN segmentation**, **Layer 2/3 campus redundancy**, **centralized AAA authentication**, **redundant pfSense firewalls with a DMZ**, and **Zabbix infrastructure monitoring**.

> **Academic Report (Primary Source):** [Rapport_Projet _Ramzi Ben romdhane.pdf](reports/Rapport_Projet%20_Ramzi%20Ben%20romdhane.pdf) (in French, TEK-UP, 2025–2026)

---

## 1. Project Overview

This project designs, simulates, and secures a multi-site IP/MPLS infrastructure modeled on Next Generation Network (NGN) architectural layers (access, transport, control, and services). Built and validated entirely in **GNS3**, the lab progresses through four phases:

1. **IP/MPLS Backbone & L3VPN:** Deployment of provider (`P`), provider edge (`PE`), and customer edge (`CE`) routers using OSPF, LDP, MP-BGP (VPNv4), and VRF isolation (`SSIR`).
2. **Multi-Site Campus & Branch Infrastructure:** Segmentation with VLANs at HQ (`Siège`) and remote branches (`Branch1`, `Branch2`), Layer 3 switching, DHCP, EtherChannel aggregation, and **HSRP** first-hop redundancy.
3. **Centralized Management, AAA & Monitoring:** Dedicated management VLAN (`VLAN 20`), **FreeRADIUS** centralized authentication with local fallback, VTY SSH access control (documented in the report), and **Zabbix** monitoring (alongside SNMPv3, Syslog, and NTP configurations documented in the report).
4. **Perimeter Security & DMZ:** Insertion of two **pfSense** firewalls using **FRR OSPF** and **CARP** high availability protecting a shared DMZ segment hosting SMTP, WWW, and DNS servers.

---

## 2. Network Architecture

The infrastructure interconnects a dual-homed headquarters site (`Siège`) and two remote branches (`Branch1`, `Branch2`) across an IP/MPLS core (`10.1.1.0/24`). Management and monitoring services attach through `Cloud1` into the dedicated management plane (`VLAN 20`), while a shared DMZ switch (`SW-DMZ`) connects to both pfSense firewalls.

![Complete GNS3 Network Topology](Screenshhots/Topologie_finale.png)
*Figure 1: Complete GNS3 lab topology integrating the IP/MPLS core, HQ distribution/access layers, remote branches, dual pfSense firewalls, DMZ, and management VMs.*

### Logical Flow Overview

```mermaid
flowchart TB
    subgraph HQ["HQ Site (Siège)"]
        PC1["PC1 / PC2 (VLAN 10, 15)"] --> SW["SW1 / SW2 (L2 Access)"]
        SW --> FED1["Federateur1 (L3 / HSRP Active)"]
        SW --> FED2["Federateur2 (L3 / HSRP Standby)"]
        FED1 <-->|"EtherChannel / VLAN 30"| FED2
    end

    subgraph MGMT["Management VLAN 20 (Cloud1)"]
        ADM["ADMIN1 / ADMIN2"]
        RAD["FreeRADIUS (172.16.20.200)"]
        ZBX["Zabbix (172.16.20.250)"]
    end

    subgraph SEC["Firewall & DMZ Layer"]
        FW1["pfSense-1 (CARP MASTER)"]
        FW2["pfSense-2 (CARP BACKUP)"]
        DMZ["DMZ 172.16.255.0/25\n(CARP VIP 172.16.255.1)"]
        FW1 --- DMZ
        FW2 --- DMZ
    end

    subgraph CORE["IP/MPLS Backbone (10.1.1.0/24)"]
        CE11["CE11"] --- PE1["PE1 (1.1.1.1)"]
        CE21["CE21"] --- PE1
        PE1 --- P1["P1 (3.3.3.3)"]
        PE1 --- P2["P2 (4.4.4.4)"]
        P1 --- P2
        P1 --- PE2["PE2 (2.2.2.2)"]
        P2 --- PE2
    end

    subgraph BR["Remote Branches"]
        PE2 --- CE12["CE12 (Branch1)"] --- SW3["SW3 / PC4"]
        PE2 --- CE22["CE22 (Branch2)"] --- SW4["SW4 / PC3"]
    end

    FED1 --- FW1 --- CE11
    FED2 --- FW2 --- CE21
    MGMT --- FED1
    MGMT --- FED2
    MGMT --- FW1
    MGMT --- FW2
```

### Core Backbone Topology

![IP/MPLS Backbone Core Topology](Screenshhots/Topologie%20compl%C3%A8te%20du%20r%C3%A9seau.png)
*Figure 2: IP/MPLS backbone core topology showing the full-mesh/redundant links between PE1, PE2, P1, P2, and the four CE attachments.*

### Firewall & DMZ Interconnect

![Firewall and DMZ Topology](Screenshhots/TOPOLOGIE_Firewall.png)
*Figure 3: Detailed view of the dual pfSense insertion between the HQ distribution switches (Federateur1/2), CE routers (CE11/CE21), the shared DMZ switch (`SW-DMZ`), and `Cloud1`.*

### Router and Device Roles

| Device(s) | Role | Key Responsibilities |
| :--- | :--- | :--- |
| **P1 (`3.3.3.3`), P2 (`4.4.4.4`)** | Provider Core (`LSR`) | Forward packets purely by MPLS label switching (PHP / swap). Unaware of customer VRFs or VPN routes. Run OSPF + LDP only. |
| **PE1 (`1.1.1.1`), PE2 (`2.2.2.2`)** | Provider Edge (`LER`) | Border between the MPLS cloud and customer sites. Push/pop labels, host VRF `SSIR` (`RD 100:1`), and exchange VPNv4 routes via MP-BGP (iBGP). |
| **CE11, CE21, CE12, CE22** | Customer Edge | Connect HQ (`CE11`, `CE21`) and remote sites (`CE12` Branch1, `CE22` Branch2) to the PE routers using standard IP routing (OSPF). Unaware of MPLS. |
| **Federateur1, Federateur2** | HQ L3 Distribution | Inter-VLAN routing (SVIs for VLANs 10, 15, 20), DHCP (report), EtherChannel trunk with VLAN 30 (report), and **HSRP** gateway redundancy. |
| **SW1, SW2, SW3, SW4** | L2 Access Switches | Connect end-user stations (`PC1–PC4`) at HQ (`SW1`, `SW2`), Branch1 (`SW3`), and Branch2 (`SW4`) over VLAN/trunk links. |
| **pfSense-1, pfSense-2** | HA Firewalls | Traffic filtering across WAN, LAN, DMZ, MGMT, and INTERNET interfaces; FRR OSPF routing; **CARP** redundancy on the DMZ VIP (`172.16.255.1/25`). |
| **DMZ VM (`172.16.255.0/25`)** | Shared Services Zone | Documented in the report to host SMTP (`.10`), WWW (`.20`), and DNS (`.30`) behind the CARP VIP (`172.16.255.1`). |
| **FreeRADIUS / Zabbix / ADMIN1–2** | Management Plane (`VLAN 20`) | Centralized authentication (`172.16.20.200`), monitoring (`172.16.20.250`), and administrative workstations (`172.16.20.100`, `172.16.20.150`). |

### Control Plane vs. Data Plane in MPLS/VPN

- **Control Plane:**
  - **OSPF** establishes IP reachability across backbone links and router loopbacks (`1.1.1.1`–`4.4.4.4`).
  - **LDP** binds transport labels to OSPF-learned loopback/infrastructure prefixes and distributes them between neighboring LSRs/LERs.
  - **MP-BGP (VPNv4)** exchanges customer prefixes between `PE1` and `PE2`, prepending a **Route Distinguisher (`RD 100:1`)** for uniqueness and **Route Targets (`RT`)** for VRF import/export control.
- **Data Plane:**
  - **VRF (`SSIR`)** isolates customer routing tables on each PE router.
  - Forwarded VPN packets traverse the core using MPLS **label switching** (transport outer label swapped/popped at P routers via Penultimate Hop Popping; VPN inner label identifying the egress VRF at the remote PE).

---

## 3. Technologies and Components

| Category | Technologies Implemented / Documented | Notes |
| :--- | :--- | :--- |
| **MPLS & L3VPN** | MPLS, LDP, MP-BGP (VPNv4), VRF (`SSIR`, `RD 100:1`) | Verified via Cisco IOS CLI outputs on PE1, PE2, P1, P2. |
| **Routing** | OSPF (core underlay, HQ/branch links, FRR OSPF on pfSense) | Backbone ECMP verified between PE1 and PE2 via P1 and P2. |
| **Redundancy & Aggregation** | **HSRP** (Cisco L3 distribution switches), **CARP** (pfSense firewalls), EtherChannel (report) | HSRP provides campus default-gateway redundancy; CARP provides firewall VIP failover on DMZ. |
| **Network Security** | pfSense stateful firewall rules, VTY SSH ACLs (report), AAA / FreeRADIUS, DMZ segmentation, Snort inline IPS (report) | Snort IPS and VTY ACLs are documented in the PDF report; no Snort capture is included in the repository. |
| **Monitoring & Services** | **Zabbix** (discovery, ICMP checks, dashboards, alerts), SNMPv3 / Syslog / NTP (report), DHCP (report) | SNMPv3, Syslog, NTP, and DHCP configs appear in the report without standalone CLI output screenshots. |
| **Infrastructure & Simulation** | GNS3 (Dynamips / QEMU), Cisco IOS routers & switches, pfSense Community Edition, Ubuntu VMs (FreeRADIUS, Zabbix), Kali Linux (`ADMIN1`), Ubuntu (`ADMIN2`), VPCS (`PC1–PC4`) | Executed in an isolated academic lab environment. |

---

## 4. MPLS Backbone Implementation

### Core Addressing Plan (Verified)

| Router | Loopback0 (Router ID) | Core / Access Interfaces |
| :--- | :--- | :--- |
| **PE1** | `1.1.1.1/32` | `e0/0` → P1 (`10.1.1.0/30`), `e0/1` → P2 (`10.1.1.4/30`), `e0/2` → CE11 (`192.168.1.0/30`), `e0/3` → CE21 (`192.168.1.4/30`) |
| **PE2** | `2.2.2.2/32` | `e0/0` → P2 (`10.1.1.8/30`), `e0/1` → P1 (`10.1.1.12/30`), `e0/2` → CE12 (`192.168.1.8/30`), `e0/3` → CE22 (`192.168.1.12/30`) |
| **P1** | `3.3.3.3/32` | `e0/0` → P2 (`10.1.1.21`), `e0/1` → PE1 (`10.1.1.2`), `e0/2` → PE2 (`10.1.1.14`) |
| **P2** | `4.4.4.4/32` | `e0/0` → P1 (`10.1.1.22`), `e0/1` → PE2 (`10.1.1.10`), `e0/2` → PE1 (`10.1.1.6`) |

### OSPF Underlay Routing

All backbone routers establish `FULL` OSPF adjacencies over their point-to-point/core interfaces, providing equal-cost paths between `PE1` (`1.1.1.1`) and `PE2` (`2.2.2.2`) across `P1` and `P2` (cost `21`).

| P1 OSPF Neighbors | PE1 OSPF Neighbors |
| :---: | :---: |
| ![P1 OSPF Neighbors](Screenshhots/P1_show%20ip_ospf%20neighbor.png) | ![PE1 OSPF Neighbors](Screenshhots/PE1_show%20ip%20ospf%20neighbor.png) |

![PE1 OSPF Routing Table](Screenshhots/PE1_show%20ip%20route%20ospf.png)
*Figure 4: PE1 OSPF routing table showing ECMP next-hops (`10.1.1.2` via P1 and `10.1.1.6` via P2) to reach PE2 (`2.2.2.2/32`).*

### LDP Neighbor Establishment & Label Forwarding

LDP runs across all PE–P and P–P links (`State: Oper`), binding labels over TCP port `646` to establish Label Switched Paths (LSPs). Core routers (`P1`, `P2`) perform **Penultimate Hop Popping (PHP)** (`Pop Label`) toward directly adjacent PE loopbacks, while `PE1` and `PE2` impose outgoing transport labels (`19`/`20` on PE1 toward `2.2.2.2/32`).

| P1 LDP Neighbors | PE1 LDP Neighbors |
| :---: | :---: |
| ![P1 LDP Neighbors](Screenshhots/P1_show%20mpls%20ldp%20neighbor.png) | ![PE1 LDP Neighbors](Screenshhots/PE1_show%20mpls%20ldp%20neighbor.png) |

| P1 MPLS Forwarding Table (LFIB) | PE1 MPLS Forwarding Table (LFIB) |
| :---: | :---: |
| ![P1 MPLS Forwarding Table](Screenshhots/P1_show%20mpls%20forwarding-table.png) | ![PE1 MPLS Forwarding Table](Screenshhots/PE1_show%20mpls%20forwarding-table.png) |

### MP-BGP VPNv4 Exchange & VRF `SSIR` Segmentation

`PE1` and `PE2` exchange customer prefixes for VRF **`SSIR`** using MP-BGP VPNv4 with Route Distinguisher **`100:1`**. Each PE installs only the remote customer subnet into its VRF routing table (`192.168.1.8/30` via `2.2.2.2` on PE1; `192.168.1.0/30` via `1.1.1.1` on PE2), keeping tenant routes separated from the global routing table.

| PE1 BGP VPNv4 Table (`vrf SSIR`) | PE2 BGP VPNv4 Table (`vrf SSIR`) |
| :---: | :---: |
| ![PE1 BGP VPNv4 SSIR](Screenshhots/PE1Show%20ip%20bgp%20vpnv4%20vrf%20SSIR.png) | ![PE2 BGP VPNv4 SSIR](Screenshhots/PE2_Show%20ip%20bgp%20vpnv4%20vrf%20SSIR.png) |

| PE1 VRF `SSIR` Routing Table | PE2 VRF `SSIR` Routing Table |
| :---: | :---: |
| ![PE1 VRF SSIR Routes](Screenshhots/PE1_Show%20ip%20route%20vrf%20SSIR.png) | ![PE2 VRF SSIR Routes](Screenshhots/PE2_Show%20ip%20route%20vrf%20SSIR.png) |

### End-to-End Label Switching Validation

Ping tests from `PE1` confirm `100%` reachability to all backbone loopbacks (`2.2.2.2`, `3.3.3.3`, `4.4.4.4`). The traceroute from `1.1.1.1` to `2.2.2.2` directly confirms ECMP MPLS label imposition at hop 1 (`Label 19` via `10.1.1.2` / `Label 20` via `10.1.1.6`) and PHP label removal before reaching hop 2 (`10.1.1.9` / `10.1.1.13`).

| Loopback Reachability (`PE1`) | MPLS Traceroute (`1.1.1.1` → `2.2.2.2`) |
| :---: | :---: |
| ![PE1 Loopback Pings](Screenshhots/PE1ping%20the%20loopbak%20addresses.png) | ![PE1 MPLS Traceroute](Screenshhots/PE1_traceroute%202.2.2.2%20source%201.1.1.1.png) |

---

## 5. Network Security and High Availability

### Campus VLAN Segmentation & HSRP Redundancy

At HQ (`Siège`), traffic is segmented into **VLAN 10** (`172.16.10.0/24`, DATA1), **VLAN 15** (`172.16.15.0/24`, DATA2), **VLAN 20** (`172.16.20.0/24`, Management), and **VLAN 30** (`192.168.1.44/30`, inter-distributor link over EtherChannel, documented in the report with OSPF cost `3000`).

First-hop gateway redundancy on the Cisco Layer 3 distribution switches uses **HSRP** (distinct from CARP on the firewalls):

- **Active:** `Federateur1` (priority `110`, preempt enabled, `.2` on each VLAN).
- **Standby:** `Federateur2` (priority `100`, preempt enabled, `.3` on each VLAN).
- **Virtual IPs:** `172.16.10.1` (VLAN 10), `172.16.15.1` (VLAN 15), and `172.16.20.252` (VLAN 20).

| Federateur1 (`Active`) | Federateur2 (`Standby`) |
| :---: | :---: |
| ![Federateur1 HSRP](Screenshhots/Federateur1_show_standby_brieff.png) | ![Federateur2 HSRP](Screenshhots/Federateur2show_standby_brief.png) |

### Dual pfSense Firewalls, CARP HA & DMZ Segmentation

Two **pfSense Community Edition** firewalls sit symmetrically between the HQ distribution switches and the CE routers (`pfSense-1` between `Federateur1` and `CE11`; `pfSense-2` between `Federateur2` and `CE21`). Both participate in OSPF via the **FRR** package (`Services / FRR / OSPF`).

**Firewall Interface Addressing (Verified from GUI captures):**

| Interface | `pfSense-1` (MASTER) | `pfSense-2` (BACKUP) | Role / Connected Segment |
| :--- | :--- | :--- | :--- |
| **WAN** | `192.168.1.37` | `192.168.1.41` | Transit toward `Federateur1` (`192.168.1.38`) / `Federateur2` (`192.168.1.42`) |
| **LAN** | `192.168.1.29` | `192.168.1.33` | Transit toward `CE11` / `CE21` |
| **DMZ** | `172.16.255.2` | `172.16.255.3` | Shared `SW-DMZ` (`172.16.255.0/25`); **CARP VIP `172.16.255.1/25`** |
| **MGMT** | `172.16.20.254` | `172.16.20.253` | Management VLAN (`VLAN 20`) |
| **INTERNET** | `192.168.202.129` | `192.168.202.130` | Lab NAT / DHCP uplink (`Cloud1`) |

> **HSRP vs. CARP:** **HSRP** operates strictly between Cisco Layer 3 switches (`Federateur1`/`Federateur2`) to provide a virtual default gateway for campus VLANs. **CARP** (Common Address Redundancy Protocol) operates between `pfSense-1` and `pfSense-2` to float the shared DMZ gateway VIP (`172.16.255.1/25`).

| pfSense-1 Interfaces | pfSense-1 CARP (`MASTER`) | pfSense-2 CARP (`BACKUP`) |
| :---: | :---: | :---: |
| ![pfSense-1 Interfaces](Screenshhots/interfaces_FW1.png) | ![pfSense-1 CARP MASTER](Screenshhots/CARP%C3%A7MASTER_OSPF.png) | ![pfSense-2 CARP BACKUP](Screenshhots/FW2_CARP.png) |

| pfSense-1 FRR OSPF Configuration | pfSense-1 Gateways |
| :---: | :---: |
| ![pfSense-1 FRR OSPF](Screenshhots/FW1_OSPF.png) | ![pfSense-1 Gateways](Screenshhots/Routing_FW1.png) |

### Firewall Rules & DMZ Policy

The report defines a DMZ hosting **SMTP** (`172.16.255.10/25`, TCP 25), **WWW** (`172.16.255.20/25`, TCP 80/443), and **DNS** (`172.16.255.30/25`, UDP/TCP 53), with HQ/Branch access to the DMZ and administrative access from `ADMIN1` (`172.16.20.100`) and `ADMIN2` (`172.16.20.150`).

| pfSense-1 WAN Rules | pfSense-1 LAN Rules |
| :---: | :---: |
| ![pfSense-1 WAN Rules](Screenshhots/FW1_rules_WAN.png) | ![pfSense-1 LAN Rules](Screenshhots/FW1_LAN.png) |

| pfSense-1 DMZ Rules | pfSense-2 DMZ Rules |
| :---: | :---: |
| ![pfSense-1 DMZ Rules](Screenshhots/FW1_rules_DMZ.png) | ![pfSense-2 DMZ Rules](Screenshhots/FW2_DMZ.png) |

*Note:* The captured firewall GUI screenshots reflect lab-in-progress rules (for example, default `allow LAN to any` rules remain enabled on LAN, and `pfSense-1` DMZ rules list `IGMP` rather than `ICMP`, while `pfSense-2` lists `ICMP` with a minor subnet typo on one rule). The **Snort inline IPS** configuration described in Chapter 4.8 of the report is not accompanied by a screenshot in the repository.

### Centralized AAA with FreeRADIUS

Centralized administrative access uses **FreeRADIUS** at `172.16.20.200` (Management VLAN 20) over UDP `1812`/`1813` with local fallback accounts and VTY SSH access restricted via `ACL_ADMIN` (documented in the report).

- **Authentication:** Verified via Cisco IOS `test aaa group radius` across HQ (`Federateur1`, `Federateur2`, `SW1`, `SW2`) and remote branch (`SW3`, `SW4`, `Branch2`) devices.
- **Authorization:** The report documents returning privilege level 15 (`shell:priv-lvl=15`) via RADIUS AVPair; local screenshots confirm authentication success (`User was successfully authenticated.`).
- **Accounting:** Included in the report's reference IOS configuration snippet (`aaa accounting exec default start-stop group radius`), but no accounting logs or server-side records are present in the repository.

> **Security Hygiene Note:** No shared secrets, SNMP credentials, or passwords are included in this README. The screenshot `radius_test_VPN_security.png` is intentionally omitted here because it displays a plaintext lab shared secret.

| HQ AAA Test (`Federateur1`) | Branch2 AAA Test (`Branch2`) |
| :---: | :---: |
| ![Federateur1 AAA Test](Screenshhots/federateur1_test_AAA.png) | ![Branch2 AAA Test](Screenshhots/Branch2_test_AAA.png) |

---

## 6. Network Monitoring

Infrastructure monitoring is deployed on **Zabbix** (`172.16.20.250`) in Management VLAN 20. Both HQ and remote branch devices reach the Zabbix server across the MPLS backbone, and reverse ICMP reachability from Zabbix confirms bidirectional connectivity for polling. SNMPv3, Syslog (`local7`, `warning`), and NTP configuration templates are documented in the academic report.

### Bidirectional Connectivity to Zabbix

| HQ (`Federateur1` → Zabbix) | Branch2 (`SW4` → Zabbix) | Reverse (`Zabbix` → `Federateur2`) |
| :---: | :---: | :---: |
| ![Federateur1 ping Zabbix](Screenshhots/Federateur1_ping_zabbix.png) | ![SW4 ping Zabbix](Screenshhots/SW4_ping_zabbix.png) | ![Zabbix ping Federateur2](Screenshhots/zabbix%20ping_federateur2.png) |

### Discovery, Dashboard & Alert History

The Zabbix discovery rule **`Scan LAN SOC`** detected 16 devices across VLANs 10, 15, and 20 (including `Federateur1`, `Federateu2`, `SW1`/`SW2` management IPs, `radius`, and the Zabbix host itself). The global dashboard tracks host availability and problem severity, while the event log confirms automatic alert recovery after transient lab link flaps.

![Zabbix Global Dashboard](Screenshhots/dashboard_zabbix.png)
*Figure 5: Zabbix Global View dashboard displaying 17 monitored hosts (1 available, 16 unknown at capture time), throughput (`2.86 values/s`), and active severity counts.*

| Network Discovery (`Scan LAN SOC`) | Resolved & Active Alerts |
| :---: | :---: |
| ![Zabbix Discovery](Screenshhots/zabbix_discovery.png) | ![Zabbix Resolved Alerts](Screenshhots/Alerts_zabbix_resolved.png) |

---

## 7. Validation and Testing

| Test | Objective | Evidence |
| :--- | :--- | :--- |
| **OSPF Neighbors** | Validate `FULL` routing adjacencies across PE and P routers | [P1](Screenshhots/P1_show%20ip_ospf%20neighbor.png), [P2](Screenshhots/P2_show%20ip_ospf%20neighbor.png), [PE1](Screenshhots/PE1_show%20ip%20ospf%20neighbor.png), [PE2](Screenshhots/PE2_show%20ip_ospf%20neighbor.png) |
| **MPLS LDP Neighbors** | Validate operational LDP label distribution sessions | [P1](Screenshhots/P1_show%20mpls%20ldp%20neighbor.png), [P2](Screenshhots/P2_show%20mpls%20ldp%20neighbor.png), [PE1](Screenshhots/PE1_show%20mpls%20ldp%20neighbor.png), [PE2](Screenshhots/PE2_show%20mpls%20ldp%20neighbor.png) |
| **MPLS Forwarding (LFIB)** | Verify label imposition, ECMP, and PHP (`Pop Label`) | [P1](Screenshhots/P1_show%20mpls%20forwarding-table.png), [P2](Screenshhots/P2_show%20mpls%20forwarding-table.png), [PE1](Screenshhots/PE1_show%20mpls%20forwarding-table.png), [PE2](Screenshhots/PE2_show%20mpls%20forwarding-table.png) |
| **VPNv4 & VRF Connectivity** | Validate MP-BGP route exchange and `SSIR` VRF isolation | [PE1 VPNv4](Screenshhots/PE1Show%20ip%20bgp%20vpnv4%20vrf%20SSIR.png), [PE2 VPNv4](Screenshhots/PE2_Show%20ip%20bgp%20vpnv4%20vrf%20SSIR.png), [PE1 VRF](Screenshhots/PE1_Show%20ip%20route%20vrf%20SSIR.png), [PE2 VRF](Screenshhots/PE2_Show%20ip%20route%20vrf%20SSIR.png) |
| **End-to-End LSP Path** | Verify loopback reachability and MPLS label stack in transit | [PE1 Pings](Screenshhots/PE1ping%20the%20loopbak%20addresses.png), [PE1 Traceroute](Screenshhots/PE1_traceroute%202.2.2.2%20source%201.1.1.1.png) |
| **HSRP Gateway Redundancy** | Confirm Active/Standby roles on VLANs 10, 15, and 20 | [Federateur1](Screenshhots/Federateur1_show_standby_brieff.png), [Federateur2](Screenshhots/Federateur2show_standby_brief.png) |
| **CARP Firewall HA** | Confirm MASTER/BACKUP status on DMZ VIP `172.16.255.1/25` | [pfSense-1](Screenshhots/CARP%C3%A7MASTER_OSPF.png), [pfSense-2](Screenshhots/FW2_CARP.png) |
| **Firewall Rules** | Inspect WAN, LAN, and DMZ filtering policies on pfSense | [WAN](Screenshhots/FW1_rules_WAN.png), [LAN](Screenshhots/FW1_LAN.png), [FW1 DMZ](Screenshhots/FW1_rules_DMZ.png), [FW2 DMZ](Screenshhots/FW2_DMZ.png) |
| **RADIUS Connectivity** | Verify HQ & branch reachability to `172.16.20.200` | [Federateur1](Screenshhots/Federateur1_ping_radius.png), [Branch1](Screenshhots/Branch1_ping_radius.png), [Branch2](Screenshhots/Branch2_ping_radius.png) |
| **AAA Authentication** | Verify centralized RADIUS authentication from IOS devices | [Federateur1](Screenshhots/federateur1_test_AAA.png), [Federateur2](Screenshhots/Federateur2_test_AAA.png), [SW3](Screenshhots/test_AAA_SW3.png), [Branch2](Screenshhots/Branch2_test_AAA.png) |
| **Zabbix Monitoring** | Verify connectivity, host discovery, dashboard, and alert recovery | [Reachability](Screenshhots/zabbix%20ping_federateur2.png), [Discovery](Screenshhots/zabbix_discovery.png), [Dashboard](Screenshhots/dashboard_zabbix.png), [Alerts](Screenshhots/Alerts_zabbix_resolved.png) |

---

## 8. Repository Structure

```text
IP-MPLS-Backbone-Network-Security/
├── README.md                                  # Portfolio documentation (this file)
├── configurations/
│   └── README.md                              # Index of documented configuration domains (no raw config files stored)
├── reports/
│   └── Rapport_Projet _Ramzi Ben romdhane.pdf # Original academic project report (French)
└── Screenshhots/                              # Captured GNS3 topologies, CLI outputs, pfSense & Zabbix evidence
```

> The directory name `Screenshhots/` and original filenames (including spaces and accented characters) are intentionally preserved to match the repository history.

---

## 9. Key Technical Skills Demonstrated

- **Service-Provider Networking:** IP/MPLS backbone design, OSPF underlay engineering with ECMP, LDP label distribution, PHP, MP-BGP VPNv4 peering, and VRF tenant segmentation.
- **Enterprise Network Design:** Multi-site WAN/LAN integration, VLAN architecture, Layer 3 distribution switching, HSRP first-hop redundancy, and inter-site routing integration.
- **Network Security Architecture:** Symmetric dual-firewall deployment with pfSense, CARP virtual IP failover, DMZ zoning, FRR OSPF routing integration, firewall policy design, and centralized AAA/RADIUS authentication.
- **Observability & Operations:** Dedicated management-plane segmentation, Zabbix network discovery, ICMP availability tracking, alert lifecycle verification, and technical documentation grounded in CLI/GUI evidence.
- **Troubleshooting & Verification:** Systematic hop-by-hop validation (`show ip ospf neighbor`, `show mpls ldp neighbor`, `show mpls forwarding-table`, `show ip bgp vpnv4`, `traceroute`, `test aaa`, firewall rule audits).

---

## 10. Disclaimer

This project was conducted strictly within an isolated **academic laboratory environment** (GNS3) at **TEK-UP** for educational and portfolio purposes. All IP addressing plans, device topologies, and configurations represent a simulated lab setup. No production systems or real customer networks were accessed or modified.

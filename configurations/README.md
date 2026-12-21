# Configurations Documentation

## 1. Purpose

This directory documents the **configuration domains** covered by the **IP/MPLS Backbone & Network Security Lab**.

> **Important:** This directory currently contains **documentation only**. Raw running-config exports (`.cfg`, `.xml`, `radiusd.conf`, etc.) are **not** stored in this repository. All configuration references below summarize what is documented in the primary academic report ([`Rapport_Projet _Ramzi Ben romdhane.pdf`](../reports/Rapport_Projet%20_Ramzi%20Ben%20romdhane.pdf)) and corroborated by the screenshots in [`Screenshhots/`](../Screenshhots/).

---

## 2. Documented Configuration Domains

| Domain | Devices / Platforms | Architecture Layer | Summary & Key Parameters | Evidence / Source |
| :--- | :--- | :--- | :--- | :--- |
| **Core IP/MPLS Backbone** | `PE1`, `PE2`, `P1`, `P2` (Cisco IOS) | Transport / Core | Loopbacks (`1.1.1.1`–`4.4.4.4`), core subnet `10.1.1.0/24`, OSPF underlay, LDP (`TCP/646`), PHP (`Pop Label`), MP-BGP VPNv4 (`PE1` ↔ `PE2`), VRF `SSIR` (`RD 100:1`). | Report Ch. 1; CLI screenshots (`show ip ospf neighbor`, `show mpls ldp neighbor`, `show mpls forwarding-table`, `show ip bgp vpnv4 vrf SSIR`). |
| **Multi-Site Campus & Branch** | `Federateur1`, `Federateur2`, `SW1–SW4`, `CE11–CE22` (Cisco IOS) | Access & Distribution | VLANs `10` (DATA1), `15` (DATA2), `20` (MGMT), `30` (inter-distributor link, report); DHCP pools (report); EtherChannel trunk (report); **HSRP** on VLANs 10/15/20 (`VIPs`: `172.16.10.1`, `172.16.15.1`, `172.16.20.252`); OSPF cost `3000` on transit/VLAN 30 links. | Report Ch. 2; `Federateur1_show_standby_brieff.png`, `Federateur2show_standby_brief.png`. |
| **Access Control & AAA** | IOS routers/switches + FreeRADIUS (`172.16.20.200`) | Security / Management | `aaa new-model`, RADIUS authentication (`UDP/1812`) with local fallback, `ACL_ADMIN` restricting VTY SSH to `ADMIN1` (`172.16.20.100`) and `ADMIN2` (`172.16.20.150`) (report). Privilege-level authorization (`priv-lvl=15`) and accounting (`UDP/1813`) appear in report snippets without accounting log captures. | Report Ch. 3; `test aaa group radius` screenshots (`federateur1_test_AAA.png`, `Federateur2_test_AAA.png`, `test_AAA_SW3.png`, `Branch2_test_AAA.png`). |
| **Perimeter Firewalls & DMZ** | `pfSense-1`, `pfSense-2`, `SW-DMZ` | Security / Edge | Symmetric dual-firewall deployment between HQ distribution and CE routers; **FRR OSPF** routing; **CARP** VIP `172.16.255.1/25` on DMZ (`MASTER`/`BACKUP`); WAN/LAN/DMZ/MGMT/INTERNET interfaces and filtering rules; DMZ services (SMTP `.10`, WWW `.20`, DNS `.30`, report); **Snort inline IPS** on `pfSense-1` WAN (report only, no screenshot). | Report Ch. 4; `interfaces_FW1.png`, `FW2_interfaces.png`, `FW1_OSPF.png`, `CARPçMASTER_OSPF.png`, `FW2_CARP.png`, `FW1_rules_*.png`, `FW2_*.png`. |
| **Monitoring & Core Services** | Zabbix (`172.16.20.250`) + IOS / pfSense | Observability | Zabbix `Scan LAN SOC` discovery, ICMP availability checks, dashboards, resolved alert history; **SNMPv3** (`MD5` auth, traps), **Syslog** (`local7`, `warning`), and **NTP** reference snippets documented in the report. | Report Ch. 3–4; `zabbix_discovery.png`, `dashboard_zabbix.png`, `Alerts_zabbix_resolved.png`. |

---

## 3. Relationship to the Network Architecture

```text
HQ Users (VLAN 10/15) ──► SW1/SW2 ──► Federateur1/2 (HSRP + OSPF)
                                            │
                       Management (VLAN 20): FreeRADIUS, Zabbix, ADMIN1/2
                                            │
                                   pfSense-1 / pfSense-2 (FRR OSPF + CARP) ──► DMZ (172.16.255.0/25)
                                            │
                                      CE11 / CE21
                                            │
                               PE1 ──► P1 / P2 (OSPF + LDP + PHP) ──► PE2
                                                                       │
                                                       CE12 (Branch1) / CE22 (Branch2)
                                                                       │
                                                               SW3 / SW4 ──► Branch Users
```

- **Underlay & Transport:** OSPF and LDP configurations run strictly across `P` and `PE` backbone links so core routers stay unaware of tenant VRFs.
- **Overlay Segmentation:** MP-BGP VPNv4 and VRF `SSIR` live only on `PE1` and `PE2`, connecting HQ and branch CE routers across the shared core.
- **Campus vs. Firewall Redundancy:** **HSRP** configurations reside exclusively on Cisco `Federateur1`/`Federateur2`, whereas **CARP** operates solely between `pfSense-1`/`pfSense-2`.

---

## 4. Prerequisites & Lab Implementation Notes

To reproduce this architecture in a lab environment, the following components are required:

- **Hypervisor / Network Simulator:** GNS3 with Dynamips (Cisco IOS router emulation) and QEMU/VirtualBox support.
- **Network Operating Systems:**
  - Cisco IOS images supporting MPLS, LDP, MP-BGP, VRF, OSPF, HSRP, AAA/RADIUS, SSH, SNMPv3, Syslog, and NTP.
  - pfSense Community Edition images with the **FRR** package (for OSPF) and optional **Snort** package (if enabling inline IPS as described in the report).
- **Supporting Virtual Machines (Management VLAN 20):**
  - Ubuntu Server running **FreeRADIUS** (`172.16.20.200`).
  - Ubuntu Server running **Zabbix** with MariaDB and PHP frontend (`172.16.20.250`).
  - Admin workstations (`ADMIN1` Kali Linux at `172.16.20.100`, `ADMIN2` Ubuntu at `172.16.20.150`).

### Security & Secret Handling

- No plaintext passwords, RADIUS shared secrets, SNMPv3 auth keys, or private keys are reproduced in this documentation.
- If raw device configurations are ever exported and added to this directory in the future, replace all sensitive values with placeholders (e.g., `<REDACTED_SECRET>`) before committing.

### Known Report vs. Screenshot Notes

When reviewing or reproducing configurations from the academic report, keep the following observed discrepancies in mind:

1. **Management Subnet Addressing:** Some sections of the PDF report (Ch. 3.4.1, 4.6.1, 4.7, 4.8) contain a typo (`172.16.220.x`). Actual screenshots confirm **`172.16.20.x`** (`172.16.20.200` for RADIUS, `172.16.20.250` for Zabbix).
2. **HSRP VLAN 20 VIP:** The report states the first IP of each VLAN is the VIP, whereas `show standby brief` confirms **`172.16.20.252`** for VLAN 20 (`.1` is used on VLANs 10 and 15).
3. **CARP Virtual IPs:** GUI captures (`Status / CARP`) confirm the shared DMZ VIP **`172.16.255.1/25`**. The address `192.168.1.38` listed as a WAN VIP in the report is actually `Federateur1`'s gateway IP (`WANGW`) in `Routing_FW1.png`.
4. **Firewall Rule Parity:** Captured screenshots show minor rule differences between `pfSense-1` and `pfSense-2` (e.g., `IGMP` vs. `ICMP` on DMZ, `/24` vs. `/25` destination mask, and default `allow LAN to any` rules remaining enabled).
5. **Features Mentioned Without Captures:** The report mentions `VRF VPN CYBER`, `ASA`, and `IP SLA` in its conclusion, and `Snort` inline IPS in Ch. 4.8; actual backbone screenshots verify VRF **`SSIR`** and pfSense firewalls, with no evidence for ASA, IP SLA, or Snort execution.

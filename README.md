# Cisco CCNA (200-301 v1.1) — CML Lab Portfolio & Study Log

![CCNA Status](https://img.shields.io/badge/CCNA%20200--301-PASSED%20(Dec%202026)-brightgreen?style=for-the-badge&logo=cisco)
![Progress](https://img.shields.io/badge/Study%20Plan-23%2F23%20Days%20(100%25)-success?style=for-the-badge)
![Lab Environment](https://img.shields.io/badge/Lab%20Platform-Cisco%20Modeling%20Labs%20(CML)-049FD9?style=flat-square)

Hands-on networking labs, router/switch configurations, troubleshooting notes, and CLI reference guides built during a structured 23-day sprint for the **Cisco CCNA (200-301 v1.1)** exam.

---

## Repository Structure

```text
.
├── README.md                  # Study tracker and lab index
├── cheatsheets/               # Concise CLI references & exam quick-reference tables
├── labs/                      # Individual CML labs (README, topology.yaml, configs/*.cfg)
└── troubleshooting-log.md     # Real issues encountered during labs and root-cause fixes
```
---

## Certification Outcome & Repository Summary

* **Result:** **PASSED** — Cisco Certified Network Associate (CCNA 200-301) on **December 16, 2026**.
* **Study Sprint:** 23 consecutive days (**44.3 hours** logged, 100% plan completion).
* **Hands-On Capstone:** [10-Node Dual-Stack Enterprise MEGA-LAB](./labs/19-enterprise-megalab/README.md) built and verified in **Cisco Modeling Labs (CML)** covering Rapid-PVST+, LACP, HSRP v2 Dual-Stack with Interface Tracking, OSPFv2/v3, PAT, DHCPv4 Relay, Extended ACLs, SSHv2 hardening, NTP, and Syslog.
* **Quick Reference:** Consolidated pre-exam playbook in [exam-quick-reference.md](./cheatsheets/exam-quick-reference.md) plus daily domain notes in [`cheatsheets/`](./cheatsheets/).

---

## 23-Day Study & Lab Tracker (Nov 23 – Dec 15, 2026)

### Week 1: Layer 2 Switching & Routing Foundations
| Day | Date | Topic | Lab / Artifact | Status |
|---|---|---|---|---|
| 01 | Nov 23 (Mon) | IOS Basics, VLANs, 802.1Q Trunking, SSHv2, CDP/LLDP | [01-vlan-trunking-ssh](./labs/01-vlan-trunking-ssh/README.md) | ✅ Done |
| 02 | Nov 24 (Tue) | EtherChannel (LACP / PAgP) | [02-etherchannel](./labs/02-etherchannel/README.md) | ✅ Done |
| 03 | Nov 25 (Wed) | STP & Rapid PVST+ (Root Bridge, PortFast, BPDU Guard) | [03-stp-rstp](./labs/03-stp-rstp/README.md) | ✅ Done |
| 04 | Nov 26 (Thu) | L2 Security (Port Security, DHCP Snooping, DAI) | [04-l2-security](./labs/04-l2-security/README.md) | ✅ Done |
| 05 | Nov 27 (Fri) | L2 Troubleshooting & Week 1 Checkpoint (25/30 — 83.3%) | [05-l2-troubleshooting](./labs/05-l2-troubleshooting/README.md) | ✅ Done |
| 06 | Nov 28 (Sat) | Inter-VLAN Routing (ROAS → L3 Switch SVI & Routed Port) | [06-intervlan-routing](./labs/06-intervlan-routing/README.md) | ✅ Done |
| 07 | Nov 29 (Sun) | Static Routing, Floating Static (AD), Summary & Default Routes | [07-static-routing](./labs/07-static-routing/README.md) | ✅ Done |

### Week 2: IPv6, OSPF, FHRP, ACLs & NAT
| Day | Date | Topic | Lab / Artifact | Status |
|---|---|---|---|---|
| 08 | Nov 30 (Mon) | OSPFv2 Single-Area (RID, DR/BDR, Cost, Passive, Default Route) | [08-ospf-single-area](./labs/08-ospf-single-area/README.md) | ✅ Done |
| 09 | Dec 01 (Tue) | IPv6 Addressing (GUA, ULA, Link-Local), EUI-64, SLAAC & Dual-Stack | [09-ipv6-addressing-slaac](./labs/09-ipv6-addressing-slaac/README.md) | ✅ Done |
| 10 | Dec 02 (Wed) | IPv6 Static Routing (Link-Local Floating Static) & OSPFv3 | [10-ipv6-routing-ospfv3](./labs/10-ipv6-routing-ospfv3/README.md) | ✅ Done |
| 11 | Dec 03 (Thu) | FHRP — HSRP v2, Preemption & WAN Interface Tracking | [11-fhrp-hsrp](./labs/11-fhrp-hsrp/README.md) | ✅ Done |
| 12 | Dec 04 (Fri) | Standard & Extended ACLs, Sequence Numbers & VTY `access-class` | [12-acl-filtering](./labs/12-acl-filtering/README.md) | ✅ Done |
| 13 | Dec 05 (Sat) | IPv4 NAT — Static NAT, Dynamic NAT & PAT (Overload) | [13-nat-pat](./labs/13-nat-pat/README.md) | ✅ Done |
| 14 | Dec 06 (Sun) | IP Services — DHCPv4 (Server & Relay), NTP, Syslog, SNMPv2c & LLDP | [14-ip-services](./labs/14-ip-services/README.md) | ✅ Done |

### Week 3: IP Services, Wireless, Automation & Full Simulation
| Day | Date | Topic | Lab / Artifact | Status |
|---|---|---|---|---|
| 15 | Dec 07 (Mon) | Week 2 Partial Exam (26/40), Interface Diagnostics, Voice VLAN & QoS | [15-week2-review-and-diagnostics](./cheatsheets/week_2_review_diagnostics_exam_traps_cheat_sheet.md) | ✅ Done |
| 16 | Dec 08 (Tue) | Wireless Fundamentals — Split-MAC, CAPWAP, FlexConnect, RF & WPA2/WPA3 | [16-wireless-fundamentals](./cheatsheets/14-wireless-fundamentals.md) | ✅ Done |
| 17 | Dec 09 (Wed) | Network Architecture (3-Tier, Spine-Leaf, Cloud) & Enterprise Security (AAA, VPN, SSHv2) | [17-architecture-and-security](./cheatsheets/15-architecture-and-security.md) | ✅ Done |
| 18 | Dec 10 (Thu) | Automation & Programmability (SDN, REST API, JSON/YAML/XML, Ansible/Terraform, AI) | [18-automation-and-programmability](./cheatsheets/16-automation-and-programmability.md) | ✅ Done |
| 19 | Dec 11 (Fri) | Enterprise MEGA-LAB (10 Nodes) — L2 Security, HSRP v2 Dual-Stack + Tracking, OSPFv2/v3, PAT, DHCPv4, Extended ACL, SSHv2, NTP & Syslog | [19-enterprise-megalab](./labs/19-enterprise-megalab/README.md) · [19-megalab](./cheatsheets/19-megalab.md) | ✅ Done |
| 20 | Dec 12 (Sat) | Mock Exam (150 Qs — 96/150 raw / ~70% CCNA-adjusted) & High-Yield Gap Review | [20-exam-gaps](./cheatsheets/20-exam-gaps.md) | ✅ Done |
| 21 | Dec 13 (Sun) | Gap Closure, NAT/ACL CLI Syntax Drills (7/10 Quiz) & `show` Command Troubleshooting (4/4) | [21-nat-acl-tshoot](./cheatsheets/21-nat-acl-tshoot.md) | ✅ Done |

### Final Push
| Day | Date | Topic | Lab / Artifact | Status |
|---|---|---|---|---|
| 22 | Dec 14 (Mon) | Final Mock Exam #2 (134/156 — 86% PASS) & High-Yield Pre-Exam Error Review | [22-final-mock-review](./cheatsheets/22-final-mock-review.md) | ✅ Done |
| 23 | Dec 15 (Tue) | Final Pre-Exam Polish — DHCP Snooping & DAI, `show` Troubleshooting Quiz (6/8) & Must-Have Infographic | [23-final-polish-cheatsheet](./cheatsheets/23-final-polish-cheatsheet.md) | ✅ Done |
| Exam | Dec 16 (Wed) | **Cisco CCNA 200-301 Official Exam** — Certification Earned | [exam-quick-reference](./cheatsheets/exam-quick-reference.md) | 🎉 Passed |

---

## CLI Cheatsheets
- [01 — IOS Basics & SSHv2](./cheatsheets/01-ios-basics-ssh.md)
- [02 — Layer 2 Switching, EtherChannel, STP & L2 Security](./cheatsheets/02-l2-switching-stp.md)
- [03 — Layer 2 Security](./cheatsheets/03-l2-security.md)
- [04 — Intervlan Routing](./cheatsheets/04-intervlan-routing.md)
- [05 - Static Routing](./cheatsheets/05-static-routing.md)
- [06 - OSPF Single Area](./cheatsheets/06-ospf-single-area.md)
- [07 - IPv6 Addressing, SLAAC](./cheatsheets/07-ipv6-addressing-slaac.md)
- [08 - IPv6 Routing, OSPFv3](./cheatsheets/08-ipv6-routing-ospfv3.md)
- [09 - FHRP, HSRP](./cheatsheets/09-fhrp-hsrp.md)
- [10 - ACL Filtering](./cheatsheets/10-acl-filtering.md)
- [11 - NAT, PAT](./cheatsheets/11-nat-pat.md)
- [12 - IP Services](./cheatsheets/12-ip-services.md)
- [13 - Week 2 Review](./cheatsheets/week_2_review_diagnostics_exam_traps_cheat_sheet.md)
- [14 - Wireless Fundamentals](./cheatsheets/14-wireless-fundamentals.md)
- [15 - Architecture and Security](./cheatsheets/15-architecture-and-security.md)
- [16 - Automation and Programmability](./cheatsheets/16-automation-and-programmability.md)
- [19 - 10-Node Dual-Stack Enterprise MEGA-LAB](./cheatsheets/19-megalab.md)
- [20 - Exam Gaps](./cheatsheets/20-exam-gaps.md)
- [21 - NAT and ACL Troubleshoot](./cheatsheets/21-nat-acl-tshoot.md)
- [22 - Final Mock Review](./cheatsheets/22-final-mock-review.md)
- [23 - Final polish Cheatsheet](./cheatsheets/23-final-polish-cheatsheet.md)
- [Exam Quick Reference (AD, Timers, Ports, Syslog, IPv6)](./cheatsheets/exam-quick-reference.md)

## Lab Environment
- **Platform:** Cisco Modeling Labs (CML Personal, up to 20 nodes)
- **Images Used:** `IOSv`, `IOSvL2`, `Alpine Linux`


## Disclaimer

This repository is an independent educational portfolio documenting my personal CCNA preparation and hands-on networking practice.

All labs are intended for isolated simulation environments. Any example credentials are for laboratory use only and must not be reused in production.

This project is not affiliated with or endorsed by Cisco. It does not contain actual certification exam questions or unauthorized exam dumps.
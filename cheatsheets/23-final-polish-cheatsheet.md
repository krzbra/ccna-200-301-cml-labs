# Day 23: Final Pre-Exam Polish — DHCP Snooping, DAI & `show` Troubleshooting

| Field | Details |
| :--- | :--- |
| **Date** | 2026-12-15 |
| **Duration** | 1 hour |
| **Confidence** | 4/5 |
| **Activities** | DHCP Snooping & DAI Review · `show` Command Troubleshooting Quiz (**6/8 — 75%**) · Must-Have Infographic |
| **Status** | Study Plan 100% Complete (23/23 days) — Exam Ready (Dec 16, 2026) |

---

## 1. DHCP Snooping & Dynamic ARP Inspection (DAI)

| Feature | DHCP Snooping | DAI (Dynamic ARP Inspection) |
| :--- | :--- | :--- |
| **Mitigates** | Rogue DHCP servers (Spoofing) & DHCP Starvation | ARP Spoofing / Poisoning (LAN MITM) |
| **Default Port State** | All ports **untrusted** | All ports **untrusted** |
| **Trusted Ports** | Uplinks / trunks toward legitimate DHCP servers | Uplinks / trunks to switches and trusted routers |
| **Core Mechanism** | Drops server messages (`Offer/ACK/NAK`) on untrusted ports; builds **Binding Table** | Validates ARP (`Request/Reply`) IP-to-MAC pairs against DHCP Snooping Binding Table or **ARP ACL** |
| **Rate Limit Exceeded** | Port enters **`err-disable`** (no default limit) | Port enters **`err-disable`** (default: **15 pps**) |

### Essential CLI Syntax

```cisco
! DHCP Snooping (3 mandatory steps + Option 82 fix)
ip dhcp snooping
ip dhcp snooping vlan 10,20
no ip dhcp snooping information option
interface GigabitEthernet0/1
 ip dhcp snooping trust

! DAI (enabled directly per VLAN)
ip arp inspection vlan 10,20
interface GigabitEthernet0/1
 ip arp inspection trust

! Static-IP Server Exception (ARP ACL for DAI)
arp access-list STATIC_SERVERS
 permit ip host 10.10.20.10 mac host aaaa.bbbb.cccc
exit
ip arp inspection filter STATIC_SERVERS vlan 20
```

* **Verification:** `show ip dhcp snooping`, `show ip dhcp snooping binding`, `show ip arp inspection`, `show ip arp inspection interfaces`.

---

## 2. `show` Command Troubleshooting Quiz Summary (6/8 — 75%)

### Passed Scenarios (6/6)
* **DHCP Snooping:** Uplink `Gi0/1` marked `Trusted: no` -> fix with `ip dhcp snooping trust`.
* **DAI Static Server:** Untrusted access port dropping ARP (`DHCP Drops > 0`) -> fix with an **ARP ACL** applied via `ip arp inspection filter`.
* **OSPF `FULL` with Empty Routing Table:** Mismatched OSPF network types (`POINT_TO_POINT` vs. `BROADCAST`) on the same link.
* **HSRP Tracking Tie:** Priority `110` decremented by `10` ties Standby (`100`) -> increase track decrement to **`20`**.
* **NAT Pool Exhaustion:** 4/4 dynamic pool addresses allocated (`misses > 0`) -> append **`overload`** for PAT.
* **ACL Top-Down Evaluation:** Earlier broad `deny` (sequence `10`) shadows specific `permit` (sequence `20`).

### 2 Final Reminders Before Exam Day
1. **EtherChannel Protocol Modes (LACP vs. PAgP):**
   * **LACP (IEEE 802.3ad):** `active` / `passive` (never mix with `auto` or `desirable`!).
   * **PAgP (Cisco proprietary):** `desirable` / `auto`.
   * **Static:** `on` + `on` (no negotiation).
2. **STP / RSTP Short Path Costs (IEEE 802.1D):**
   * `10 Mbps` = **`100`** · `100 Mbps` = **`19`** · `1 Gbps` = **`4`** · `10 Gbps` = **`2`**.
   * A GigabitEthernet port showing Cost **`19`** in `show spanning-tree` has negotiated down to **100 Mbps**, causing RSTP to prefer an alternate 1 Gbps path (e.g., 2 hops = Cost `4 + 4 = 8 < 19`).

---

## 3. Must-Have Visual Reference

*Saved locally alongside cheatsheets:* `CCNA 200-301 Must-Have Cheatsheet` (STP & OSPF Costs, STP/RSTP/OSPF/HSRP States & MACs, DTP & EtherChannel Modes, Well-Known Ports, Administrative Distance, IPv6 Prefixes/Multicast, Syslog 0–7).
# Day 20: Mock Exam Review & High-Yield CCNA Gap Cheatsheet

| Field | Details |
| :--- | :--- |
| **Date** | 2026-12-12 |
| **Duration** | 2 hours |
| **Confidence** | 4/5 |
| **Test Source** | ExamCert CCNA 200-301 Practice Test (150 Questions) |
| **Raw Score** | 96 / 150 (64.0%) — 53 incorrect, 1 skipped (Q17) |
| **CCNA-Adjusted Score** | ~96 / 138 (~69.6%) after filtering out CCNP / legacy items |

## Score & Error Breakdown

| Error Category | Count | Action |
| :--- | :---: | :--- |
| **Reading / Fatigue Traps (`NOT`, `FALSE`, `LEAST`)** | 8 | Slow down on negative phrasing (Q4, Q17, Q31, Q64, Q66, Q83, Q107, Q120). |
| **Out of CCNA Scope / Questionable Keys** | 11 | Ignore before exam (OSPF LSA 4/5/7 & NSSA, NBMA/P2MP, PIM, Frame Relay, `vmps`). |
| **Real CCNA 200-301 Knowledge Gaps** | 34 | Core review targets below + Day 21 `show` command troubleshooting. |

---

## 1. IPv6 Addressing, Multicast & NDP

| Type / Address | Scope / Behavior | Key Exam Fact |
| :--- | :--- | :--- |
| **Unicast** | One-to-one (single interface) | Global (`2000::/3`), ULA (`FC00::/7`), Link-Local (`FE80::/10`) |
| **Anycast** | One-to-**nearest** (routing metric) | Same IPv6 address on multiple servers (e.g., DNS, DHCPv6) |
| **Multicast** | One-to-many (group) | Replaces IPv4 broadcast (`FF00::/8`) |
| **`FF02::1`** | Link-Local All Nodes | All IPv6 hosts and routers on the segment |
| **`FF02::2`** | Link-Local All Routers | Target for NDP Router Solicitation (RS) |
| **`FF02::5` / `FF02::6`** | Link-Local OSPFv3 | All OSPFv3 routers (`.5`) / OSPFv3 DR & BDR (`.6`) |

* **IPv6 Header:** **Simpler** than IPv4 (fixed 40-byte base header, fewer fields, no header checksum).
* **NDP (ICMPv6):** Handles Router Solicitation (RS), Router Advertisement (RA), Neighbor Solicitation/Advertisement (replaces ARP), and SLAAC.
* **NAT64:** Translates between **IPv6-only clients** and **IPv4-only servers**.

---

## 2. OSPF Fundamentals (Single-Area CCNA Traps)

* **Metric:** **Cost** (Reference Bandwidth / Interface Bandwidth).
* **Adjacency Requirements (MUST match):** Hello & Dead timers, Area ID, Subnet mask (multi-access), Authentication, MTU (for `FULL` state).
* **Process ID:** **Locally significant only** — does NOT need to match between neighbors.
* **DR / BDR Election:** Highest **Interface OSPF Priority** (default `1`, `0` = never DR/BDR) -> tie-breaker: highest **Router ID** (manual -> highest Loopback -> highest active physical IP).

---

## 3. Layer 2 Switching & Security

| Feature | Critical Exam Rule / Syntax |
| :--- | :--- |
| **DTP Modes** | `dynamic auto` = passive (waits & responds); `dynamic desirable` = active (initiates trunk); `switchport nonegotiate` disables DTP. |
| **LACP `suspended`** | Caused by member port mismatches (VLANs, allowed/native VLAN, speed/duplex). |
| **DHCP Snooping (3 Steps)** | 1) `ip dhcp snooping` (global) 2) `ip dhcp snooping vlan <id>` 3) `ip dhcp snooping trust` (uplinks). Persistent DB: `ip dhcp snooping database flash:<file>`. |
| **DHCP Snooping vs. DAI** | **DHCP Snooping** validates DHCP messages & builds the binding table; **DAI** validates **ARP** packets against that table. |
| **Port Security Sticky Static** | `switchport port-security mac-address sticky <mac>` binds one specific MAC without dynamic learning. |
| **802.1X Roles** | **Supplicant** = client PC · **Authenticator** = switch/AP (enforces access on `switchport mode access`) · **Authentication Server** = RADIUS/ISE (validates credentials). |

---

## 4. NAT, ACL & IP Services

```cisco
! PAT (NAT Overload) — 'overload' is mandatory for many-to-one translation
ip nat inside source list 1 pool PUBLIC_IP_POOL overload
ip nat inside source list 1 interface GigabitEthernet0/0 overload

! Standard ACL: permit single host exception BEFORE denying the subnet
access-list 1 permit 192.168.10.5 0.0.0.0
access-list 1 deny   192.168.10.0 0.0.0.255

! NTP Authentication (all 3 commands required)
ntp authentication-key 1 md5 NtpKey123
ntp trusted-key 1
ntp authenticate

! SNMP vs Syslog
snmp-server host 10.10.0.135 version 2c public   ! Sends SNMP traps to NMS
logging host 10.10.0.135                         ! Syslog server destination
logging trap warnings                            ! Syslog severity threshold (0-4)
```

* **3-Tier Policy Placement:** Enforce ACLs and routing policies at the **Distribution layer** (keep the Core lean for high-speed switching).
* **DHCP Options:** Option `6` = DNS · Option `15` = Domain Name · Option `43` = WLC / Vendor-specific · **Option `66` = TFTP server** (bootstrap config).
* **IP SLA:** Proactively measures network performance (**latency, jitter, packet loss**).

---

## 5. Automation, JSON & SDN

* **JSON Syntax Rules:**
  * Keys MUST be strings in **double quotes** (`"key": value`).
  * **Object** (key/value pairs) uses curly braces **`{ }`**: `"Pets": { "Max": "dog", "Whiskers": "cat" }`.
  * **Array** (ordered list of values) uses square brackets **`[ ]`**: `"fruits": ["apples", "oranges"]`.
  * Multiple pairs/items are separated by **commas `,`** (never semicolons `;`).
* **SDN Controller Interfaces:**
  * **Southbound Interface (SBI):** Controller ↔ Network Devices (OpenFlow, NETCONF, RESTCONF, SSH).
  * **Northbound Interface (NBI):** Controller ↔ Applications / Orchestrators (REST APIs).
* **Cisco Catalyst / DNA Center Assurance:**
  * **Network Time Travel:** View and compare historical vs. current client/network performance.
  * **Path Trace:** Diagnose packet path and ACL/QoS impact hop-by-hop.

---

## 6. Security & Link Fundamentals

* **EMI on Copper Cabling:** Corrupts electrical signals -> manifests primarily as **CRC / input errors**.
* **Point-to-Point Ethernet:** Operates in **full duplex** (no CSMA/CD); each link functions independently.
* **NAC vs. 802.1X:** **802.1X** handles port authentication; **NAC** adds endpoint compliance/posture assessment (AV, patches) and quarantine.
* **HMAC:** Combines cryptographic hash + secret key for **data integrity and origin authentication**.
* **TLS MITM Prevention:** Certificates signed by a trusted **Public Certificate Authority (CA)**.

---

## 7. Exam-Day Reading Checklist & Day 21 Focus

* Re-read every stem containing **`NOT`**, **`FALSE`**, **`LEAST`**, or **`EXCEPT`** before submitting.
* Verify whether the question targets **Layer 2** (Switch/VLAN/STP/DAI) or **Layer 3** (Router/OSPF/ACL).
* **Day 21 Focus:** Targeted drill on the 6 domains above + troubleshooting exercises from `show` command outputs (`show ip route`, `show ip ospf neighbor`, `show interfaces trunk`, `show etherchannel summary`, `show access-lists`, `show ip nat translations`, `show standby brief`).
# Day 22: Final Mock Exam (#2) & Pre-Exam High-Yield Review

| Field | Details |
| :--- | :--- |
| **Date** | 2026-12-14 |
| **Duration** | 2.5 hours |
| **Confidence** | 4/5 |
| **Score** | **134 / 156 (86% — PASS)** *(pass threshold ~82.5%)* |

## Domain Breakdown

| CCNA 200-301 Domain | Score | Percentage | Status |
| :--- | :---: | :---: | :--- |
| **Security Fundamentals** | 25 / 25 | 100% | Exam-ready |
| **Network Fundamentals** | 26 / 28 | 93% | Exam-ready |
| **Automation & Programmability** | 15 / 17 | 88% | Exam-ready |
| **Network Access** | 27 / 32 | 84% | Solid |
| **IP Connectivity** | 28 / 36 | 78% | Light polish (Day 23) |
| **IP Services** | 13 / 18 | 72% | Light polish (Day 23) |

---

## 1. Routing, Static Routes & OSPF (Q1, Q4, Q7, Q9, Q12, Q14, Q18)

* **Route Selection Order (Strict):**
  1. **Longest Prefix Match** (most specific subnet mask wins first)
  2. **Administrative Distance (AD)** (lowest AD wins when protocols disagree)
  3. **Metric** (lowest cost/metric within the same routing protocol)
* **Default Administrative Distances:**
  * Directly Connected = **`0`** · Static = **`1`** · Internal EIGRP = **`90`** · OSPF = **`110`** · RIP = **`120`**
* **Routing Protocol Categories:**
  * **Link-State:** `OSPF`, `IS-IS`
  * **Distance-Vector:** `RIPv2`
  * **Path-Vector:** `BGP`
* **OSPF DR Election (Multi-Access / Ethernet):** Highest **OSPF Priority** (default `1`) -> tie-breaker: highest **Router ID** *(opposite of STP Root Bridge, which uses lowest BID)*.
* **OSPF Stuck in `EXSTART` / `EXCHANGE`:** Classic **MTU mismatch** on the link *(DBD exchange fails; Hello/Dead or Area mismatches stop before `2-Way`)*.
* **Static Route on Ethernet (Exit-Interface Only):** `ip route 10.0.20.0 255.255.255.0 Gi0/1` makes the router treat the remote subnet as directly connected and ARP for the destination host itself. If the next-hop router has `no ip proxy-arp`, forwarding fails. Always specify a **next-hop IP** on Ethernet links.

---

## 2. IP Services — NAT, DHCP, NTP & QoS (Q2, Q3, Q17, Q19, Q20)

### NAT Terminology Matrix
> **Rule:** 1st word = **WHOSE host** (`Inside` = yours, `Outside` = internet). 2nd word = **VIEWPOINT** (`Local` = inside LAN, `Global` = outside/internet).

| Term | Host Owner | Meaning |
| :--- | :--- | :--- |
| **Inside Local** | Your network | Private IP of your internal host |
| **Inside Global** | Your network | Public IP representing your internal host on the internet |
| **Outside Local** | Internet | Address of an external host as seen from inside your LAN |
| **Outside Global** | Internet | True public IP of an external host on the internet |

* **PAT with Address Pool:** No `inside` keyword in `ip nat pool`:
  ```cisco
  ip nat pool INET 203.0.113.10 203.0.113.14 netmask 255.255.255.248
  ip nat inside source list 1 pool INET overload
  ```
* **DHCP Excluded Range:** `ip dhcp excluded-address 10.0.10.1 10.0.10.20` is **inclusive** on both ends -> first assignable IP is **`.21`** (range `.21`–`.254`).
* **NTP Sync Failures:** Missing `ntp server <ip>` command OR referencing `key 1` without matching `ntp trusted-key 1` and `ntp authentication-key 1 md5 <secret>`. *(`service timestamps` only affects Syslog timestamps.)*
* **QoS Layer 3 Marking:** **DSCP** (in the IP header) classifies traffic for Per-Hop Behavior (PHB).

---

## 3. Switching, HSRP & WLAN (Q6, Q8, Q10, Q11, Q13, Q22)

* **EtherChannel `show etherchannel summary` Flags:**
  * `(P)` = bundled in port-channel · `(I)` = stand-alone · **`(s)` = suspended** (setting mismatch or no compatible LACP partner) · `(H)` = LACP hot-standby · `(D)` = down / shutdown.
* **HSRPv1 vs. HSRPv2 Virtual MAC:**
  * **HSRPv1:** `0000.0c07.acXX` (group in hex, e.g., `0000.0c07.ac01` = Group 1)
  * **HSRPv2:** `0000.0c9f.fXXX`
  * Active `Track object` decrements priority on link failure to trigger failover when preemption is enabled.
* **Rapid-PVST+ & BPDU Guard:** `rapid-pvst` runs one STP instance per VLAN; with `Portfast Edge BPDU Guard Default: enabled`, any PortFast access port receiving a BPDU enters **`err-disable`**.
* **WLAN Fundamentals:**
  * **CAPWAP / LWAPP Tunnel:** Connects a **Lightweight AP to the WLC** (`UDP 5246` control / `UDP 5247` data).
  * **SSID** = network name · **BSSID** = AP radio MAC address · **BSS** = single AP coverage cell · **ESS** = multiple APs sharing one SSID for roaming.

---

## 4. IPv6, HTTP & Automation (Q5, Q16, Q21)

* **IPv6 Link-Local (`FE80::/10`):** Automatically configured on every IPv6-enabled interface; valid only on the local link.
* **HTTP Status Code Classes:**
  * **`2xx` (Success):** `200` OK, `201` Created
  * **`4xx` (Client Error):** `401` Unauthorized, `404` Not Found
  * **`5xx` (Server Error):** `500` Internal Server Error
* **Ansible `cisco.ios.ios_config` (`match: exact`):** The entire configuration block under `parents:` must match `lines:` exactly (line-for-line and order), or Ansible pushes the listed lines again.
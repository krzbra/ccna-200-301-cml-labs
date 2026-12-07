# Week 2 Review, Interface Diagnostics, Voice VLAN & QoS Cheat Sheet (CCNA 200-301)

**Date:** 2026-12-07 (Day 15)  
**Week 2 Partial Exam Score:** `26 / 40` (`65%` — Target: `85%`)  
**Scope:** Gap closure for Domains `1.0`, `2.0`, `3.0`, `4.0`, and `5.0` before Week 3 (Wireless, Architecture & Automation).

---

## 1. Physical Interface Diagnostics (`show interfaces`)
| Symptom / Counter | Likely Root Cause | Interface Status |
|---|---|---|
| **Speed mismatch** | Different configured speeds on link ends | `down/down` (`notconnect`) |
| **Duplex mismatch** | One side **Half-Duplex**, other **Full-Duplex** | **`up/up`** (very slow throughput!) |
| — Half-Duplex side | **`late collisions`** (detected after first 512 bits) + regular collisions | `up/up` |
| — Full-Duplex side | **`CRC` / `FCS` errors** + **`input errors`** | `up/up` |
| **`Runts`** | Frames smaller than **64 bytes** with bad FCS (collisions, faulty NIC/cable) | `up/up` |
| **`Giants`** | Frames larger than **1518 bytes** (`1522 B` with 802.1Q tag — MTU/Jumbo mismatch) | `up/up` |

---

## 2. Voice VLAN (`switchport voice vlan`)
Connects a **Cisco IP Phone + PC** to a single access switch port (multi-VLAN access port — **NOT** configured as `trunk`):
```cisco
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
```
* **Discovery:** Switch advertises the Voice VLAN ID to the IP phone via **CDP or LLDP**.
* **Tagging:** PC data frames travel **untagged** (VLAN `10`); IP phone voice frames travel **802.1Q tagged** (VLAN `20`) with Layer 2 CoS `5`.

---

## 3. QoS Fundamentals (Domain 4.0)
* **VoIP Targets:** Latency $\le 150\text{ ms}$, Jitter $\le 30\text{ ms}$, Packet Loss $\le 1\%$.
* **Marking:**
  * **CoS (L2, 3-bit):** Inside 802.1Q header — exists only on trunks / Voice VLAN links.
  * **DSCP (L3, 6-bit):** Preserved end-to-end across routers. Voice uses **`EF` (Expedited Forwarding, DSCP `46`)**; video/business apps use **`AF`**; standard traffic uses **`DF` (`0`)**.
* **Trust Boundary:** Place as close to the source as possible — on the **IP phone** or **access switch port** (never trust a regular PC; do not wait until the WAN edge router).
* **Policing vs Shaping:**
  * **Policing:** Immediately **drops** (or re-marks DSCP of) excess traffic above the rate limit.
  * **Shaping:** **Buffers/queues** excess traffic and releases it smoothly (adds slight delay, avoids drops).
* **Queuing:** **CBWFQ** guarantees minimum bandwidth per class; **LLQ (Low Latency Queuing)** adds a **Strict Priority Queue** on top of CBWFQ for delay-sensitive voice (VoIP).

---

## 4. Week 2 Exam Traps & Gap Analysis (`26 / 40` Review)

### Static Routing (`Null0` & Recursive Lookup)
* **`Null0` Discard Route:** Adding `ip route 172.16.0.0 255.255.252.0 Null0` for a summary route **prevents routing loops** by silently dropping packets destined for nonexistent subnets within that summary block.
* **Recursive Lookup:** A static route with only a next-hop IP (e.g., `ip route 192.168.99.0 255.255.255.0 10.1.1.2`) is **not** dropped — the router performs a second routing table lookup for `10.1.1.2` to find the outgoing interface.

### OSPFv2 States, `DROTHER` & MTU Mismatch
* **7 OSPF States (Exact Order):** **`Down` → `Init` → `2-Way` → `ExStart` → `Exchange` → `Loading` → `Full`** (`2-Way` always comes *before* `ExStart` because DR/BDR election occurs in `2-Way`).
* **`2-Way/DROTHER`:** Completely **normal, final state** between two `DROTHER` routers on a Broadcast segment (full adjacency is formed only with DR and BDR).
* **Stuck in `EXSTART/EXCHANGE`:** When Hello, Area ID, and timers match, getting stuck here almost always indicates an **interface MTU mismatch**.

### HSRP v1 vs HSRP v2 & 6 States
* **HSRP v1:** Multicast **`224.0.0.2`**, Virtual MAC **`0000.0c07.acXX`**.
* **HSRP v2:** Multicast **`224.0.0.102`**, Virtual MAC **`0000.0c9f.fXXX`** (Group `10` = `00a` → `0000.0c9f.f00a`).
* **6 HSRP States (Exact Order):** **`Initial` → `Learn` → `Listen` → `Speak` → `Standby` → `Active`** (`Learn` comes *before* `Listen`).

### ACLs (Implicit Deny & Non-Contiguous Wildcards)
* **Implicit Deny Trap:** Every ACL ends with an invisible `deny any`. An ACL containing only `access-list 10 deny host 192.168.10.50` blocks **100% of traffic** on the interface.
* **Odd / Even IP Wildcard Trick (`/24`):**
  * Odd IPs (`.1`, `.3`, `.5`...): **`192.168.20.1 0.0.0.254`** (`254` = `1111 1110` bin → last bit locked to `1`).
  * Even IPs (`.0`, `.2`, `.4`...): **`192.168.20.0 0.0.0.254`** (last bit locked to `0`).

### NAT Order of Operations (`Routing ↔ NAT`)
* **`inside → outside`:** **Routing FIRST, then NAT** (router must check if the exit interface is `ip nat outside`).
* **`outside → inside`:** **NAT FIRST, then Routing** (router must translate Inside Global back to Inside Local before routing internally).

### Management & Infrastructure Ports (All **UDP**!)
* **TFTP:** `UDP 69` | **NTP:** `UDP 123` | **SNMP:** `UDP 161` (poll) / `UDP 162` (traps) | **Syslog:** `UDP 514`.
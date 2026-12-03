# FHRP — HSRP, VRRP & GLBP Cheat Sheet (CCNA 200-301)

## 1. FHRP Protocol Comparison (Exam Must-Know)
| Feature | HSRP | VRRP | GLBP |
|---|---|---|---|
| **Standard** | Cisco Proprietary | **Open Standard (IETF)** | Cisco Proprietary |
| **Roles** | Active / Standby | Master / Backup | **AVG** (Active Virtual Gateway) / **AVF** (Active Virtual Forwarder) |
| **Default Load Balancing** | No (Active/Standby per group) | No (Master/Backup per group) | **Yes** (up to 4 AVFs per group via different vMACs) |
| **Default Preemption** | **Disabled** (`standby <grp> preempt`) | **Enabled** by default | Disabled (for AVG) |
| **Default Priority** | `100` (highest wins; tie = highest IP) | `100` (highest wins; tie = highest IP) | `100` (highest wins; tie = highest IP) |

## 2. HSRP v1 vs HSRP v2 (Not Backward Compatible!)
| Parameter | HSRP v1 (Default) | HSRP v2 (`standby version 2`) |
|---|---|---|
| **Group Numbers** | `0–255` | **`0–4095`** (matches VLAN IDs) |
| **IPv4 Multicast** | **`224.0.0.2`** | **`224.0.0.102`** |
| **Virtual MAC** | **`0000.0c07.acXX`** (`XX` = 2-hex group) | **`0000.0c9f.fXXX`** (`XXX` = 3-hex group) |
| **IPv6 Support** | No | **Yes** |

## 3. HSRP Timers, States & Tracking
* **Default Timers:** Hello = **`3 seconds`**, Hold = **`10 seconds`**.
* **HSRP State Progression:** **`Initial` → `Learn` → `Listen` → `Speak` → `Standby` → `Active`**.
* **Object Tracking + Preemption:**
  * Tracking lowers the Active router's priority when an upstream WAN link fails (`track 1 interface Gi0/1 line-protocol` + `standby 10 track 1 decrement 20`).
  * **Both routers need `preempt`:** `R2` needs `preempt` to take over while `R1`'s LAN port is still up (`90 < 100`), and `R1` needs `preempt` to reclaim Active once WAN recovers (`110 > 100`).
* **Why Failover Is Transparent to Hosts:** The new Active router takes over the same **Virtual IP** and **Virtual MAC** and sends a **Gratuitous ARP** so L2 switches update their MAC address tables immediately — host ARP caches and default gateways remain unchanged.
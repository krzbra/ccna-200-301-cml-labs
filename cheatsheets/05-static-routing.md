# Static Routing, Administrative Distance & Summarization Cheat Sheet

## 1. Default Administrative Distance (AD) Table (Exam Must-Know)
Lower AD = more trustworthy route source. **Longest Prefix Match (LPM) ALWAYS beats AD** — AD only breaks ties for the **exact same prefix/mask**.

| Route Source | Default AD |
|---|---|
| **Connected** | `0` |
| **Static** | `1` |
| **eBGP** | `20` |
| **EIGRP (internal)** | `90` |
| **OSPF** | `110` |
| **IS-IS** | `115` |
| **RIP** | `120` |
| **EIGRP (external)** | `170` |
| **iBGP** | `200` |
| **Unknown / Unbelievable** | `255` |

## 2. Floating Static Routes
* A static route configured with an **AD higher than the primary route** (e.g., AD `5` to back up a primary static route AD `1`, or AD `111`/`120` to back up OSPF AD `110`).
* **Hidden while primary is up:** Does NOT appear in `show ip route` during normal operation; exists only in `running-config` until the primary route disappears.
* **Limitation:** Static routes only react to **local interface down** events. Remote link failures are not detected without **IP SLA + Object Tracking** (or a dynamic routing protocol like OSPF).

## 3. Three Static Route Syntax Types
| Type | Syntax Example | Behavior & Best Practice |
|---|---|---|
| **Next-Hop** | `ip route 192.168.30.0 255.255.255.0 10.0.12.2` | Requires **recursive route lookup** (2 table lookups: find next-hop → find exit interface). Safe on Ethernet. |
| **Exit-Interface** | `ip route 192.168.30.0 255.255.255.0 Gi0/0` | **BAD PRACTICE on Ethernet (multi-access)!** Router treats destination subnet as directly connected and sends an **ARP request for every destination IP** (relies on Proxy ARP, bloats ARP table). Only use on Point-to-Point links (Serial). |
| **Fully-Specified** | `ip route 192.168.30.0 255.255.255.0 Gi0/0 10.0.12.2` | **Best practice on Ethernet:** Eliminates recursive lookup AND ARPs only for the single next-hop IP. |

## 4. Summary Routes & `Null0` Discard Route
* **Summary route** aggregates contiguous subnets into a shorter prefix (e.g., `172.16.0.0/24`–`172.16.3.0/24` → `172.16.0.0/22`), reducing routing table size.
* **`Null0` Loop Prevention:** When advertising/using a summary route alongside a default route (`0.0.0.0/0`), add a discard route (`ip route <summary> <mask> Null0`) on the summarizing router. Traffic destined for unused subnets inside the summary block matches the more-specific `Null0` route and is dropped immediately instead of looping via `0.0.0.0/0`.

## 5. Special Static Route Types
* **Default Route (Gateway of Last Resort):** `ip route 0.0.0.0 0.0.0.0 <next-hop>` — shown as `S*` in `show ip route`.
* **Host Route (`/32`):** `ip route 172.16.3.1 255.255.255.255 <next-hop>` — most specific possible IPv4 match; always wins LPM.
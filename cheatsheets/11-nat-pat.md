# IPv4 NAT & PAT (Overload) Cheat Sheet (CCNA 200-301)

## 1. RFC 1918 Private IPv4 Ranges (Exam Must-Know)
| Class | CIDR Prefix | Address Range |
|---|---|---|
| **Class A** | `10.0.0.0/8` | `10.0.0.0` – `10.255.255.255` |
| **Class B** | **`172.16.0.0/12`** | `172.16.0.0` – `172.31.255.255` |
| **Class C** | **`192.168.0.0/16`** | `192.168.0.0` – `192.168.255.255` |

## 2. Cisco NAT Address Terminology
* **Inside Local (IL):** Private IP of an internal host as seen inside the LAN (e.g., `192.168.10.10`).
* **Inside Global (IG):** Public IP representing that internal host to the outside world after NAT (e.g., `203.0.113.2`).
* **Outside Local (OL):** IP of an external host as seen from inside the LAN (usually identical to OG: `8.8.8.8`).
* **Outside Global (OG):** Actual public IP of the external host on the Internet (`8.8.8.8`).

## 3. NAT Modes Comparison
| Mode | Mapping Ratio | Layer 4 Ports Used? | IOS Command |
|---|---|---|---|
| **Static NAT** | `1:1` (permanent, bidirectional) | No | `ip nat inside source static <IL> <IG>` |
| **Dynamic NAT** | `Many:Many` (first-come from IG pool; drops new hosts if pool exhausted) | No | `ip nat inside source list <acl> pool <name>` |
| **PAT (Overload)** | `Many:1` (or `Many:Pool`) | **Yes** (TCP/UDP port or ICMP Query ID) | `ip nat inside source list <acl> interface <int> overload` |

## 4. Order of Operations (Routing ↔ NAT) & Common Exam Traps
* **Inside → Outside:** **Routing FIRST, then NAT.** Router must verify via the routing table that the packet exits an `ip nat outside` interface before translating.
* **Outside → Inside:** **NAT FIRST, then Routing.** Router must translate the Inside Global destination back to the Inside Local IP before it can look up the internal route.
* **Missing `ip nat inside` / `ip nat outside`:** Router does **NOT** drop the packet — it simply forwards it **untranslated** with its private source IP (which then fails downstream).
* **Static NAT Precedence:** Static entries take priority over Dynamic NAT / PAT for the same Inside Local host.
* **Clearing Translations:** `clear ip nat translation *` clears **dynamic/PAT** entries only — **Static NAT entries remain intact**.

## 5. Verification Commands
* `show ip nat translations` — active IL/IG/OL/OG mapping table (with Layer 4 ports for PAT).
* `show ip nat statistics` — `inside`/`outside` interface bindings, `Hits`/`Misses` counters, active/expired counts, and Dynamic NAT pool utilization (`total`, `allocated`, `%`).
# IPv6 Static Routing, NDP & OSPFv3 Cheat Sheet (CCNA 200-301)

## 1. IPv6 Static & Floating Static Routes
* **Global Unicast next-hop:** `ipv6 route 2001:db8:acad:30::/64 2001:db8:acad:12::2`
* **Link-Local next-hop (MANDATORY exit interface!):**
  ```cisco
  ipv6 route 2001:db8:acad:30::/64 GigabitEthernet0/1 fe80::3 5
  ```
  * *Why exit interface is required:* `fe80::/10` is link-local and can exist on multiple interfaces simultaneously; omitting the exit interface causes IOS to reject the command.
* **IPv6 Default Route:** `ipv6 route ::/0 <next-hop>` (or `Null0` for OSPFv3 origination).

## 2. OSPFv3 vs OSPFv2 — Key Exam Differences
| Feature | OSPFv2 (IPv4) | OSPFv3 (IPv6) |
|---|---|---|
| **Process command** | `router ospf <pid>` | `ipv6 router ospf <pid>` |
| **Interface activation** | `network <net> <wc> area <id>` OR `ip ospf <pid> area <id>` | **Interface-only:** `ipv6 ospf <pid> area <id>` (NO `network` command) |
| **Router ID (RID)** | 32-bit IPv4 format (`x.x.x.x`) | **Still 32-bit IPv4 format (`x.x.x.x`)!** On an IPv6-only router, OSPFv3 **will NOT start** without a manual `router-id` |
| **Routing table next-hop** | IPv4 interface address | **Link-Local address (`FE80::...`)** — resilient to GUA renumbering & unnumbered links |
| **Multicast addresses** | `224.0.0.5` (All) / `224.0.0.6` (DR/BDR) | **`ff02::5`** (All) / **`ff02::6`** (DR/BDR) |
| **Default route code** | `O*E2 0.0.0.0/0` | **`OE2 ::/0`** |
| **Loopback cost** | `1` (advertised as `/32`) | `0` (advertised as `/128`) |

## 3. Neighbor Discovery Protocol (NDP — ICMPv6) vs IPv4 ARP
IPv6 has **NO ARP and NO broadcast**. NDP uses ICMPv6 messages over multicast:
* **NS (Neighbor Solicitation — Type 135):** Replaces *ARP Request* (sent to the target's **Solicited-Node Multicast** `ff02::1:ffxx:xxxx`, so only the matching host processes it). Also used for **DAD** (Duplicate Address Detection).
* **NA (Neighbor Advertisement — Type 136):** Replaces *ARP Reply* (unicast back to requester with MAC address).
* **RS (Router Solicitation — Type 133):** Host asks routers for prefix/gateway info (`ff02::2`).
* **RA (Router Advertisement — Type 134):** Router announces `/64` prefix, Link-Local default gateway, and SLAAC/DHCPv6 flags (`A`, `O`, `M`) to `ff02::1`.

## 4. Quick Reminder — RA Flags & Default Gateway
* **SLAAC:** `A=1, O=0, M=0`
* **Stateless DHCPv6:** **`A=1, O=1, M=0`** (IP from SLAAC, DNS/options from DHCPv6)
* **Stateful DHCPv6:** `A=0, O=0/1, M=1` (IP + DNS from DHCPv6; **default gateway STILL comes from RA!**)
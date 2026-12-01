# IPv6 Addressing, EUI-64 & SLAAC Cheat Sheet (CCNA 200-301)

## 1. Mandatory IPv6 Address Types & Prefixes (Exam Must-Know)
| Address Type | Prefix / Address | Scope & Purpose |
|---|---|---|
| **Global Unicast (GUA)** | `2000::/3` (`2000::`–`3fff::`) | Publicly routable Internet addresses (equivalent to public IPv4). |
| **Unique Local (ULA)** | `fc00::/7` (locally assigned: `fd00::/8`) | Private internal networks (equivalent to RFC 1918), not routed on Internet. |
| **Link-Local (LLA)** | `fe80::/10` | Mandatory on every IPv6 interface; non-routable (single link only). Used for NDP, SLAAC default gateway, and routing protocol next-hops. |
| **Loopback** | `::1/128` | Local host loopback (equivalent to `127.0.0.1`). |
| **Unspecified / Default** | `::/128` / `::/0` | Unspecified source address (DAD) / IPv6 default route (`::/0`). |
| **Multicast (general)** | `ff00::/8` | Replaces IPv4 broadcast (IPv6 has **NO broadcast**). |
| **All Nodes Multicast** | `ff02::1` | Link-local multicast for all IPv6 hosts & routers. |
| **All Routers Multicast** | `ff02::2` | Link-local multicast for all IPv6 routers (RS target). |
| **OSPFv3 Multicast** | `ff02::5` / `ff02::6` | All OSPFv3 routers / OSPFv3 DR & BDR. |

## 2. Shortening Rules (RFC 5952)
1. Remove **leading zeros** in each 16-bit hextet (`0db8` → `db8`, `0000` → `0`).
2. Replace the **longest** consecutive run of `0` hextets (at least 2) with `::` — allowed **only once** per address.
3. On a tie between equal-length zero runs, shorten the **leftmost** one (`2001:db8:0:0:a:0:0:1` → `2001:db8::a:0:0:1`).

## 3. Modified EUI-64 (48-bit MAC → 64-bit Interface ID)
1. Split MAC in half (24 bits + 24 bits) and insert **`FFFE`** (16 bits) in the middle.
2. **Invert the 7th bit** from the left of the first byte (*U/L bit*, equivalent to XOR `0x02` on the 2nd hex digit).
   * Example: `00:50:56:ab:cd:ef` → `0050:56ff:feab:cdef` → invert 7th bit (`00` → `02`) → `0250:56ff:feab:cdef` → `250:56ff:feab:cdef`.

## 4. `ipv6 unicast-routing` & Link-Local Behavior
* Without global **`ipv6 unicast-routing`**, a Cisco IOS router:
  1. Does **NOT** forward/route IPv6 packets between interfaces.
  2. Does **NOT** send **Router Advertisement (RA)** messages (breaking SLAAC).
* **Link-Local reuse:** The same `fe80::1` can be configured on multiple interfaces of the same router because its scope is strictly per-link. Consequently, `ping fe80::2` prompts for **`Output Interface:`** to disambiguate which link to use.

## 5. SLAAC vs Stateless DHCPv6 vs Stateful DHCPv6 (RA Flags)
| Mode | RA Flags (`A / O / M`) | IPv6 Address Source | Default Gateway | DNS / Other Options |
|---|---|---|---|---|
| **SLAAC only** | `A=1, O=0, M=0` | Host (prefix from RA + EUI-64/random) | Router LLA (from RA) | None (or RDNSS in RA) |
| **Stateless DHCPv6** | `A=1, O=1, M=0` | Host (SLAAC from RA) | Router LLA (from RA) | DHCPv6 Server (no lease DB) |
| **Stateful DHCPv6** | `A=0, O=0/1, M=1` | DHCPv6 Server (tracks leases) | **Still from RA!** | DHCPv6 Server |
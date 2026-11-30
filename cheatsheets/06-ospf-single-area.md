# OSPFv2 Single-Area Cheat Sheet (CCNA 200-301)

> **Golden Exam Rule:** **STP = LOWEST wins** (priority/MAC). **OSPF = HIGHEST wins** (Router ID / DR priority).

## 1. OSPF Router ID (RID) Selection Hierarchy
1. Manually configured **`router-id <x.x.x.x>`** under `router ospf <pid>`.
2. **HIGHEST** IPv4 address of an active (`up/up`) **Loopback** interface.
3. **HIGHEST** IPv4 address of an active (`up/up`) **physical** interface.
* *Note:* Changing an IP or `router-id` does **NOT** update the active RID immediately — requires `clear ip ospf process` or router reload.

## 2. Mandatory Neighbor Adjacency Requirements (Must Match to Reach `FULL`)
1. **Area ID** (e.g., both in `Area 0`).
2. **Subnet & Subnet Mask** (critical on Broadcast / multi-access links).
3. **Hello & Dead Timers** (default Broadcast/P2P: `10s / 40s`).
4. **Authentication** (type and password, if configured).
5. **Stub Area Flags** (must match).
* *Also required:* **Unique Router ID** on each router, and matching **MTU** (mismatch stalls adjacency in `EXSTART`/`EXCHANGE`).
* *Does NOT prevent adjacency:* `auto-cost reference-bandwidth`, interface `cost`, OSPF Process ID (`router ospf 1` vs `router ospf 2` is locally significant).

## 3. DR / BDR Election
* Occurs ONLY on **multi-access** networks (Ethernet `Broadcast`, `NBMA`). No election on `point-to-point` links (`FULL/  -`).
* **Election criteria:** **HIGHEST `ip ospf priority`** (`0–255`, default `1`) → tie-breaker: **HIGHEST Router ID**.
* **`ip ospf priority 0`:** Router never participates in election (stays `DROTHER`).
* **Non-preemptive:** A new router with higher priority will NOT take over DR/BDR until the current DR/BDR fails or `clear ip ospf process` is executed.

## 4. OSPF Multicast Addresses
| Address | Name | Listeners / Usage |
|---|---|---|
| **`224.0.0.5`** | `AllSPFRouters` | **All** OSPF routers (Hello packets; DR flooding LSUs to all `DROTHER`s). |
| **`224.0.0.6`** | `AllDRouters` | **DR & BDR only** (`DROTHER`s send LSUs/LSAcks to DR/BDR). |

## 5. OSPF Cost & `reference-bandwidth`
$$\text{Cost} = \left\lfloor \frac{\text{Reference Bandwidth}}{\text{Interface Bandwidth}} \right\rfloor \quad (\text{minimum } = 1)$$

| Link Speed | Default Ref-BW (`100 Mbps`) | `reference-bandwidth 10000` (`10 Gbps`) |
|---|---|---|
| FastEthernet (`100 Mbps`) | `1` | `100` |
| GigabitEthernet (`1000 Mbps`) | `1` | `10` |
| 10GigE (`10000 Mbps`) | `1` | `1` |

* *Loopback quirk:* OSPF advertises Loopback interfaces as **`/32`** host routes with cost `1` by default (override with `ip ospf network point-to-point` on the loopback to advertise the real mask).

## 6. `passive-interface` & Default Route Origination
* **`passive-interface <int>`:** Stops sending/receiving OSPF **Hello** packets on that interface (no neighbor adjacency possible), **while STILL advertising that interface's subnet** into OSPF.
* **`default-information originate`:** Advertises `O*E2 0.0.0.0/0` **ONLY if** the router already has a default route in its RIB.
* **`default-information originate always`:** Advertises `O*E2 0.0.0.0/0` **unconditionally**, even without a local default route.
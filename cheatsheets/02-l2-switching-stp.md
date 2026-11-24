# 02 — Layer 2 Switching: VLANs, 802.1Q Trunking, DTP, CDP/LLDP

## VLANs & Static Access Ports

**Configuration:**
```cisco
vlan 10
 name USERS
vlan 99
 name MGMT
vlan 999
 name NATIVE

interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport nonegotiate
```

**Verification:**
- `show vlan brief` — lists active VLANs and assigned access ports (**trunk ports do not appear here**)
- `show interfaces status` — quick overview of port status (`connected`/`disabled`), VLAN, duplex, speed

---

## 802.1Q Trunking & DTP

**Configuration:**
```cisco
interface GigabitEthernet0/0
 switchport trunk encapsulation dot1q      ! Required on IOSvL2 / L3 switches before mode trunk
 switchport mode trunk
 switchport nonegotiate                    ! Disables DTP frames
 switchport trunk native vlan 999          ! Must match on both ends
 switchport trunk allowed vlan 10,20,99,999
```

**Modifying Allowed VLANs (CRITICAL):**
```cisco
switchport trunk allowed vlan add 30       ! Appends VLAN 30 (note syntax: "vlan add <id>")
switchport trunk allowed vlan remove 30    ! Removes VLAN 30
! WARNING: "switchport trunk allowed vlan 30" OVERWRITES the entire list!
```

**DTP Negotiation Matrix:**
| Switch A \ Switch B | `dynamic auto` | `dynamic desirable` | `trunk` (no `nonegotiate`) | `access` |
|---|---|---|---|---|
| **`dynamic auto`** | **Access** | Trunk | Trunk | Access |
| **`dynamic desirable`** | Trunk | Trunk | Trunk | Access |
| **`trunk` (no `nonegotiate`)** | Trunk | Trunk | Trunk | Limited / Mismatch |

**Verification:**
- `show interfaces trunk` — Mode (`on`), Encapsulation (`802.1q`), Native VLAN, Allowed/Active/STP-forwarding VLANs
- `show interfaces gi0/0 switchport` — verify `Negotiation of Trunking: Off` and `Operational Mode`

**CCNA Exam Gotchas:**
- **`dynamic auto` + `dynamic auto` = Access** (both sides wait passively).
- **Native VLAN Mismatch:** untagged traffic jumps across VLANs (VLAN hopping). CDP logs `%CDP-4-NATIVE_VLAN_MISMATCH`, and Rapid PVST+ may block the mismatched VLAN (`PVID_ERR`).

---

## CDP vs LLDP

| Feature | CDP | LLDP (IEEE 802.1AB) |
|---|---|---|
| **Vendor** | Cisco proprietary | Open standard (multi-vendor) |
| **Default state on Cisco IOS** | **Enabled** | **Disabled** (enable via `lldp run`) |
| **Hello / Holdtime timers** | 60 s / **180 s** | 30 s / **120 s** |
| **Per-interface disable** | `no cdp enable` (all-or-nothing) | `no lldp transmit` / `no lldp receive` (directional) |

**Verification:**
- `show cdp neighbors` / `show cdp neighbors detail` (shows neighbor IP!)
- `show cdp interface gi0/2` — verify CDP is disabled on edge ports
- `show lldp neighbors` / `show lldp neighbors detail`

---

## MAC Address Table (CAM) Mechanics

When a switch receives a frame with an **unknown source MAC** and **unknown destination MAC** on `Gi0/1` (VLAN 10):
1. **Learn:** records the source MAC → `Gi0/1` (VLAN 10) in the MAC address table (default aging: 300 s).
2. **Flood:** forwards the frame out **all ports in VLAN 10 and trunks allowing VLAN 10, EXCEPT the ingress port (`Gi0/1`)**.

**Verification:** `show mac address-table dynamic`---

## EtherChannel (LACP & PAgP)

**L2 EtherChannel Configuration:**
```cisco
! 1. Shut down member ports first to avoid transient mismatches / err-disable
interface range GigabitEthernet0/0 - 1
 shutdown
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99,999
 switchport nonegotiate
 channel-group 1 mode active              ! LACP: active/passive | PAgP: desirable/auto | Static: on

! 2. Configure logical Port-Channel interface
interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99,999
 switchport nonegotiate

! 3. Bring member ports back up
interface range GigabitEthernet0/0 - 1
 no shutdown

! Global load-balancing method (NOTE: "port-channel", not "etherchannel")
port-channel load-balance src-dst-ip
```

**L3 (Routed) EtherChannel Configuration:**
```cisco
interface range GigabitEthernet0/0 - 1
 no switchport
 channel-group 1 mode active

interface Port-channel1
 no switchport
 ip address 10.0.0.1 255.255.255.252
```

**Negotiation Matrix:**
| Protocol | Mode A | Mode B | Forms EtherChannel? |
|---|---|---|---|
| **LACP** (802.3ad) | `active` | `active` or `passive` | **Yes** |
| **LACP** (802.3ad) | `passive` | `passive` | **No** |
| **PAgP** (Cisco) | `desirable` | `desirable` or `auto` | **Yes** |
| **PAgP** (Cisco) | `auto` | `auto` | **No** |
| **Static** | `on` | `on` | **Yes** |
| **Mismatch** | `on` | `active` / `desirable` / `passive` / `auto` | **NO! (`on` disables negotiation protocols)** |

**Mandatory Port Matching Criteria:**
1. Speed & Duplex
2. Switchport mode (`access` vs `trunk`) and DTP settings (`nonegotiate`)
3. Access VLAN (if access) OR Native VLAN + Allowed VLAN list (if trunk)
4. STP port settings (cost, priority, PortFast)

**Verification & Key Flags:**
- `show etherchannel summary`
  - **`SU`** — Layer 2, in use | **`RU`** — Layer 3, in use
  - **`P`** — Bundled in port-channel | **`I`** — Stand-alone | **`s`** — Suspended | **`H`** — Hot-standby (LACP only) | **`D`** — Down
- `show interfaces trunk` — shows `Po1`, `Po2` instead of physical member ports
- `show etherchannel load-balance` — shows active hashing algorithm

**CCNA Exam Gotchas:**
- **LACP Link Limits:** max **8 active** links + up to **8 hot-standby (`H`)** = **16 total** ports per group (PAgP max: **8**, no hot-standby).
- **Single-Flow Bandwidth:** A single TCP session between two hosts hashes to **one physical link** (e.g., max 1 Gbps on a 2×1 Gbps bundle) to prevent out-of-order packets. Aggregate bandwidth benefits multiple concurrent flows.
- **Subnetting reminder (`</24`):** Always calculate usable hosts as $2^{32 - \text{prefix}} - 2$ (e.g., `/19` has $2^{13} - 2 = 8190$ hosts, not $32 - 2$).
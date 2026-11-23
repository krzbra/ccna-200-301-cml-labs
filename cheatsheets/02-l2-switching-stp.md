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

**Verification:** `show mac address-table dynamic`
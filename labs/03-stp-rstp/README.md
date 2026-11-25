# Lab 03: STP & Rapid PVST+ (Root Bridge, Path Cost, PortFast & BPDU Guard)

**Date:** 2026-11-25  
**CML Nodes:** 3× `IOSvL2` (`SW1`, `SW2`, `SW3`), 5× `Alpine Linux` (`PC1`–`PC4`, `ADMIN-PC`)  
**Topology Export:** [`topology.yaml`](./topology.yaml)  
**Device Configs:** [`SW1.cfg`](./configs/SW1.cfg) | [`SW2.cfg`](./configs/SW2.cfg) | [`SW3.cfg`](./configs/SW3.cfg)

---

## Topology (Closed L2 Triangle)

```mermaid
graph TD
    PC1[PC1<br>VLAN 10: .11] ---|Gi0/1 Edge| SW1
    PC3[PC3<br>VLAN 20: .11] ---|Gi0/2 Edge| SW1
    ADMIN[ADMIN-PC<br>VLAN 99: .10] ---|Gi0/2 Edge| SW2
    PC2[PC2<br>VLAN 10: .12] ---|Gi0/1 Edge| SW3
    PC4[PC4<br>VLAN 20: .12] ---|Gi0/2 Edge| SW3

    SW1((SW1<br>Root V10: 24586<br>Sec V20: 8212)) ===|Gi0/0 — Gi0/0<br>802.1Q Trunk| SW2((SW2<br>Root V20: 4116<br>Sec V10: 28682))
    SW2 ===|Gi0/1 — Gi0/0<br>802.1Q Trunk| SW3((SW3<br>Root V99/999: MAC<br>Altn BLK V10: Gi0/0<br>Altn BLK V20: Gi0/3))
    SW1 ===|Gi0/3 — Gi0/3<br>802.1Q Trunk| SW3
```

---

## Lab Objectives
- [x] Clone Lab 01 topology and close the Layer 2 loop by connecting `SW1 (Gi0/3)` ↔ `SW3 (Gi0/3)` as an 802.1Q trunk
- [x] Verify **Rapid PVST+** (`rstp`) operation across all switches
- [x] Implement **Per-VLAN Root Bridge Load Balancing**:
  - **VLAN 10:** `SW1` Primary (`root primary` → `24576 + 10`), `SW2` Secondary (`root secondary` → `28672 + 10`)
  - **VLAN 20:** `SW2` Primary (manual `priority 4096` → `4116`), `SW1` Secondary (manual `priority 8192` → `8212`)
- [x] Manipulate Root Port selection on `SW3` for VLAN 10 via per-VLAN interface cost (`spanning-tree vlan 10 cost 20`), then restore default cost (`4`)
- [x] Harden all host-facing access ports with **PortFast (`edge`)** and **BPDU Guard**
- [x] Trigger and recover from a live **BPDU Guard `err-disabled`** event on an inter-switch link (`SW3 Gi0/3`)
- [x] Save running configuration to NVRAM (`copy running-config startup-config`)

---

## Per-VLAN Spanning Tree Summary

| VLAN | Root Bridge | Root Priority (Base + ExtSysID) | Secondary Root | Blocked Port (`Altn BLK`) |
|---|---|---|---|---|
| **10 (`USERS`)** | `SW1` (`5254.0043.8ee4`) | `24586` (`24576 + 10`) | `SW2` (`28682`) | `SW3 Gi0/0` |
| **20 (`SERVERS`)** | `SW2` (`5254.00c6.b66a`) | `4116` (`4096 + 20`) | `SW1` (`8212`) | `SW3 Gi0/3` |
| **99 (`MGMT`)** | `SW3` (`5254.003a.7049`) | `32867` (`32768 + 99`, lowest MAC) | — | `SW2 Gi0/0` |
| **999 (`NATIVE`)** | `SW3` (`5254.003a.7049`) | `33767` (`32768 + 999`, lowest MAC) | — | `SW2 Gi0/0` |

---

## Key Configuration Snippets

```cisco
! Global Rapid PVST+ mode (all switches)
spanning-tree mode rapid-pvst

! SW1 — Root Bridge for VLAN 10 (macro) & Secondary for VLAN 20 (manual)
spanning-tree vlan 10 root primary
spanning-tree vlan 20 priority 8192

! SW2 — Secondary for VLAN 10 (macro) & Root Bridge for VLAN 20 (manual)
spanning-tree vlan 10 root secondary
spanning-tree vlan 20 priority 4096

! Reset previously shut-down port Gi0/3 before converting to trunk (SW1 & SW3)
default interface GigabitEthernet0/3
interface GigabitEthernet0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99,999
 switchport nonegotiate
 no shutdown

! Host-facing edge port hardening (example: SW1)
interface range GigabitEthernet0/1 - 2
 spanning-tree portfast edge
 spanning-tree bpduguard enable
```

---

## Verification Outputs

### `SW1` — Root Bridge for VLAN 10 & Secondary for VLAN 20 (`SW1# show spanning-tree`)
```text
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    24586
             Address     5254.0043.8ee4
             This bridge is the root
  Bridge ID  Priority    24586  (priority 24576 sys-id-ext 10)

Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Gi0/0               Desg FWD 4         128.1    P2p 
Gi0/1               Desg FWD 4         128.2    P2p Edge 
Gi0/3               Desg FWD 4         128.4    P2p 

VLAN0020
  Spanning tree enabled protocol rstp
  Root ID    Priority    4116
             Address     5254.00c6.b66a
             Cost        4
             Port        1 (GigabitEthernet0/0)
  Bridge ID  Priority    8212   (priority 8192 sys-id-ext 20)

Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Gi0/0               Root FWD 4         128.1    P2p 
Gi0/2               Desg FWD 4         128.3    P2p Edge 
Gi0/3               Desg FWD 4         128.4    P2p 
```

### `SW3` — Per-VLAN Load Balancing Verification (`SW3# show spanning-tree`)
```text
VLAN0010
  Root ID    Priority    24586  (SW1)
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Gi0/0               Altn BLK 4         128.1    P2p 
Gi0/1               Desg FWD 4         128.2    P2p Edge 
Gi0/3               Root FWD 4         128.4    P2p 

VLAN0020
  Root ID    Priority    4116   (SW2)
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Gi0/0               Root FWD 4         128.1    P2p 
Gi0/2               Desg FWD 4         128.3    P2p Edge 
Gi0/3               Altn BLK 4         128.4    P2p 
```

### PortFast & BPDU Guard Verification (`SW1# show spanning-tree interface gi0/1 detail`)
```text
 Port 2 (GigabitEthernet0/1) of VLAN0010 is designated forwarding 
   Port path cost 4, Port priority 128, Port Identifier 128.2.
   The port is in the portfast edge mode
   Link type is point-to-point by default
   Bpdu guard is enabled
   BPDU: sent 751, received 0
```

---

## Lessons Learned & Gotchas
- **Natural MAC Tie-Breaker in Action:** On VLANs `99` and `999` (default priority `32768`), `SW3` (`5254.003a.7049`) won Root Bridge purely by having the lowest MAC address (`003a` < `0043` < `00c6`), and `SW1` won Designated Port over `SW2` on their shared link, pushing `Altn BLK` to `SW2 Gi0/0`.
- **Verification Depth:** `show spanning-tree` confirms `Edge` (PortFast), but confirming **BPDU Guard** requires `show spanning-tree interface <int> detail` (or `show spanning-tree summary` if configured globally).
- **Theory Areas Marked for Friday Review:** IEEE 802.1D-1998 path costs (`100 / 19 / 4 / 2`, 2×1G EtherChannel = `3`), exact 4-step Root Port tie-breaker order, RSTP's 3 states (`Discarding / Learning / Forwarding`), and `Root Guard` vs `Loop Guard` vs `BPDU Guard`.
# Lab 01: IOS Basics, VLANs, 802.1Q Trunking, SSHv2 & CDP/LLDP

**Date:** 2026-11-23  
**CML Nodes:** 3× `IOSvL2` (`SW1`, `SW2`, `SW3`), 5× `Alpine Linux` (`PC1`–`PC4`, `ADMIN-PC`)  
**Topology Export:** [`topology.yaml`](./topology.yaml) *(export from CML after completing the lab)*

---

## Topology

```mermaid
graph LR
    PC1[PC1<br>VLAN 10: 10.10.10.11/24] ---|Gi0/1| SW1
    PC3[PC3<br>VLAN 20: 10.10.20.11/24] ---|Gi0/2| SW1

    SW1((SW1<br>SVI99: .1)) ===|Gi0/0 — Gi0/0<br>802.1Q Trunk / Native 999| SW2((SW2<br>SVI99: .2))
    ADMIN[ADMIN-PC<br>VLAN 99: 10.10.99.10/24] ---|Gi0/2| SW2

    SW2 ===|Gi0/1 — Gi0/0<br>802.1Q Trunk / Native 999| SW3((SW3<br>SVI99: .3))
    SW3 ---|Gi0/1| PC2[PC2<br>VLAN 10: 10.10.10.12/24]
    SW3 ---|Gi0/2| PC4[PC4<br>VLAN 20: 10.10.20.12/24]
```

---

## Lab Objectives
- [ ] Configure hostnames, MOTD banner, `no ip domain-lookup`, `logging synchronous`, and encrypted passwords
- [ ] Harden remote access with **SSHv2 only** (RSA 2048-bit, domain `ccnalab.local`, local user `admin`, Telnet blocked)
- [ ] Create VLANs: `10` (`USERS`), `20` (`SERVERS`), `30` (`GUEST`), `99` (`MGMT`), `999` (`NATIVE`)
- [ ] Configure static access ports with DTP disabled (`switchport nonegotiate`) and shut down unused ports
- [ ] Configure static 802.1Q trunks between `SW1–SW2` and `SW2–SW3` with Native VLAN `999`, allowed VLANs `10,20,99,999`, and DTP disabled
- [ ] Configure management SVI (`Vlan99`) on all switches
- [ ] Enable LLDP globally and disable CDP on host-facing edge ports
- [ ] Save running configuration to NVRAM (`copy running-config startup-config`)

---

## Addressing & Port Mapping

| Device | Interface | Mode / VLAN | IPv4 Address | Connected To |
|---|---|---|---|---|
| **SW1** | `Gi0/0` | Trunk (Native 999, Allowed: 10,20,99,999) | — | `SW2 (Gi0/0)` |
| **SW1** | `Gi0/1` | Access — VLAN 10 (`USERS`) | — | `PC1` |
| **SW1** | `Gi0/2` | Access — VLAN 20 (`SERVERS`) | — | `PC3` |
| **SW1** | `Vlan99` | SVI — Management | `10.10.99.1/24` | — |
| **SW2** | `Gi0/0` | Trunk (Native 999, Allowed: 10,20,99,999) | — | `SW1 (Gi0/0)` |
| **SW2** | `Gi0/1` | Trunk (Native 999, Allowed: 10,20,99,999) | — | `SW3 (Gi0/0)` |
| **SW2** | `Gi0/2` | Access — VLAN 99 (`MGMT`) | — | `ADMIN-PC` |
| **SW2** | `Vlan99` | SVI — Management | `10.10.99.2/24` | — |
| **SW3** | `Gi0/0` | Trunk (Native 999, Allowed: 10,20,99,999) | — | `SW2 (Gi0/1)` |
| **SW3** | `Gi0/1` | Access — VLAN 10 (`USERS`) | — | `PC2` |
| **SW3** | `Gi0/2` | Access — VLAN 20 (`SERVERS`) | — | `PC4` |
| **SW3** | `Vlan99` | SVI — Management | `10.10.99.3/24` | — |
| **PC1** | `eth0` | VLAN 10 (`USERS`) | `10.10.10.11/24` | `SW1 (Gi0/1)` |
| **PC2** | `eth0` | VLAN 10 (`USERS`) | `10.10.10.12/24` | `SW3 (Gi0/1)` |
| **PC3** | `eth0` | VLAN 20 (`SERVERS`) | `10.10.20.11/24` | `SW1 (Gi0/2)` |
| **PC4** | `eth0` | VLAN 20 (`SERVERS`) | `10.10.20.12/24` | `SW3 (Gi0/2)` |
| **ADMIN-PC** | `eth0` | VLAN 99 (`MGMT`) | `10.10.99.10/24` | `SW2 (Gi0/2)` |

---

## Key Configuration Snippets

> *Wklej tutaj po skończeniu labu najważniejsze wycinki (SSH, trunking, CDP hardening). Pełne konfiguracje wrzuć do folderu `./configs/` (`SW1.cfg`, `SW2.cfg`, `SW3.cfg`).*

```cisco
! Paste key config snippets here
```

---

## Verification Outputs

### Trunk Status (`SW2# show interfaces trunk`)
```text
! Paste output here
```

### VLAN Database (`SW2# show vlan brief`)
```text
! Paste output here
```

### Neighbor Discovery (`SW2# show cdp neighbors` & `show lldp neighbors`)
```text
! Paste output here
```

### Connectivity & SSH Checks
- [ ] `PC1` → `PC2` ping succeeds (same VLAN 10 across trunks)
- [ ] `PC3` → `PC4` ping succeeds (same VLAN 20 across trunks)
- [ ] `PC1` → `PC3` ping fails (isolated VLANs, no L3 routing)
- [ ] `ADMIN-PC` → SSH to `10.10.99.1`, `.2`, `.3` succeeds with MOTD banner; Telnet refused

---

## Lessons Learned & Gotchas
- *(Dopiszesz po labie 2–3 zdania o tym, na czym się zatrzymałeś lub co warto zapamiętać przed egzaminem)*
# Lab 01: IOS Basics, VLANs, 802.1Q Trunking, SSHv2 & CDP/LLDP

**Date:** 2026-11-23  
**CML Nodes:** 3× `IOSvL2` (`SW1`, `SW2`, `SW3`), 5× `Alpine Linux` (`PC1`–`PC4`, `ADMIN-PC`)  
**Topology Export:** [`topology.yaml`](./topology.yaml)  
**Device Configs:** [`SW1.cfg`](./configs/SW1.cfg) | [`SW2.cfg`](./configs/SW2.cfg) | [`SW3.cfg`](./configs/SW3.cfg)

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
- [x] Configure hostnames, MOTD banner, `no ip domain-lookup`, `logging synchronous`, and encrypted passwords
- [x] Harden remote access with **SSHv2 only** (RSA 2048-bit, domain `ccnalab.local`, local user `admin`, Telnet blocked)
- [x] Create VLANs: `10` (`USERS`), `20` (`SERVERS`), `30` (`GUEST`), `99` (`MGMT`), `999` (`NATIVE`)
- [x] Configure static access ports with DTP disabled (`switchport nonegotiate`) and isolate unused ports
- [x] Configure static 802.1Q trunks between `SW1–SW2` and `SW2–SW3` with Native VLAN `999`, allowed VLANs `10,20,99,999`, and DTP disabled
- [x] Configure management SVI (`Vlan99`) on all switches
- [x] Enable LLDP globally and disable CDP on host-facing edge ports
- [x] Save running configuration to NVRAM (`copy running-config startup-config`)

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
| **SW2** | `Gi0/3` | Unused — VLAN 30 (`GUEST`) / shutdown | — | — |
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

## Key Configuration Snippets (`SW2`)

```cisco
! Base Hardening & SSHv2
hostname SW2
no ip domain-lookup
ip domain-name ccnalab.local
service password-encryption
username admin privilege 15 secret Admin123!
crypto key generate rsa modulus 2048
ip ssh version 2

line vty 0 4
 login local
 logging synchronous
 transport input ssh

! 802.1Q Static Trunk with Native VLAN 999 & Pruned Allowed List
interface range GigabitEthernet0/0 - 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99,999
 switchport nonegotiate

! Edge Access Port Hardening (CDP Disabled)
interface GigabitEthernet0/2
 switchport mode access
 switchport access vlan 99
 switchport nonegotiate
 no cdp enable

! Global LLDP & Management SVI
lldp run
interface Vlan99
 ip address 10.10.99.2 255.255.255.0
 no shutdown
```

---

## Verification Outputs (`SW2`)

### Trunk Status (`SW2# show interfaces trunk`)
```text
Port        Mode             Encapsulation  Status        Native vlan
Gi0/0       on               802.1q         trunking      999
Gi0/1       on               802.1q         trunking      999

Port        Vlans allowed on trunk
Gi0/0       10,20,99,999
Gi0/1       10,20,99,999

Port        Vlans allowed and active in management domain
Gi0/0       10,20,99,999
Gi0/1       10,20,99,999

Port        Vlans in spanning tree forwarding state and not pruned
Gi0/0       10,20,99,999
Gi0/1       10,20,99,999
```

### VLAN Database (`SW2# show vlan brief`)
```text
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    
10   USERS                            active    
20   SERVERS                          active    
30   GUEST                            active    Gi0/3
99   MGMT                             active    Gi0/2
999  NATIVE                           active    
1002 fddi-default                     act/unsup 
1003 token-ring-default               act/unsup 
1004 fddinet-default                  act/unsup 
1005 trnet-default                    act/unsup 
```

### Neighbor Discovery & Edge Hardening (`SW2`)
```text
SW2# show cdp neighbors
Device ID        Local Intrfce     Holdtme    Capability  Platform  Port ID
SW1.ccnalab.local
                 Gig 0/0           146             R S I            Gig 0/0
SW3.ccnalab.local
                 Gig 0/1           145             R S I            Gig 0/0
Total cdp entries displayed : 2

SW2# show lldp neighbors
Device ID           Local Intf     Hold-time  Capability      Port ID
SW3.ccnalab.local   Gi0/1          120        R               Gi0/0
SW1.ccnalab.local   Gi0/0          120        R               Gi0/0
Total entries displayed: 2

SW2# show cdp interface gi0/2
 CDP is not enabled on interface GigabitEthernet0/2
```

### Connectivity & SSH Checks
- [x] `PC1` → `PC2` ping succeeds (same VLAN 10 across trunks)
- [x] `PC3` → `PC4` ping succeeds (same VLAN 20 across trunks)
- [x] `PC1` → `PC3` ping fails (isolated VLANs, no L3 routing)
- [x] `ADMIN-PC` → SSH to `10.10.99.1`, `.2`, `.3` succeeds with MOTD banner; Telnet refused

---

## Lessons Learned & Gotchas
- **SSH version `1.99` vs `2.0`:** Generating a 2048-bit RSA key enables SSH in compatibility mode (`1.99` — both v1 and v2). Enforcing SSHv2 strictly requires `ip ssh version 2` in global config.
- **VTY Hygiene:** Always include `logging synchronous` under `line vty 0 4` (and verify `line vty 5 15` is secured or disabled).
- **Modern OpenSSH vs Legacy IOSvL2:** Alpine Linux's OpenSSH client rejects SHA-1 KEX and `ssh-rsa` host keys offered by IOS 15.2 by default. Resolved via `~/.ssh/config` (documented in [`troubleshooting-log.md`](../../troubleshooting-log.md)).
- **IOSvL2 Trunk Prerequisite:** `switchport trunk encapsulation dot1q` must be configured before `switchport mode trunk`.
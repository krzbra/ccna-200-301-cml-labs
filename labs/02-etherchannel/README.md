# Lab 02: EtherChannel (LACP & PAgP), Load-Balancing & Failover

**Date:** 2026-11-24  
**CML Nodes:** 3× `IOSvL2` (`SW1`, `SW2`, `SW3`), 5× `Alpine Linux` (`PC1`–`PC4`, `ADMIN-PC`)  
**Topology Export:** [`topology.yaml`](./topology.yaml)  
**Device Configs:** [`SW1.cfg`](./configs/SW1.cfg) | [`SW2.cfg`](./configs/SW2.cfg) | [`SW3.cfg`](./configs/SW3.cfg)

---

## Topology

```mermaid
graph LR
    PC1[PC1<br>VLAN 10: 10.10.10.11/24] ---|Gi0/1| SW1
    PC3[PC3<br>VLAN 20: 10.10.20.11/24] ---|Gi0/2| SW1

    SW1((SW1<br>SVI99: .1)) ===|Po1 — LACP active/passive<br>SW2: Gi0/0 + Gi0/3| SW2((SW2<br>SVI99: .2))
    ADMIN[ADMIN-PC<br>VLAN 99: 10.10.99.10/24] ---|Gi0/2| SW2

    SW2 ===|Po2 — PAgP desirable/auto<br>SW2: Gi0/1 + Gi1/0| SW3((SW3<br>SVI99: .3))
    SW3 ---|Gi0/1| PC2[PC2<br>VLAN 10: 10.10.10.12/24]
    SW3 ---|Gi0/2| PC4[PC4<br>VLAN 20: 10.10.20.12/24]
```

---

## Lab Objectives
- [x] Expand Lab 01 topology with redundant inter-switch links (adding extra interfaces to `IOSvL2` via Stop + Wipe in CML)
- [x] Configure **Port-Channel 1** using **LACP (802.3ad)** between `SW1` (`active`) and `SW2` (`passive`)
- [x] Configure **Port-Channel 2** using **PAgP (Cisco)** between `SW2` (`desirable`) and `SW3` (`auto`)
- [x] Apply 802.1Q trunk parameters (`Native VLAN 999`, allowed `10,20,99,999`, `nonegotiate`) consistently across logical Port-Channel interfaces
- [x] Verify EtherChannel load-balancing method (`src-dst-ip`)
- [x] Verify member port failover and troubleshoot parameter mismatches (`vlan.dat` loss after Wipe & missing `switchport nonegotiate`)
- [x] Save running configuration to NVRAM (`copy running-config startup-config`)

---

## EtherChannel Mapping

| Logical Interface | Protocol | Local Device & Ports | Negotiation Mode | Trunk Settings |
|---|---|---|---|---|
| **Po1** | **LACP** (802.3ad) | `SW1` ↔ `SW2` (`Gi0/0`, `Gi0/3`) | `SW1`: `active` / `SW2`: `passive` | 802.1Q, Native `999`, Allowed `10,20,99,999`, DTP Off |
| **Po2** | **PAgP** (Cisco) | `SW2` (`Gi0/1`, `Gi1/0`) ↔ `SW3` | `SW2`: `desirable` / `SW3`: `auto` | 802.1Q, Native `999`, Allowed `10,20,99,999`, DTP Off |

---

## Key Configuration Snippets (`SW2`)

```cisco
! Restore Native VLAN after CML Wipe (vlan.dat is separate from running-config)
vlan 999
 name NATIVE

! Global EtherChannel Load-Balancing
port-channel load-balance src-dst-ip

! Po1: LACP Passive (toward SW1)
interface range GigabitEthernet0/0, GigabitEthernet0/3
 shutdown
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99,999
 switchport nonegotiate
 channel-group 1 mode passive

interface Port-channel1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99,999
 switchport nonegotiate

interface range GigabitEthernet0/0, GigabitEthernet0/3
 no shutdown

! Po2: PAgP Desirable (toward SW3)
interface range GigabitEthernet0/1, GigabitEthernet1/0
 shutdown
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99,999
 switchport nonegotiate
 channel-group 2 mode desirable

interface Port-channel2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99,999
 switchport nonegotiate

interface range GigabitEthernet0/1, GigabitEthernet1/0
 no shutdown
```

---

## Verification Outputs (`SW2`)

### Bundle Status (`SW2# show etherchannel summary`)
```text
Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Gi0/0(P)    Gi0/3(P)    
2      Po2(SU)         PAgP      Gi0/1(P)    Gi1/0(P)
```

### Logical Trunks (`SW2# show interfaces trunk` — post VLAN 999 fix)
```text
Port        Mode             Encapsulation  Status        Native vlan
Po1         on               802.1q         trunking      999
Po2         on               802.1q         trunking      999

Port        Vlans allowed on trunk
Po1         10,20,99,999
Po2         10,20,99,999

Port        Vlans allowed and active in management domain
Po1         10,20,99,999
Po2         10,20,99,999

Port        Vlans in spanning tree forwarding state and not pruned
Po1         10,20,99,999
Po2         10,20,99,999
```

### Load-Balancing (`SW2# show etherchannel load-balance`)
```text
EtherChannel Load-Balancing Configuration:
        src-dst-ip

EtherChannel Load-Balancing Addresses Used Per-Protocol:
Non-IP: Source XOR Destination MAC address
  IPv4: Source XOR Destination IP address
  IPv6: Source XOR Destination IP address
```

---

## Lessons Learned & Gotchas
- **Parameter consistency is strict:** Even a single missing `switchport nonegotiate` on one member interface prevents clean bundling and causes EtherChannel misconfiguration until both member ports match identically.
- **CML Wipe clears `vlan.dat`:** Restoring a switch's `running-config` in VTP Server/Client mode does **not** recreate VLANs stored in `vlan.dat`. Always check `Vlans allowed and active in management domain` in `show interfaces trunk` — missing VLAN `999` showed up there immediately.
- **Global command naming quirk:** Verification uses `show etherchannel load-balance`, while configuration uses `port-channel load-balance <method>` in global config mode.
# Lab 10: IPv6 Static Routing (Floating Static + Link-Local) → OSPFv3 (`Area 0`)

**Date:** 2026-12-02  
**Duration:** 2h 00m (`2.0 h`)  
**CML Nodes:** 3× `IOSv` (`R1`, `R2`, `R3`), 2× `Alpine Linux` (`PC1`, `PC2`)  
**Topology Export:** [`topology.yaml`](./topology.yaml)  
**Device Configs:** [`R1.cfg`](./configs/R1.cfg) | [`R2.cfg`](./configs/R2.cfg) | [`R3.cfg`](./configs/R3.cfg)

---

## Topology & OSPFv3 Design (Stage B — Dual-Stack Final State)

```mermaid
graph LR
    PC1[PC1 — SLAAC<br>2001:db8:acad:10::/64] ---|Gi0/2 passive<br>Cost 10| R1((R1<br>RID: 1.1.1.1<br>LLA: fe80::1))
    R1 ---|2001:db8:acad:12::/64<br>Broadcast, Cost 10| R2((R2<br>RID: 2.2.2.2<br>LLA: fe80::2<br>DR on Gi0/0))
    R2 ---|2001:db8:acad:23::/64<br>Broadcast, Cost 10| R3((R3<br>RID: 3.3.3.3<br>LLA: fe80::3<br>default-info originate<br>Lo0: fd00:1::3/64<br>Lo100: 2001:db8:ffff::8/128))
    R1 -.-|2001:db8:acad:13::/64<br>point-to-point<br>Cost 50 Backup| R3
    R3 ---|Gi0/2 passive<br>Cost 10| PC2[PC2 — SLAAC<br>2001:db8:acad:30::/64]
```

---

## Lab Objectives
- [x] **Warm-up (IPv6 Prefix Matching, EUI-64, `/56` & `/48` Subnetting, OSPF Multicast):** 2.7 / 4
- [x] **Stage A — IPv6 Static & Floating Static Routing:** Configured primary IPv6 static routes via `R2`, default route `::/0` to simulated Internet `2001:db8:ffff::8/128` (`R3 Lo100`), and backup Floating Static Route (`AD 5`) across `R1 ↔ R3` using a Link-Local next-hop (`GigabitEthernet0/1 fe80::3 5`); verified live failover on `R1 Gi0/0` `shutdown`
- [x] **Stage B — Migration to OSPFv3 (`Area 0`):** Removed static routes (retaining `ipv6 route ::/0 Null0` on `R3`), enabled `ipv6 router ospf 1` with manual 32-bit Router IDs and `auto-cost reference-bandwidth 10000`, bound interfaces directly via `ipv6 ospf 1 area 0`, configured `point-to-point` + `cost 50` on the backup link, and originated `OE2 ::/0` via `default-information originate`
- [x] **End-to-End Dual-Stack Verification:** Confirmed `0%` packet loss from `PC1` to `PC2` (`2001:db8:acad:30::/64`), ULA `fd00:1::3`, and simulated Internet `2001:db8:ffff::8`, plus bidirectional OSPFv3 failover

---

## Key Configuration Snippets

### Stage A — Floating Static Route with Link-Local Next-Hop (`R1`)
```cisco
ipv6 route 2001:db8:acad:30::/64 2001:db8:acad:12::2
ipv6 route 2001:db8:acad:30::/64 GigabitEthernet0/1 fe80::3 5
ipv6 route ::/0 2001:db8:acad:12::2
```

### Stage B — OSPFv3 Process & Interface Activation (`R1` & `R3`)
```cisco
! --- R1 ---
ipv6 router ospf 1
 router-id 1.1.1.1
 auto-cost reference-bandwidth 10000
 passive-interface GigabitEthernet0/2
!
interface GigabitEthernet0/0
 ipv6 ospf 1 area 0
!
interface GigabitEthernet0/1
 ipv6 ospf 1 area 0
 ipv6 ospf network point-to-point
 ipv6 ospf cost 50
!
interface GigabitEthernet0/2
 ipv6 ospf 1 area 0

! --- R3 ---
ipv6 route ::/0 Null0
!
ipv6 router ospf 1
 router-id 3.3.3.3
 auto-cost reference-bandwidth 10000
 passive-interface GigabitEthernet0/2
 default-information originate
!
interface Loopback0
 ipv6 ospf 1 area 0
! (Loopback100 2001:db8:ffff::8/128 intentionally excluded from OSPFv3)
```

---

## Verification Outputs

### Stage A — Floating Static Failover After `R1 Gi0/0` `shutdown`
```text
R1# show ipv6 route static
S   2001:DB8:ACAD:30::/64 [5/0]
     via FE80::3, GigabitEthernet0/1
```

### Stage B — OSPFv3 Neighbors & Routing Table (`R1`)
```text
R1# show ipv6 ospf neighbor
            OSPFv3 Router with ID (1.1.1.1) (Process ID 1)

Neighbor ID     Pri   State           Dead Time   Interface ID    Interface
3.3.3.3           0   FULL/  -        00:00:39    2               GigabitEthernet0/1
2.2.2.2           1   FULL/DR         00:00:32    2               GigabitEthernet0/0

R1# show ipv6 route ospf
OE2 ::/0 [110/1], tag 1
     via FE80::2, GigabitEthernet0/0
O   2001:DB8:ACAD:23::/64 [110/20]
     via FE80::2, GigabitEthernet0/0
O   2001:DB8:ACAD:30::/64 [110/30]
     via FE80::2, GigabitEthernet0/0
O   FD00:1::3/128 [110/20]
     via FE80::2, GigabitEthernet0/0
```

### End-to-End IPv6 Connectivity (`PC1`)
```text
PC1$ ping -6 -c 3 2001:db8:acad:30:5054:ff:feda:4e2d
3 packets transmitted, 3 packets received, 0% packet loss (avg 1.524 ms)

PC1$ ping -6 -c 3 2001:db8:ffff::8
3 packets transmitted, 3 packets received, 0% packet loss (avg 2.629 ms)
```
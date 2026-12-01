# Lab 09: IPv6 Addressing (GUA, ULA, Link-Local), EUI-64, SLAAC & Dual-Stack

**Date:** 2026-12-01  
**Duration:** 1h 30m (`1.5 h`)  
**CML Nodes:** 3× `IOSv` (`R1`, `R2`, `R3`), 2× `Alpine Linux` (`PC1`, `PC2`)  
**Topology Export:** [`topology.yaml`](./topology.yaml)  
**Device Configs:** [`R1.cfg`](./configs/R1.cfg) | [`R2.cfg`](./configs/R2.cfg) | [`R3.cfg`](./configs/R3.cfg)

---

## Topology & IPv6 Addressing (Dual-Stack over Day 08 OSPF)

```mermaid
graph LR
    PC1[PC1 — SLAAC<br>2001:db8:acad:10:5054:ff:fe8a:f53f/64<br>GW: fe80::1] ---|Gi0/2| R1((R1<br>LLA: fe80::1<br>Gi0/0: :12::1<br>Gi0/1: :13::1<br>Gi0/2: :10::1))
    R1 ---|2001:db8:acad:12::/64| R2((R2<br>LLA: fe80::2<br>Gi0/0: :12::2<br>Gi0/1: :23::2))
    R2 ---|2001:db8:acad:23::/64| R3((R3<br>LLA: fe80::3 on WAN<br>Gi0/0: :13::3<br>Gi0/1: :23::3<br>Gi0/2: :30::/64 EUI-64<br>Lo0: fd00:1::3/64 ULA))
    R1 ---|2001:db8:acad:13::/64| R3
    R3 ---|Gi0/2| PC2[PC2 — SLAAC<br>2001:db8:acad:30:5054:ff:fe50:f2ec/64<br>GW: fe80::5054:ff:fef4:fede]
```

---

## Lab Objectives
- [x] **Warm-up (OSPF RID/DR, IPv6 Shortening/Expansion, EUI-64):** 2.5 / 4
- [x] **Dual-Stack Activation:** Enabled `ipv6 unicast-routing` globally on `R1`, `R2`, and `R3` alongside existing IPv4/OSPFv2
- [x] **GUA, ULA & Manual Link-Local:** Configured `/64` GUA transit/LAN prefixes, reused manual Link-Local addresses (`fe80::1`/`::2`/`::3`) across router interfaces, and added ULA `fd00:1::3/64` on `R3 Loopback0`
- [x] **EUI-64 & SLAAC Verification:** Configured `R3 Gi0/2` with `eui-64`, verified automatic SLAAC addressing and Link-Local default gateways on `PC1` and `PC2`, and inspected NDP neighbor tables (`show ipv6 neighbors`)

---

## Key Configuration Snippets

### `R1` (Dual-Stack GUA + Manual Link-Local Reuse)
```cisco
ipv6 unicast-routing
!
interface GigabitEthernet0/0
 ipv6 address 2001:DB8:ACAD:12::1/64
 ipv6 address FE80::1 link-local
!
interface GigabitEthernet0/1
 ipv6 address 2001:DB8:ACAD:13::1/64
 ipv6 address FE80::1 link-local
!
interface GigabitEthernet0/2
 ipv6 address 2001:DB8:ACAD:10::1/64
 ipv6 address FE80::1 link-local
```

### `R3` (EUI-64 on LAN & ULA on Loopback0)
```cisco
ipv6 unicast-routing
!
interface GigabitEthernet0/2
 ipv6 address 2001:DB8:ACAD:30::/64 eui-64
!
interface Loopback0
 ipv6 address FD00:1::3/64
```

---

## Verification Outputs

### Router Interfaces (`R1` & `R3# show ipv6 interface brief`)
```text
R1# show ipv6 interface brief
GigabitEthernet0/0     [up/up]
    FE80::1
    2001:DB8:ACAD:12::1
GigabitEthernet0/1     [up/up]
    FE80::1
    2001:DB8:ACAD:13::1
GigabitEthernet0/2     [up/up]
    FE80::1
    2001:DB8:ACAD:10::1

R3# show ipv6 interface brief
GigabitEthernet0/0     [up/up]
    FE80::3
    2001:DB8:ACAD:13::3
GigabitEthernet0/1     [up/up]
    FE80::3
    2001:DB8:ACAD:23::3
GigabitEthernet0/2     [up/up]
    FE80::5054:FF:FEF4:FEDE
    2001:DB8:ACAD:30:5054:FF:FEF4:FEDE
Loopback0              [up/up]
    FE80::5054:FF:FED2:F91D
    FD00:1::3
```

### SLAAC Autoconfiguration (`PC1` & `PC2`)
```text
PC1$ ip -6 addr
    inet6 2001:db8:acad:10:5054:ff:fe8a:f53f/64 scope global dynamic
    inet6 fe80::5054:ff:fe8a:f53f/64 scope link
PC1$ ip -6 route
    default via fe80::1 dev eth0 metric 1024

PC2$ ip -6 addr
    inet6 2001:db8:acad:30:5054:ff:fe50:f2ec/64 scope global dynamic
    inet6 fe80::5054:ff:fe50:f2ec/64 scope link
PC2$ ip -6 route
    default via fe80::5054:ff:fef4:fede dev eth0 metric 1024
```

### Connectivity & NDP Table (`R1` & `PC1`)
```text
R1# ping 2001:db8:acad:12::2
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/1 ms

PC1$ ping -6 -c 3 2001:db8:acad:10::1
3 packets transmitted, 3 packets received, 0% packet loss (avg 1.814 ms)

R1# show ipv6 neighbors
IPv6 Address                              Age Link-layer Addr State Interface
2001:DB8:ACAD:12::2                        10 5254.00d0.fd79  STALE Gi0/0
FE80::2                                     9 5254.00d0.fd79  STALE Gi0/0
2001:DB8:ACAD:13::3                        10 5254.00d2.f91d  STALE Gi0/1
FE80::3                                     9 5254.00d2.f91d  STALE Gi0/1
2001:DB8:ACAD:10:5054:FF:FE8A:F53F          1 5254.008a.f53f  STALE Gi0/2
FE80::5054:FF:FE8A:F53F                     1 5254.008a.f53f  STALE Gi0/2
```
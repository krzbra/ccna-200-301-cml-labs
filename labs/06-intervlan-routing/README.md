# Lab 06: Inter-VLAN Routing (ROAS → L3 Switch SVI Migration)

**Date:** 2026-11-28  
**Duration:** 3h 00m (`3.0 h`)  
**CML Nodes:** 3× `IOSvL2` (`SW1`, `SW2`, `SW3`), 1× `IOSv` (`R1-DHCP`), 5× `Alpine Linux` (`PC1`–`PC4`, `ADMIN-PC`)  
**Topology Export:** [`topology.yaml`](./topology.yaml)  
**Device Configs:** [`SW1.cfg`](./configs/SW1.cfg) | [`SW2.cfg`](./configs/SW2.cfg) | [`SW3.cfg`](./configs/SW3.cfg) | [`R1-DHCP.cfg`](./configs/R1-DHCP.cfg)

---

## Target Architecture (Stage B — Multilayer Switching)

```mermaid
graph TD
    R1[R1-DHCP<br>Gi0/0: 172.16.0.1/30<br>Static: 10.10.0.0/16 → .2] ---|L3 Routed Link /30<br>Gi0/0 — Gi0/3| SW2
    PC1[PC1<br>VLAN 10: DHCP] ---|Gi0/1| SW1
    PC3[PC3<br>VLAN 20: 10.10.20.11] ---|Gi0/2| SW1
    ADMIN[ADMIN-PC<br>VLAN 99: 10.10.99.10] ---|Gi0/2| SW2
    PC2[PC2<br>VLAN 10: 10.10.10.50] ---|Gi0/1| SW3
    PC4[PC4<br>VLAN 20: 10.10.20.12] ---|Gi0/2| SW3

    SW1((SW1<br>L2 Switch<br>Vlan99: .99.1)) ===|802.1Q Trunk| SW2((SW2 — L3 Switch<br>Vlan10: 10.10.10.1 + Helper<br>Vlan20: 10.10.20.1<br>Vlan99: 10.10.99.254<br>Gi0/3: 172.16.0.2/30))
    SW2 ===|802.1Q Trunk| SW3((SW3<br>L2 Switch<br>Vlan99: .99.3))
    SW1 ===|802.1Q Trunk| SW3
```

---

## Lab Objectives
- [x] **Warm-up (VLSM, Subnetting & Longest Prefix Match):** 4 / 4 (100%)
- [x] **Stage A — Router-on-a-Stick (ROAS):** Convert `SW2 Gi0/3` to an 802.1Q trunk (`Native 999`, `Allowed 10,20,99,999`), configure subinterfaces `Gi0/0.10`, `.20`, `.99`, `.999 native` on `R1-DHCP`, set `ip default-gateway 10.10.99.254` on L2 switches, and verify cross-VLAN connectivity
- [x] **Stage B — L3 Switch Migration (SVI + Routed Port + DHCP Relay):** Decommission ROAS subinterfaces, convert `R1-DHCP Gi0/0 ↔ SW2 Gi0/3` into a `/30` routed transit link (`172.16.0.0/30`), enable `ip routing` + SVIs (`Vlan10`, `Vlan20`, `Vlan99`) on `SW2`, add `ip helper-address 172.16.0.1` on `Vlan10`, and configure static default/return routes
- [x] **Troubleshooting:** Diagnose & resolve stale `sticky` Port Security MAC on `SW1 Gi0/2` and default `ip routing` enabled on `IOSvL2` preventing `ip default-gateway` from working on L2 switches

---

## Key Configuration Snippets (Stage B Final State)

### `SW2` (Multilayer Switch — SVI, Routed Port & DHCP Relay)
```cisco
ip routing
!
interface GigabitEthernet0/3
 no switchport
 ip address 172.16.0.2 255.255.255.252
 no shutdown
!
interface Vlan10
 ip address 10.10.10.1 255.255.255.0
 ip helper-address 172.16.0.1
 no shutdown
!
interface Vlan20
 ip address 10.10.20.1 255.255.255.0
 no shutdown
!
interface Vlan99
 ip address 10.10.99.254 255.255.255.0
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 172.16.0.1
```

### `R1-DHCP` (Transit Link `/30` & Return Summary Route)
```cisco
interface GigabitEthernet0/0
 ip address 172.16.0.1 255.255.255.252
 no shutdown
!
ip route 10.10.0.0 255.255.0.0 172.16.0.2
ip dhcp relay information trust-all
```

---

## Verification Outputs

### Stage A — ROAS Verification (`R1-DHCP`, `SW2`, `PC1`)
```text
R1-DHCP# show ip interface brief
Interface                  IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0         unassigned      YES manual up                    up
GigabitEthernet0/0.10      10.10.10.1      YES manual up                    up
GigabitEthernet0/0.20      10.10.20.1      YES manual up                    up
GigabitEthernet0/0.99      10.10.99.254    YES manual up                    up
GigabitEthernet0/0.999     unassigned      YES unset  up                    up

R1-DHCP# show ip route
C        10.10.10.0/24 is directly connected, GigabitEthernet0/0.10
C        10.10.20.0/24 is directly connected, GigabitEthernet0/0.20
C        10.10.99.0/24 is directly connected, GigabitEthernet0/0.99

PC1$ ping -c 3 10.10.20.11
3 packets transmitted, 3 packets received, 0% packet loss (avg 4.974 ms)

PC1$ traceroute -n 10.10.99.1
 1  10.10.10.1  3.969 ms  2.522 ms  2.778 ms
 2  10.10.99.1  4.124 ms  *  4.360 ms
```

### Stage B — L3 Switch SVI & Routed Port Verification (`SW2`, `R1-DHCP`, `PC1`)
```text
SW2# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/3     172.16.0.2      YES manual up                    up
Vlan10                 10.10.10.1      YES manual up                    up
Vlan20                 10.10.20.1      YES manual up                    up
Vlan99                 10.10.99.254    YES manual up                    up

SW2# show ip route
Gateway of last resort is 172.16.0.1 to network 0.0.0.0
S*    0.0.0.0/0 [1/0] via 172.16.0.1
C     10.10.10.0/24 is directly connected, Vlan10
C     10.10.20.0/24 is directly connected, Vlan20
C     10.10.99.0/24 is directly connected, Vlan99
C     172.16.0.0/30 is directly connected, GigabitEthernet0/3

R1-DHCP# show ip route
S        10.10.0.0/16 [1/0] via 172.16.0.2
C        172.16.0.0/30 is directly connected, GigabitEthernet0/0

PC1$ ping -c 3 10.10.20.11
3 packets transmitted, 3 packets received, 0% packet loss (avg 3.991 ms)

PC1$ ping -c 3 10.10.99.1
3 packets transmitted, 3 packets received, 0% packet loss (avg 3.376 ms)

PC1$ traceroute -n 172.16.0.1
 1  10.10.10.1  2.142 ms  2.349 ms  1.715 ms
 2  172.16.0.1  2.204 ms  *  3.284 ms
```
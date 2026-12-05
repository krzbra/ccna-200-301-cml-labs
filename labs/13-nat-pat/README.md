# Lab 13: IPv4 NAT — Static NAT, Dynamic NAT & PAT (Overload)

**Date:** 2026-12-05  
**Duration:** 1h 30m (`1.5 h`)  
**CML Nodes:** 2× `IOSv` (`R1-EDGE`, `R2-ISP`), 1× `IOSvL2` (`SW1`), 2× `Alpine Linux` (`PC1`, `SRV1`)  
**Topology Export:** [`topology.yaml`](./topology.yaml)  
**Device Configs:** [`R1-EDGE.cfg`](./configs/R1-EDGE.cfg) | [`R2-ISP.cfg`](./configs/R2-ISP.cfg)

---

## Topology & NAT Design

```mermaid
graph LR
    PC1[PC1<br>192.168.10.10/24<br>PAT → 203.0.113.2:port] --- SW1[SW1 L2]
    SRV1[SRV1<br>192.168.10.20/24<br>Static NAT 1:1 ↔ 203.0.113.10] --- SW1
    SW1 ---|Gi0/0: 192.168.10.1<br>ip nat inside| R1((R1-EDGE<br>ACL 1 → Gi0/1 overload))
    R1 ---|Gi0/1: 203.0.113.2/28<br>ip nat outside| R2((R2-ISP<br>Gi0/0: 203.0.113.1/28<br>Lo100: 8.8.8.8/32<br>NO route to 192.168.10.0/24))
```

---

## Lab Objectives
- [x] **Warm-up (ACL & HSRP Review, RFC 1918 Ranges, Cisco NAT Terminology):** 3.3 / 4
- [x] **Baseline Proof Without NAT:** Configured `R1-EDGE` with a default route to `R2-ISP` (`203.0.113.1`) while intentionally omitting any return route to `192.168.10.0/24` on `R2-ISP`; confirmed `PC1` could not reach `8.8.8.8` before NAT
- [x] **Static NAT (1:1) for `SRV1`:** Mapped `192.168.10.20 ↔ 203.0.113.10` and verified bidirectional reachability (`SRV1 → 8.8.8.8` and inbound `R2-ISP → 203.0.113.10`)
- [x] **Dynamic NAT → PAT (Overload) Migration:** Tested pool-based Dynamic NAT (`PUB-POOL 203.0.113.5–.6`), cleared translations, and migrated to interface-based PAT (`Gi0/1 overload`) matched by Standard ACL `1`; verified Static NAT precedence for `SRV1` alongside PAT for `PC1`

---

## Key Configuration Snippets

### `R1-EDGE` (Final State: Static NAT + Interface PAT / Overload)
```cisco
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 ip nat inside
!
interface GigabitEthernet0/1
 ip address 203.0.113.2 255.255.255.240
 ip nat outside
!
ip route 0.0.0.0 0.0.0.0 203.0.113.1
!
access-list 1 permit 192.168.10.0 0.0.0.255
!
ip nat inside source static 192.168.10.20 203.0.113.10
ip nat inside source list 1 interface GigabitEthernet0/1 overload
```

---

## Verification Outputs

### Inbound Static NAT Test (`R2-ISP# ping 203.0.113.10`)
```text
R2-ISP# ping 203.0.113.10
Sending 5, 100-byte ICMP Echos to 203.0.113.10, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/3 ms
```

### Simultaneous Static NAT & PAT Translations (`R1-EDGE# show ip nat translations`)
```text
Pro  Inside global      Inside local       Outside local      Outside global
icmp 203.0.113.2:4      192.168.10.10:4    8.8.8.8:4          8.8.8.8:4
icmp 203.0.113.10:3     192.168.10.20:3    8.8.8.8:3          8.8.8.8:3
---  203.0.113.10       192.168.10.20      ---                ---
```

### NAT Statistics (`R1-EDGE# show ip nat statistics`)
```text
Total active translations: 3 (1 static, 2 dynamic; 2 extended)
Outside interfaces:
  GigabitEthernet0/1
Inside interfaces:
  GigabitEthernet0/0
Hits: 64  Misses: 0
Dynamic mappings:
-- Inside Source
[Id: 2] access-list 1 interface GigabitEthernet0/1 refcount 1
```

### Outbound PAT Connectivity (`PC1`)
```text
PC1$ ping -c 3 8.8.8.8
3 packets transmitted, 3 packets received, 0% packet loss (avg 2.365 ms)
```
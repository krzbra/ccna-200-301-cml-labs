# Lab 08: OSPFv2 Single-Area (Area 0, RID, DR/BDR, Cost & Default Route)

**Date:** 2026-11-30  
**Duration:** 2h 00m (`2.0 h`)  
**CML Nodes:** 3× `IOSv` (`R1`, `R2`, `R3`), 2× `Alpine Linux` (`PC1`, `PC2`)  
**Topology Export:** [`topology.yaml`](./topology.yaml)  
**Device Configs:** [`R1.cfg`](./configs/R1.cfg) | [`R2.cfg`](./configs/R2.cfg) | [`R3.cfg`](./configs/R3.cfg)

---

## Topology & OSPF Design (`Area 0`)

```mermaid
graph LR
    PC1[PC1<br>192.168.10.10/24] ---|Gi0/2 passive<br>Cost 10| R1((R1<br>RID: 1.1.1.1<br>Ref-BW: 10000))
    R1 ---|10.0.12.0/30<br>Broadcast, Cost 10<br>R2 = DR pri 200| R2((R2<br>RID: 2.2.2.2<br>Ref-BW: 10000))
    R2 ---|10.0.23.0/30<br>Broadcast, Cost 10| R3((R3<br>RID: 3.3.3.3<br>Ref-BW: 10000<br>default-info originate<br>Lo0-3: 172.16.0-3.1/24<br>Lo100: 8.8.8.8/32))
    R1 -.-|10.0.13.0/30<br>point-to-point<br>Cost 50 Backup| R3
    R3 ---|Gi0/2 passive<br>Cost 10| PC2[PC2<br>192.168.30.10/24]
```

---

## Lab Objectives
- [x] **Warm-up (AD Table 7/7, SVI Conditions, Wildcards, OSPF Cost):** 3 / 4
- [x] **OSPFv2 Deployment in `Area 0`:** Replaced all Day 7 static routes with OSPFv2 using both `network` statements (`R1`, `R2`) and interface-level `ip ospf 1 area 0` (`R3`), manual Router IDs, `auto-cost reference-bandwidth 10000`, and `passive-interface` on LAN ports
- [x] **DR/BDR & Path Manipulation:** Forced `R2 Gi0/0` as DR (`ip ospf priority 200`), set backup link `R1 Gi0/1 ↔ R3 Gi0/0` to `ip ospf network point-to-point` + `ip ospf cost 50` so primary path (`R1 → R2 → R3`, cost `30`) beats direct backup (`60`)
- [x] **Default Route Origination & Bidirectional Failover:** Advertised `O*E2 0.0.0.0/0` from `R3` (`default-information originate` + `ip route 0.0.0.0 0.0.0.0 Null0`), shut down `R1 Gi0/0`, and verified automatic bidirectional SPF reconvergence on both `R1` and `R3`
- [x] **Troubleshooting:** Isolated and fixed a `Subnet Mask Mismatch` (`/24` vs `/30`) on `R2 Gi0/1` preventing `R2–R3` OSPF adjacency

---

## Key Configuration Snippets

### `R1` (OSPF `network` Method, Point-to-Point Backup Cost 50, Passive LAN)
```cisco
router ospf 1
 router-id 1.1.1.1
 auto-cost reference-bandwidth 10000
 passive-interface GigabitEthernet0/2
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
!
interface GigabitEthernet0/1
 ip ospf network point-to-point
 ip ospf cost 50
```

### `R2` (Forced DR on `Gi0/0`)
```cisco
router ospf 1
 router-id 2.2.2.2
 auto-cost reference-bandwidth 10000
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.23.0 0.0.0.3 area 0
!
interface GigabitEthernet0/0
 ip ospf priority 200
```

### `R3` (Interface-Level OSPF & Default Route Origination)
```cisco
ip route 0.0.0.0 0.0.0.0 Null0
!
router ospf 1
 router-id 3.3.3.3
 auto-cost reference-bandwidth 10000
 passive-interface GigabitEthernet0/2
 default-information originate
!
interface GigabitEthernet0/0
 ip ospf 1 area 0
 ip ospf network point-to-point
 ip ospf cost 50
!
interface GigabitEthernet0/1
 ip ospf 1 area 0
!
interface GigabitEthernet0/2
 ip ospf 1 area 0
```

---

## Verification Outputs

### Neighbors & DR/BDR Election (`R1# show ip ospf neighbor`)
```text
Neighbor ID     Pri   State           Dead Time   Address         Interface
3.3.3.3           0   FULL/  -        00:00:39    10.0.13.2       GigabitEthernet0/1
2.2.2.2         200   FULL/DR         00:00:37    10.0.12.2       GigabitEthernet0/0
```

### OSPF Routing Table — Normal State (`R1# show ip route ospf`)
```text
Gateway of last resort is 10.0.12.2 to network 0.0.0.0

O*E2  0.0.0.0/0 [110/1] via 10.0.12.2, 00:01:57, GigabitEthernet0/0
      10.0.0.0/8 is variably subnetted, 5 subnets, 2 masks
O        10.0.23.0/30 [110/20] via 10.0.12.2, 00:01:57, GigabitEthernet0/0
      172.16.0.0/32 is subnetted, 4 subnets
O        172.16.0.1 [110/21] via 10.0.12.2, 00:01:57, GigabitEthernet0/0
O        172.16.1.1 [110/21] via 10.0.12.2, 00:01:57, GigabitEthernet0/0
O        172.16.2.1 [110/21] via 10.0.12.2, 00:01:57, GigabitEthernet0/0
O        172.16.3.1 [110/21] via 10.0.12.2, 00:01:57, GigabitEthernet0/0
O     192.168.30.0/24 [110/30] via 10.0.12.2, 00:01:57, GigabitEthernet0/0
```

### Bidirectional Failover After `R1 Gi0/0` `shutdown` (`R3` & `PC1`)
```text
R3# show ip route ospf
O        10.0.12.0/30 [110/20] via 10.0.23.1, 00:03:56, GigabitEthernet0/1
O     192.168.10.0/24 [110/60] via 10.0.13.1, 00:00:22, GigabitEthernet0/0

PC1$ traceroute -n 192.168.30.10
 1  192.168.10.1  0.859 ms  0.807 ms  0.663 ms
 2  10.0.13.2     1.108 ms  1.142 ms  1.074 ms
 3  192.168.30.10 1.088 ms  1.051 ms  0.950 ms

PC1$ ping -c 3 8.8.8.8
3 packets transmitted, 3 packets received, 0% packet loss (avg 1.827 ms)
```
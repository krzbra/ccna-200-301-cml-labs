# Lab 11: FHRP — HSRP v2, Preemption & WAN Interface Tracking

**Date:** 2026-12-03  
**Duration:** 1h 20m (`1.33 h`)  
**CML Nodes:** 3× `IOSv` (`R1`, `R2`, `R3-ISP`), 1× `IOSvL2` (`SW1`), 1× `Alpine Linux` (`PC1`)  
**Topology Export:** [`topology.yaml`](./topology.yaml)  
**Device Configs:** [`R1.cfg`](./configs/R1.cfg) | [`R2.cfg`](./configs/R2.cfg) | [`R3-ISP.cfg`](./configs/R3-ISP.cfg)

---

## Topology & HSRP Design

```mermaid
graph LR
    PC1[PC1<br>192.168.10.10/24<br>GW: 192.168.10.254<br>vMAC: 00:00:0c:9f:f0:0a] --- SW1[SW1 L2]
    SW1 ---|Gi0/0: .10.1<br>HSRP v2 Grp 10<br>Pri 110, Preempt<br>Active| R1((R1<br>track 1 Gi0/1 -20))
    SW1 ---|Gi0/0: .10.2<br>HSRP v2 Grp 10<br>Pri 100, Preempt<br>Standby| R2((R2))
    R1 ---|10.0.13.0/30<br>OSPF Area 0| R3((R3-ISP<br>Lo100: 8.8.8.8/32))
    R2 ---|10.0.23.0/30<br>OSPF Area 0| R3
```

---

## Lab Objectives
- [x] **Warm-up (OSPFv3 RID/Multicast, DHCPv6 RA Flags, HSRP Virtual MAC & Tie-Breaker):** 3 / 4
- [x] **Underlay Routing:** Configured OSPFv2 (`Area 0`) across `R1`, `R2`, and `R3-ISP` (with `passive-interface Gi0/0` on LAN ports) so `R3-ISP` learns redundant return paths to `192.168.10.0/24`
- [x] **HSRP v2 Deployment:** Configured HSRP version 2, Group `10`, Virtual IP `192.168.10.254` (Virtual MAC `0000.0c9f.f00a`), `R1` as Active (`priority 110`, `preempt`) and `R2` as Standby (`priority 100`, `preempt`)
- [x] **WAN Interface Tracking & Live Failover:** Bound `track 1 interface GigabitEthernet0/1 line-protocol` with `decrement 20` on `R1`; verified automatic failover (`110 → 90`, `R2` takes `Active`) on `R1 Gi0/1` `shutdown`, transparent path cutover on `PC1` (`0%` loss), and automatic preemption back to `R1` on recovery

---

## Key Configuration Snippets

### `R1` (HSRP v2 Active + Object Tracking)
```cisco
track 1 interface GigabitEthernet0/1 line-protocol
!
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 standby version 2
 standby 10 ip 192.168.10.254
 standby 10 priority 110
 standby 10 preempt
 standby 10 track 1 decrement 20
```

### `R2` (HSRP v2 Standby with Preemption)
```cisco
interface GigabitEthernet0/0
 ip address 192.168.10.2 255.255.255.0
 standby version 2
 standby 10 ip 192.168.10.254
 standby 10 preempt
```

---

## Verification Outputs

### Normal State (`R1# show standby brief` & `PC1$ ip neigh`)
```text
R1# show standby brief
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0       10   110 P Active  local           192.168.10.2    192.168.10.254

PC1$ ip neigh
192.168.10.254 dev eth0 lladdr 00:00:0c:9f:f0:0a REACHABLE
```

### WAN Failover After `R1 Gi0/1` `shutdown`
```text
R1# show standby brief
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0       10   90  P Standby 192.168.10.2    local           192.168.10.254

R2# show standby brief
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0       10   100 P Active  local           192.168.10.1    192.168.10.254

PC1$ traceroute -n 8.8.8.8
 1  192.168.10.2  1.799 ms  1.598 ms  1.611 ms
 2  10.0.23.2     2.188 ms  *         2.232 ms

PC1$ ping -c 3 8.8.8.8
3 packets transmitted, 3 packets received, 0% packet loss (avg 2.944 ms)
```

### Recovery & Preemption After `R1 Gi0/1` `no shutdown`
```text
R1# show standby brief
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0       10   110 P Active  local           192.168.10.2    192.168.10.254
```
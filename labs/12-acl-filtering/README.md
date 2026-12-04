# Lab 12: Standard & Extended ACLs, Sequence Numbers & VTY `access-class`

**Date:** 2026-12-04  
**Duration:** 1h 30m (`1.5 h`)  
**CML Nodes:** 3× `IOSv` (`R1`, `R2`, `R3`), 2× `Alpine Linux` (`PC1`, `PC2`)  
**Topology Export:** [`topology.yaml`](./topology.yaml)  
**Device Configs:** [`R1.cfg`](./configs/R1.cfg) | [`R2.cfg`](./configs/R2.cfg) | [`R3.cfg`](./configs/R3.cfg)

---

## Topology & ACL Placement (Built over Day 08 OSPFv2)

```mermaid
graph LR
    PC1[PC1<br>192.168.10.10/24] ---|Gi0/2 IN:<br>Extended ACL HQ-IN| R1((R1<br>10.0.12.1))
    R1 ---|10.0.12.0/30| R2((R2<br>10.0.23.1))
    R2 ---|10.0.23.0/30| R3((R3<br>HTTP :80, Telnet :23<br>VTY IN: Standard ACL 10<br>Lo100: 8.8.8.8/32))
    R1 -.-|10.0.13.0/30<br>Backup Cost 50| R3
    R3 ---|Gi0/2| PC2[PC2<br>192.168.30.10/24]
```

---

## Lab Objectives
- [x] **Warm-up (FHRP/HSRP Review, ACL Wildcards & Placement Rules):** 3 / 4
- [x] **Extended Named ACL (`HQ-IN`) Closest to Source:** Enabled HTTP (`TCP/80`) and Telnet (`TCP/23`) on `R3`, created `HQ-IN` on `R1 Gi0/2 in` blocking ICMP to `PC2` and Telnet to `R3` (with `log`), permitting HTTP to `R3` and all remaining traffic (`permit ip any any`)
- [x] **Live Editing via Sequence Numbers:** Inserted ACE `15 deny icmp host 192.168.10.10 host 8.8.8.8` directly between entries `10` and `20` without recreating the ACL
- [x] **Management Plane Hardening (`access-class`):** Applied Standard ACL `10` (`permit host 10.0.12.1`) to `R3 line vty 0 4` using `access-class 10 in`, allowing Telnet exclusively from `R1` while rejecting `R2` via implicit deny

---

## Key Configuration Snippets

### `R1` (Extended Named ACL `HQ-IN` with Sequence Number `15`)
```cisco
ip access-list extended HQ-IN
 10 deny icmp host 192.168.10.10 host 192.168.30.10
 15 deny icmp host 192.168.10.10 host 8.8.8.8
 20 permit tcp host 192.168.10.10 host 192.168.30.1 eq www
 30 deny tcp host 192.168.10.10 host 192.168.30.1 eq telnet log
 40 permit ip any any
!
interface GigabitEthernet0/2
 ip access-group HQ-IN in
```

### `R3` (Test Services & Standard ACL on VTY Lines)
```cisco
ip http server
!
access-list 10 permit 10.0.12.1
!
line vty 0 4
 access-class 10 in
 password cisco
 login
 transport input telnet
```

---

## Verification Outputs

### Extended ACL Counters (`R1# show access-lists HQ-IN`)
```text
Extended IP access list HQ-IN
    10 deny icmp host 192.168.10.10 host 192.168.30.10 (2 matches)
    15 deny icmp host 192.168.10.10 host 8.8.8.8 (2 matches)
    20 permit tcp host 192.168.10.10 host 192.168.30.1 eq www (4 matches)
    30 deny tcp host 192.168.10.10 host 192.168.30.1 eq telnet log (2 matches)
    40 permit ip any any (146 matches)
```

### Traffic Filtering from `PC1`
```text
PC1$ nc -zv -w 2 192.168.30.1 80
192.168.30.1 (192.168.30.1:80) open

PC1$ nc -zv -w 2 192.168.30.1 23
nc: 192.168.30.1 (192.168.30.1:23): Host is unreachable
```

### VTY `access-class` Enforcement (`R1`, `R2`, `R3`)
```text
R1# telnet 192.168.30.1
Trying 192.168.30.1 ... Open
User Access Verification
Password:
R3>exit

R2# telnet 192.168.30.1
Trying 192.168.30.1 ...
% Connection refused by remote host

R3# show access-lists 10
Standard IP access list 10
    10 permit 10.0.12.1 (2 matches)
```
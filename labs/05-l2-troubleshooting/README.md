# Lab 05: Layer 2 Troubleshooting Drills & Week 1 Checkpoint

**Date:** 2026-11-27  
**Duration:** 1h 40m (`1.67 h`)  
**CML Nodes:** 3× `IOSvL2` (`SW1`, `SW2`, `SW3`), 1× `IOSv` (`R1-DHCP`), 5× `Alpine Linux` (`PC1`–`PC4`, `ADMIN-PC`)  
**Topology Export:** [`topology.yaml`](./topology.yaml)  
**Device Configs:** [`SW1.cfg`](./configs/SW1.cfg) | [`SW2.cfg`](./configs/SW2.cfg) | [`SW3.cfg`](./configs/SW3.cfg) | [`R1-DHCP.cfg`](./configs/R1-DHCP.cfg)

---

## Topology & Fault Injection Map

```mermaid
graph TD
    R1[R1-DHCP<br>Gi0/0: 10.10.10.1/24] ---|Gi0/3 Trusted| SW2
    PC1[PC1<br>VLAN 10: DHCP 10.10.10.22] ---|Gi0/1| SW1
    PC3[PC3<br>VLAN 20: .11] ---|Gi0/2| SW1
    ADMIN[ADMIN-PC<br>VLAN 99: .10] ---|Gi0/2| SW2
    PC2[PC2 — Static Server<br>VLAN 10: 10.10.10.50<br>MAC: 5254.00bc.2549] ---|Gi0/1 Untrusted + ARP ACL| SW3
    PC4[PC4<br>VLAN 20: .12] ---|Gi0/2| SW3

    SW1((SW1<br>Root V10)) ===|Ticket 1: Allowed/Native Mismatch<br>Gi0/0 — Gi0/0| SW2((SW2<br>Root V20))
    SW2 ===|Gi0/1 — Gi0/0| SW3((SW3<br>DAI + ARP ACL))
    SW1 ===|Ticket 2: Root Guard on SW1 Gi0/3<br>Gi0/3 — Gi0/3| SW3
```

---

## Lab Objectives
- [x] Standardize CML workflow by switching all switches to **`vtp mode transparent`** so VLAN definitions persist inside `running-config` on `Extract Configurations`
- [x] **Ticket 1 — Trunk Misconfiguration:** Inject & diagnose allowed-VLAN overwrite (`allowed vlan 30` without `add`) and Native VLAN mismatch (`1` vs `999`, `PVID_Inc`), then restore cleanly using `add`/`remove`
- [x] **Ticket 2 — STP Root Guard:** Protect `SW1 Gi0/3` with `spanning-tree guard root`, trigger `Root Inconsistent` from `SW3` (`priority 4096`), and verify **automatic recovery** (`%SPANTREE-2-ROOTGUARD_UNBLOCK`) once superior BPDUs stop
- [x] **Ticket 3 — DAI with Static-IP Host:** Provision `PC2` with static IP `10.10.10.50/24` on an untrusted DAI port, observe `DHCP Drops`, resolve via `arp access-list STATIC_SERVERS` (without `static` keyword), and enable `ip arp inspection validate src-mac dst-mac ip` across `SW1`–`SW3`
- [x] Complete **Week 1 L2 Checkpoint Exam (30 questions)**: **25 / 30 (`83.3%`)**

---

## Key Configuration Snippets

### Ticket 2 — Root Guard (`SW1 Gi0/3`)
```cisco
interface GigabitEthernet0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99,999
 switchport nonegotiate
 ip dhcp snooping trust
 ip arp inspection trust
 spanning-tree guard root
```

### Ticket 3 — ARP ACL & DAI Header Validation (`SW3`)
```cisco
! Allow static-IP server on untrusted DAI port without disabling DHCP Snooping checks
arp access-list STATIC_SERVERS
 permit ip host 10.10.10.50 mac host 5254.00bc.2549
!
ip arp inspection filter STATIC_SERVERS vlan 10
ip arp inspection validate src-mac dst-mac ip
```

---

## Verification Outputs

### Ticket 2 — Root Guard Block & Auto-Recovery (`SW1`)
```text
SW1# show spanning-tree inconsistentports
Name                 Interface                Inconsistency
-------------------- ------------------------ ------------------
VLAN0010             GigabitEthernet0/3       Root Inconsistent

Number of inconsistent ports (segments) in the system : 1

! After removing superior priority from SW3 (no shut/no shut needed):
*Nov 27 21:54:55.994: %SPANTREE-2-ROOTGUARD_UNBLOCK: Root guard unblocking port GigabitEthernet0/3 on VLAN0010.

SW1# show spanning-tree inconsistentports
Number of inconsistent ports (segments) in the system : 0
```

### Ticket 3 — ARP ACL & DAI Statistics (`SW3`)
```text
SW3# show arp access-lists
ARP access list STATIC_SERVERS
    permit ip host 10.10.10.50 mac host 5254.00bc.2549 

SW3# show ip arp inspection statistics vlan 10
 Vlan      Forwarded        Dropped     DHCP Drops      ACL Drops
 ----      ---------        -------     ----------      ---------
   10             15              3              3              0

 Vlan   DHCP Permits    ACL Permits  Probe Permits   Source MAC Failures
 ----   ------------    -----------  -------------   -------------------
   10              0              1              0                     0
```

### End-to-End Reachability from Static Host (`PC2: 10.10.10.50`)
```text
$ ping -c 3 10.10.10.1
3 packets transmitted, 3 packets received, 0% packet loss (avg 3.702 ms)

$ ping -c 3 10.10.10.22
3 packets transmitted, 3 packets received, 0% packet loss (avg 3.619 ms)
```

---

## Week 1 Checkpoint Quiz Results (L2 — 25/30 = 83.3%)

| Section | Score | Accuracy | Review Items |
|---|---|---|---|
| I. IOS, SSHv2, VLAN, Trunk, DTP, CDP/LLDP, MAC | **8 / 8** | 100.0% | — |
| II. EtherChannel (LACP / PAgP) | **4 / 6** | 66.7% | PAgP (`desirable`/`auto`) vs LACP (`active`/`passive`); `RU` = L3 (`no switchport`) |
| III. STP & Rapid PVST+ | **6 / 8** | 75.0% | Exact 4-step Root Port order; RSTP 3 states (`Discarding` / `Learning` / `Forwarding`) |
| IV. L2 Security (PortSec, DHCP Snooping, DAI) | **7 / 8** | 87.5% | DHCP Snooping untrusted drops server msgs only (`OFFER`, `ACK`, `NAK`) |
| **Total** | **25 / 30** | **83.3%** | Subnetting warm-up: **4 / 4 (100%)** |
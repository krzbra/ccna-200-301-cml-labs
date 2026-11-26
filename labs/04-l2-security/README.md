# Lab 04: Layer 2 Security (Port Security, DHCP Snooping & Dynamic ARP Inspection)

**Date:** 2026-11-26  
**CML Nodes:** 3× `IOSvL2` (`SW1`, `SW2`, `SW3`), 1× `IOSv` (`R1-DHCP`), 5× `Alpine Linux` (`PC1`–`PC4`, `ADMIN-PC`)  
**Topology Export:** [`topology.yaml`](./topology.yaml)  
**Device Configs:** [`SW1.cfg`](./configs/SW1.cfg) | [`SW2.cfg`](./configs/SW2.cfg) | [`SW3.cfg`](./configs/SW3.cfg) | [`R1-DHCP.cfg`](./configs/R1-DHCP.cfg)

---

## Topology

```mermaid
graph TD
    R1[R1-DHCP<br>Gi0/0: 10.10.10.1/24<br>Pool: VLAN10_POOL] ---|Gi0/3 Trusted| SW2
    PC1[PC1<br>VLAN 10: DHCP 10.10.10.22<br>PortSec: Sticky/Shutdown] ---|Gi0/1 Untrusted| SW1
    PC3[PC3<br>VLAN 20: .11<br>PortSec: Static/Restrict] ---|Gi0/2| SW1
    ADMIN[ADMIN-PC<br>VLAN 99: .10] ---|Gi0/2| SW2
    PC2[PC2<br>VLAN 10: DHCP] ---|Gi0/1 Untrusted| SW3
    PC4[PC4<br>VLAN 20: .12] ---|Gi0/2| SW3

    SW1((SW1)) ===|Gi0/0 — Gi0/0<br>Trusted Trunk| SW2((SW2))
    SW2 ===|Gi0/1 — Gi0/0<br>Trusted Trunk| SW3((SW3))
    SW1 ===|Gi0/3 — Gi0/3<br>Trusted Trunk| SW3
```

---

## Lab Objectives
- [x] Clone Lab 03 topology and attach `R1-DHCP` (`IOSv`) to `SW2 Gi0/3` in VLAN 10 as a centralized DHCP server
- [x] Configure **Port Security** on `SW1`:
  - `Gi0/1` (`PC1`): `maximum 1`, `mac-address sticky`, `violation shutdown`
  - `Gi0/2` (`PC3`): `maximum 1`, static MAC entry, `violation restrict`
- [x] Trigger live MAC spoofing violations from Alpine Linux hosts to compare `shutdown` (`err-disabled`) vs `restrict` (`up/up`, violation counter incremented)
- [x] Configure **DHCP Snooping** for VLAN 10 across `SW1`–`SW3`, disable Option 82 insertion (`no ip dhcp snooping information option`), set trusted uplinks/server port, and apply `limit rate 15` on untrusted access ports
- [x] Verify DHCP lease acquisition and `DHCP Snooping Binding Table` entries
- [x] Enable **Dynamic ARP Inspection (DAI)** on VLAN 10 across `SW1`–`SW3` with matching trusted ports
- [x] Trigger live ARP spoofing test on `PC1` with an unauthorized static IP (`10.10.10.99/24`) and confirm DAI drops (`DHCP Drops`) before restoring DHCP connectivity
- [x] Save running configuration to NVRAM (`copy running-config startup-config`)

---

## Key Configuration Snippets

### `R1-DHCP` — Centralized DHCP Server (VLAN 10)
```cisco
ip dhcp excluded-address 10.10.10.1 10.10.10.20

ip dhcp pool VLAN10_POOL
 network 10.10.10.0 255.255.255.0
 default-router 10.10.10.1

interface GigabitEthernet0/0
 ip address 10.10.10.1 255.255.255.0
 no shutdown
```

### `SW1` — Port Security, DHCP Snooping & DAI
```cisco
! Global DHCP Snooping & DAI (VLAN 10)
ip dhcp snooping
ip dhcp snooping vlan 10
no ip dhcp snooping information option
ip arp inspection vlan 10

! Trusted Inter-Switch Trunks
interface range GigabitEthernet0/0, GigabitEthernet0/3
 ip dhcp snooping trust
 ip arp inspection trust

! Untrusted Host Port (PC1): Sticky Port Security + DHCP Rate Limit
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation shutdown
 switchport port-security mac-address sticky
 ip dhcp snooping limit rate 15

! Host Port (PC3): Static MAC + Restrict Mode
interface GigabitEthernet0/2
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address <PC3-MAC>
```

### `SW2` — DHCP Server Port (`Gi0/3`)
```cisco
default interface GigabitEthernet0/3
interface GigabitEthernet0/3
 switchport mode access
 switchport access vlan 10
 switchport nonegotiate
 spanning-tree portfast edge
 ip dhcp snooping trust
 ip arp inspection trust
 no shutdown
```

---

## Verification Outputs (`SW1`)

### Port Security Summary & Detail (`SW1# show port-security`)
```text
Secure Port  MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
                (Count)       (Count)          (Count)
---------------------------------------------------------------------------
      Gi0/1              1            1                  3         Shutdown
      Gi0/2              1            1                 37         Restrict
---------------------------------------------------------------------------

SW1# show port-security interface gi0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : 5254.0074.7fbb:10
Security Violation Count   : 3
```

### DHCP Snooping Status & Binding Table (`SW1`)
```text
SW1# show ip dhcp snooping
Switch DHCP snooping is enabled
DHCP snooping is configured on following VLANs:
10
DHCP snooping is operational on following VLANs:
10
Insertion of option 82 is disabled

Interface                  Trusted    Allow option    Rate limit (pps)
-----------------------    -------    ------------    ----------------
GigabitEthernet0/0         yes        yes             unlimited
GigabitEthernet0/1         no         no              15
GigabitEthernet0/3         yes        yes             unlimited

SW1# show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  --------------------
52:54:00:74:7F:BB   10.10.10.22      85630       dhcp-snooping   10    GigabitEthernet0/1
Total number of bindings: 1
```

### Dynamic ARP Inspection Statistics (`SW1# show ip arp inspection statistics vlan 10`)
```text
 Vlan      Forwarded        Dropped     DHCP Drops      ACL Drops
 ----      ---------        -------     ----------      ---------
   10             12              6              6              0

 Vlan   DHCP Permits    ACL Permits  Probe Permits   Source MAC Failures
 ----   ------------    -----------  -------------   -------------------
   10              5              0              0                     0
```

---

## Lessons Learned & Gotchas
- **DHCP Pool & Option 82 Interaction:** Getting DHCP leases working end-to-end across snooping switches requires verifying the router pool/interface (`no shutdown`, matching subnet), access VLAN (`SW2 Gi0/3` in VLAN 10), trusted paths all the way to the DHCP server, and disabling Option 82 (`no ip dhcp snooping information option`) on IOSvL2 so `R1-DHCP` does not drop packets with `giaddr 0.0.0.0`.
- **DAI Relies on DHCP Snooping (Not the ARP Table):** DAI validates untrusted ARP packets against the **DHCP Snooping Binding Table**. Enabling DAI before leases are populated breaks host ARP resolution immediately; static-IP hosts require an **ARP ACL**.
- **Theory Items Marked for Review:** Port Security `protect` does **not** increment the violation counter; default `maximum` is `1`; DHCP Snooping blocks `OFFER`, `ACK`, and `NAK` on untrusted ports; optional `ip arp inspection validate src-mac dst-mac ip` checks.
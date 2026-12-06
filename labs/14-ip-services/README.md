# Lab 14: IP Services — DHCPv4 (Server & Relay), NTP, Syslog, SNMPv2c & LLDP

**Date:** 2026-12-06  
**Duration:** 2h 00m (`2.0 h`)  
**CML Nodes:** 3× `IOSv` (`R1`, `R2`, `R3`), 2× `Alpine Linux` (`PC1`, `PC2`)  
**Topology Export:** [`topology.yaml`](./topology.yaml)  
**Device Configs:** [`R1.cfg`](./configs/R1.cfg) | [`R2.cfg`](./configs/R2.cfg) | [`R3.cfg`](./configs/R3.cfg)

---

## Topology & Services Layout (Built over Day 08 OSPFv2)

```mermaid
graph LR
    PC1[PC1 — DHCP Client<br>192.168.10.11/24<br>GW: 192.168.10.1] ---|Gi0/2<br>ip helper-address 10.0.12.2| R1((R1<br>DHCP Relay<br>NTP Client Stratum 4<br>Syslog / SNMPv2c / LLDP))
    R1 ---|10.0.12.0/30<br>LLDP Active| R2((R2<br>Central DHCPv4 Server<br>NTP Master Stratum 3<br>Syslog Target))
    R2 ---|10.0.23.0/30| R3((R3<br>DHCP Relay<br>NTP Client Stratum 4))
    R1 -.-|10.0.13.0/30<br>OSPF Backup| R3
    R3 ---|Gi0/2<br>ip helper-address 10.0.23.1| PC2[PC2 — DHCP Client<br>192.168.30.11/24<br>GW: 192.168.30.1]
```

---

## Lab Objectives
- [x] **Warm-up (NAT/RFC 1918 Review, DHCP DORA & UDP 67/68, Syslog 0–7, Service Ports):** 2.8 / 4
- [x] **Central DHCPv4 Server & Relay Agent:** Configured `HQ-LAN` and `BRANCH-LAN` pools with `.1–.10` exclusions on `R2`, deployed `ip helper-address` on `R1 Gi0/2` and `R3 Gi0/2`, and leased `192.168.10.11` (`PC1`) and `192.168.30.11` (`PC2`) with end-to-end ping verification
- [x] **NTP Master & Client Synchronization:** Configured `ntp master 3` on `R2` and NTP clients on `R1`/`R3`; diagnosed and resolved IOSv NTPv4 `FREQ` (900s drift calibration) state until `R1` reached `Clock is synchronized, stratum 4` (`CTRL`, `reach 377`)
- [x] **Syslog, SNMPv2c & LLDP:** Configured `service timestamps log datetime msec`, buffered logging, remote Syslog trap level `warnings` (`0–4`) to `10.0.12.2`, SNMPv2c read-only community (`CCNA-RO`), and verified `LLDP` adjacency between `R1` and `R2`

---

## Key Configuration Snippets

### `R2` (Central DHCPv4 Server & NTP Master Stratum 3)
```cisco
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.30.1 192.168.30.10
!
ip dhcp pool HQ-LAN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
 domain-name ccna.lab
!
ip dhcp pool BRANCH-LAN
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 8.8.8.8
 domain-name ccna.lab
!
ntp master 3
lldp run
```

### `R1` (DHCP Relay, NTP Client, Syslog, SNMPv2c & LLDP)
```cisco
interface GigabitEthernet0/2
 ip helper-address 10.0.12.2
!
ntp server 10.0.12.2
!
service timestamps log datetime msec
logging buffered 8192 informational
logging host 10.0.12.2
logging trap warnings
!
snmp-server community CCNA-RO RO
snmp-server location HQ-Lab
!
lldp run
```

---

## Verification Outputs

### DHCPv4 Bindings & End-to-End Connectivity (`R2` & `PC1`)
```text
R2# show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
192.168.10.11    0152.5400.0604.32       Dec 07 2026 05:21 PM    Automatic
192.168.30.11    0152.5400.81cd.fd       Dec 07 2026 05:22 PM    Automatic

PC1$ ip a
    inet 192.168.10.11/24 scope global eth0

PC1$ ping -c 3 192.168.30.11
3 packets transmitted, 3 packets received, 0% packet loss (avg 2.443 ms)
```

### NTP Synchronization (`R1`)
```text
R1# show ntp status
Clock is synchronized, stratum 4, reference is 10.0.12.2
loopfilter state is 'CTRL' (Normal Controlled Loop)

R1# show ntp associations
  address         ref clock       st   when   poll reach  delay  offset   disp
*~10.0.12.2       127.127.1.1      3     24     64   377  1.605  29.933  6.684
```

### Syslog & LLDP (`R1`)
```text
R1# show logging | include Trap
Trap logging: level warnings, 41 message lines logged

R1# show lldp neighbors
Device ID           Local Intf     Hold-time  Capability      Port ID
R2                  Gi0/0          120        R               Gi0/0
```
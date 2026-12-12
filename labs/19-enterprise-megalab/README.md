# Lab 19: Enterprise MEGA-LAB (Dual-Stack Campus Network)

| Field | Details |
| :--- | :--- |
| **Lab Name** | Enterprise MEGA-LAB — Full Dual-Stack Campus Network |
| **Date** | 2026-12-11 |
| **Duration** | 6 hours |
| **Nodes** | 10 nodes (Cisco IOSv, IOSvL2 / IOL-L2, Alpine Linux) |
| **Topology Export** | [topology.yaml](./topology.yaml) |
| **Device Configs** | [configs/](./configs/) |

---

## Topology & Design

```mermaid
graph TD
    ISP["ISP (Lo0: 8.8.8.8/32)"] ---|203.0.113.0/30| R1["R1 (Edge Router / PAT / DHCP / NTP Master / Lo0: 10.10.0.254/32)"]
    R1 ---|"Gi0/1 ↔ Gi0/0<br/>10.10.0.176/30"| DSW1["DSW1 (L3 Switch)<br/>RSTP Root + HSRP Active: VLAN 10, 99"]
    R1 ---|"Gi0/2 ↔ Gi0/0<br/>10.10.0.180/30"| DSW2["DSW2 (L3 Switch)<br/>RSTP Root + HSRP Active: VLAN 20"]
    DSW1 ===|"Po1 (LACP Active)<br/>802.1Q Trunk (Native 99)"| DSW2
    DSW1 --- ASW1["ASW1 (L2 Access)<br/>VLAN 99: .164"]
    DSW1 --- ASW2["ASW2 (L2 Access)<br/>VLAN 99: .165"]
    DSW2 --- ASW1
    DSW2 --- ASW2
    ASW1 --- PCU1["PC-USER1 (VLAN 10)<br/>DHCPv4 + SLAAC"]
    ASW1 --- PCA["PC-ADMIN (VLAN 99)<br/>10.10.0.170"]
    ASW2 --- SRV["SRV-WEB (VLAN 20)<br/>10.10.0.135 (Syslog/Web)"]
```

### Addressing Table (Dual-Stack IPv4 / IPv6)

| Segment / Link | VLAN | IPv4 Subnet | Gateway / Endpoints | IPv6 Subnet |
| :--- | :---: | :--- | :--- | :--- |
| **Users** | 10 | `10.10.0.0/25` | VIP `10.10.0.1` (`DSW1` `.2`, `DSW2` `.3`) | `2001:db8:cafe:10::/64` |
| **Servers** | 20 | `10.10.0.128/27` | VIP `10.10.0.129` (`DSW1` `.130`, `DSW2` `.131`, `SRV-WEB` `.135`) | `2001:db8:cafe:20::/64` |
| **MGMT / Native** | 99 | `10.10.0.160/28` | VIP `10.10.0.161` (`DSW1` `.162`, `DSW2` `.163`, `ASW1` `.164`, `ASW2` `.165`, `PC-ADMIN` `.170`) | `2001:db8:cafe:99::/64` |
| **P2P R1 ↔ DSW1** | — | `10.10.0.176/30` | `R1 Gi0/1` `.177` / `DSW1 Gi0/0` `.178` | `2001:db8:cafe:11::/64` |
| **P2P R1 ↔ DSW2** | — | `10.10.0.180/30` | `R1 Gi0/2` `.181` / `DSW2 Gi0/0` `.182` | `2001:db8:cafe:12::/64` |
| **WAN R1 ↔ ISP** | — | `203.0.113.0/30` | `ISP` `.1` / `R1 Gi0/0` `.2` | — |
| **R1 Loopback0** | — | `10.10.0.254/32` | Stable NTP Master / OSPF Target | — |

---

## Lab Objectives

1. **Block A — Layer 2 Switching & Security**
   * Configure VLANs `10` (Users), `20` (Servers), and `99` (MGMT & Native).
   * Build static `802.1Q` trunks (`native vlan 99`, `allowed vlan 10,20,99`) and LACP `Port-Channel 1` (`active`) between `DSW1` and `DSW2`.
   * Align Rapid PVST+ Root Bridge placement (`DSW1` Primary for VLAN `10, 99`; `DSW2` Primary for VLAN `20`).
   * Harden access ports on `ASW1`/`ASW2` with `PortFast`, `BPDU Guard`, and `Port Security`.
2. **Block B — Layer 3 Routing, FHRP & IPv6**
   * Enable `ip routing` and `ipv6 unicast-routing`, configure SVIs and routed uplinks (`no switchport`).
   * Deploy HSRP v2 Dual-Stack with separate groups for IPv4 (`10, 20, 99`) and IPv6 (`110, 120, 199` via `autoconfig`) aligned with RSTP roots.
   * Run OSPFv2 and OSPFv3 (Area 0) with ECMP across `DSW1`/`DSW2`, `passive-interface` on SVIs, default route origination on `R1`, and SLAAC on `PC-USER1`.
3. **Block C — IP Services, Security & Failover**
   * Configure PAT (NAT Overload) on `R1` (`10.10.0.0/22` → `Gi0/0`) and DHCPv4 Server on `R1` with `ip helper-address` on `DSW1`/`DSW2`.
   * Apply Extended ACL (`USERS_TO_SERVERS`) on `Vlan 10` (`in`) allowing only HTTP (`80`), HTTPS (`443`), and ICMP to VLAN 20 while permitting Internet access.
   * Restrict SSHv2 access across all infrastructure devices to VLAN 99 (`10.10.0.160/28`) via VTY `access-class`.
   * Configure NTP (`R1` as `ntp master 4` sourced from `Loopback0`), Syslog (`warnings` to `10.10.0.135`), and HSRP Interface Tracking (`track 1 decrement 20`) for automated uplink failover.

---

## Key Configuration Snippets

### HSRP v2 Dual-Stack + Interface Tracking (`DSW1`)

```cisco
track 1 interface GigabitEthernet0/0 line-protocol

interface Vlan10
 ip address 10.10.0.2 255.255.255.128
 ip helper-address 10.10.0.177
 ip helper-address 10.10.0.181
 ip access-group USERS_TO_SERVERS in
 ip ospf 1 area 0
 ipv6 address 2001:db8:cafe:10::2/64
 ipv6 ospf 1 area 0
 standby version 2
 standby 10 ip 10.10.0.1
 standby 10 priority 110
 standby 10 preempt
 standby 10 track 1 decrement 20
 standby 110 ipv6 autoconfig
 standby 110 priority 110
 standby 110 preempt
 standby 110 track 1 decrement 20
```

### PAT (NAT Overload) & Loopback0 NTP Master (`R1`)

```cisco
interface Loopback0
 ip address 10.10.0.254 255.255.255.255
 ip ospf 1 area 0

ntp master 4
ntp source Loopback0

ip access-list standard NAT_TRAFFIC
 permit 10.10.0.0 0.0.3.255

interface range GigabitEthernet0/1 - 2
 ip nat inside

interface GigabitEthernet0/0
 ip nat outside

ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/0 overload
```

### Extended ACL (`DSW1` / `DSW2`) & VTY `access-class` (All Devices)

```cisco
ip access-list extended USERS_TO_SERVERS
 permit tcp 10.10.0.0 0.0.0.127 10.10.0.128 0.0.0.31 eq 80
 permit tcp 10.10.0.0 0.0.0.127 10.10.0.128 0.0.0.31 eq 443
 permit icmp 10.10.0.0 0.0.0.127 10.10.0.128 0.0.0.31
 deny ip 10.10.0.0 0.0.0.127 10.10.0.128 0.0.0.31
 permit ip any any

ip access-list standard MGMT_SSH
 permit 10.10.0.160 0.0.0.15

line vty 0 15
 transport input ssh
 login local
 access-class MGMT_SSH in
```

### L2 Access Switch Management Fix (`ASW1` / `ASW2`)

```cisco
no ip routing
ip default-gateway 10.10.0.161
ntp server 10.10.0.254
logging host 10.10.0.135
logging trap warnings
```

---

## Verification Outputs

### HSRP v2 Dual-Stack (`DSW1# show standby brief`)

```text
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Vl10        10   110 P Active  local           10.10.0.3       10.10.0.1
Vl10        110  110 P Active  local           FE80::5054:FF:FE74:800A
                                                               FE80::5:73FF:FEA0:6E
Vl20        20   100 P Standby 10.10.0.131     local           10.10.0.129
Vl20        120  100 P Standby FE80::5054:FF:FE74:8014
                                               local           FE80::5:73FF:FEA0:78
Vl99        99   110 P Active  local           10.10.0.163     10.10.0.161
Vl99        199  110 P Active  local           FE80::5054:FF:FE74:8063
                                                               FE80::5:73FF:FEA0:C7
```

### OSPFv2 & OSPFv3 Adjacencies (`DSW1`)

```text
DSW1# show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
203.0.113.2       1   FULL/DR         00:00:37    10.10.0.177     GigabitEthernet0/0

DSW1# show ipv6 ospf neighbor
Neighbor ID     Pri   State           Dead Time   Interface ID    Interface
203.0.113.2       1   FULL/DR         00:00:35    3               GigabitEthernet0/0
```

### IPv6 ECMP Routing (`R1# show ipv6 route ospf`)

```text
O   2001:DB8:CAFE:10::/64 [110/2]
     via FE80::5054:FF:FEFF:57A7, GigabitEthernet0/1
     via FE80::5054:FF:FE74:8AC8, GigabitEthernet0/2
O   2001:DB8:CAFE:20::/64 [110/2]
     via FE80::5054:FF:FEFF:57A7, GigabitEthernet0/1
     via FE80::5054:FF:FE74:8AC8, GigabitEthernet0/2
O   2001:DB8:CAFE:99::/64 [110/2]
     via FE80::5054:FF:FEFF:57A7, GigabitEthernet0/1
     via FE80::5054:FF:FE74:8AC8, GigabitEthernet0/2
```

### End-to-End Checks
* **SLAAC & DHCPv4 (`PC-USER1`):** Global IPv6 (`2001:db8:cafe:10:5054:ff:fe85:e124/64`) and DHCPv4 lease obtained; `ping 8.8.8.8` succeeded via PAT on `R1`.
* **SSHv2 `access-class`:** SSH permitted from `PC-ADMIN` (VLAN 99) and denied from `PC-USER1` (VLAN 10).
* **Failover Test:** Shutting down `DSW1 Gi0/0` triggered `track 1`, dropped HSRP priority `110 → 90`, transitioned `DSW1` to `Standby`, and restored `PC-USER1 → 8.8.8.8` connectivity via `DSW2`.

---

## Troubleshooting & Lessons Learned

* **`no ip routing` on CML L2 images (`ASW1`, `ASW2`):** IOSvL2/IOL-L2 images can have L3 routing enabled by default, which causes the switch to ignore `ip default-gateway`. Disabling it restored reachability to `R1 Loopback0` (`10.10.0.254`) for NTP and SSH.
* **HSRP Uplink Failover:** Shutting down the routed uplink (`Gi0/0`) does not bring down `Vlan 10`. Without `track 1 interface Gi0/0 line-protocol` and `decrement 20`, `DSW1` stays Active and black-holes traffic.
* **HSRP IPv6 Groups:** IPv6 HSRP requires `standby version 2` and dedicated group numbers separate from IPv4 groups on the same SVI.
* **Exam Review Priority:** Drill **NAT (Static / Dynamic / PAT)** and **ACL syntax & placement** (wildcard calculation, `eq` operator, protocol `ip`, `implicit deny`).
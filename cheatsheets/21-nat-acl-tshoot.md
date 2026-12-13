# Day 21: Gap Closure, NAT/ACL CLI Syntax & `show` Troubleshooting

| Field | Details |
| :--- | :--- |
| **Date** | 2026-12-13 |
| **Duration** | 1.5 hours |
| **Confidence** | 4/5 |
| **Activities** | Day 20 Gap Drill (3/6) · NAT/ACL CLI Recall · `show` Troubleshooting (4/4) · NAT & ACL Syntax Quiz (7/10) |

---

## 1. Day 20 High-Yield Gap Fixes

| Topic | Exam-Ready Rule |
| :--- | :--- |
| **IPv6 Anycast vs. Multicast** | **Anycast** = one-to-**nearest** (same address on multiple servers, routed by metric). **Multicast** = one-to-many. |
| **IPv6 Link-Local Multicast** | **`FF02::1`** = All Nodes · **`FF02::2`** = All Routers (RS target) · `FE80::/10` = Link-Local Unicast. |
| **DHCP Snooping (3 Steps)** | 1) `ip dhcp snooping` (global) 2) `ip dhcp snooping vlan <id>` 3) `ip dhcp snooping trust` (uplinks). |
| **DAI Scope** | Filters **ARP** traffic against the DHCP Snooping binding table. |
| **DTP Modes** | `dynamic auto` = passive (waits and responds); `dynamic desirable` = active (initiates trunking). |
| **802.1X Roles** | Supplicant = endpoint PC · **Authenticator** = switch/AP · Authentication Server = RADIUS/ISE. |
| **SNMP & DHCP Options** | SNMP trap target: `snmp-server host <ip>` (not `logging trap`). TFTP bootstrap server: **DHCP Option 66**. |

---

## 2. NAT & PAT CLI Syntax (Zero-Mistake Templates)

```cisco
! 1) Static NAT (1:1) — NO ACL, NO 'outside' keyword between IPs
ip nat inside source static 10.20.0.10 198.51.100.10

! 2) Dynamic NAT (Pool) — uses SUBNET MASK (netmask), NEVER wildcard!
ip access-list standard NAT_LAN
 permit 192.168.50.0 0.0.0.255
ip nat pool PUB 203.0.113.17 203.0.113.22 netmask 255.255.255.248
ip nat inside source list NAT_LAN pool PUB

! 3) PAT (NAT Overload) — 'overload' is mandatory
ip nat inside source list NAT_LAN interface GigabitEthernet0/0 overload

! Interface roles (NEVER apply the NAT ACL with 'ip access-group'!)
interface GigabitEthernet0/0
 ip nat outside
interface GigabitEthernet0/1
 ip nat inside
```

---

## 3. ACL Syntax, Placement & Return-Traffic Traps

```cisco
! Named Extended ACL — port operators ('eq') REQUIRE tcp or udp (NEVER 'ip')
! Watch L4 protocols: SSH = TCP 22, Telnet = TCP 23, FTP = TCP 21, TFTP = UDP 69
ip access-list extended DENY_ADMIN_APPS
 deny tcp 10.10.20.0 0.0.0.63 host 10.10.30.100 eq 22
 deny udp 10.10.20.0 0.0.0.63 host 10.10.30.100 eq 69
 permit ip any any

! Apply closest to source: traffic leaving VLAN 20 enters the SVI ('in')
interface Vlan20
 ip access-group DENY_ADMIN_APPS in

! Standard ACL on VTY lines — 'access-class' ALWAYS requires direction ('in')
ip access-list standard MGMT_ONLY
 permit 10.10.0.160 0.0.0.15
line vty 0 15
 access-class MGMT_ONLY in

! Inline editing by sequence number (insert between 10 and 20 without deleting ACL)
ip access-list extended BRANCH_IN
 15 deny icmp host 192.168.10.50 any

! Return traffic from external HTTPS servers entering WAN (Gi0/0 in):
! Source = external server (any eq 443), Destination = local subnet
permit tcp any eq 443 203.0.113.16 0.0.0.15
```

* **Order rule:** Place specific host exceptions (`permit host ...` or `deny host ...`) **before** broader subnet statements; remember **implicit `deny any`** at the bottom.

---

## 4. `show` Command Troubleshooting Playbook (4/4)

| Command Output Clues | Root Cause | Fix / Exam Rule |
| :--- | :--- | :--- |
| **`show ip ospf interface`**: `Hello 10 / Dead 40` vs. `Hello 5 / Dead 20` | Mismatched OSPF Hello/Dead timers prevent adjacency. | Match timers on both ends. **Process ID** is locally significant and does NOT prevent adjacency. |
| **`show etherchannel summary`**: `Po1(SD)` + `LACP` + `(I)` vs. `Po1(SU)` + `-` + `(P)` | One switch uses LACP, the peer uses static mode `on` (`-`). | Remove old group (`no channel-group 1`) and set `channel-group 1 mode active` on the peer. |
| **`show ip nat statistics`** (`Misses > 0`, `Hits: 0`) + **`show access-lists`** | NAT ACL matches wrong subnet; inbound ACL lacks `permit icmp` (drops via implicit deny). | Fix NAT ACL subnet and add explicit `permit icmp` / `permit ip any any` where required. |
| **`show ip route`**: `/24` (`S`, AD 1) vs. `/26` (`D`, AD 90) vs. `/27` (`O`, AD 110) | **Longest Prefix Match** always wins before Administrative Distance. | `/27` (`10.10.5.32/27`) wins for `10.10.5.33` despite OSPF having a higher AD than Static/EIGRP. |
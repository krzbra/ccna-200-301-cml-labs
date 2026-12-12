# CCNA Cheatsheet — Enterprise Campus Integration (MEGA-LAB)

## 1. HSRP v2 (Dual-Stack) & Interface Tracking

| Parameter | IPv4 Group | IPv6 Group |
| :--- | :--- | :--- |
| **Version Required** | v1 or v2 (`standby version 2` recommended) | **v2 mandatory** (`standby version 2`) |
| **Group Numbers** | `0–4095` (v2) | Separate from IPv4 on same SVI (e.g., `110, 120, 199`) |
| **Virtual Gateway** | `standby 10 ip 10.10.0.1` | `standby 110 ipv6 autoconfig` (Link-Local `FE80::...`) |
| **Active Election** | Highest Priority (default `100`) → Highest IP | Highest Priority (default `100`) → Highest IPv6 |
| **Preemption** | Disabled by default (`standby <grp> preempt`) | Disabled by default (`standby <grp> preempt`) |
| **Uplink Failover** | `track 1 interface Gi0/0 line-protocol` + `standby <grp> track 1 decrement 20` | Same `track` object applied to IPv6 group |

---

## 2. OSPFv2 vs. OSPFv3 (Single Area 0)

| Feature | OSPFv2 (IPv4) | OSPFv3 (IPv6) |
| :--- | :--- | :--- |
| **Global Prerequisite** | `ip routing` (on L3 switches) | `ipv6 unicast-routing` (mandatory) |
| **Interface Activation** | `network` in router mode OR `ip ospf 1 area 0` on interface | **Interface mode only:** `ipv6 ospf 1 area 0` |
| **Routed Switch Port** | `no switchport` required on physical L3 link | `no switchport` required on physical L3 link |
| **Passive SVIs** | `router ospf 1` → `passive-interface Vlan10` | `ipv6 router ospf 1` → `passive-interface Vlan10` |
| **Default Route** | `default-information originate` | `default-information originate` |
| **Next-Hop in Table** | Neighbor IPv4 interface address | Neighbor **Link-Local (`FE80::`)** address |

---

## 3. NAT / PAT, DHCP Relay, NTP & Syslog

### PAT (NAT Overload) — 3-Step Checklist
1. **Define inside traffic (Standard ACL):**
   ```cisco
   ip access-list standard NAT_TRAFFIC
    permit 10.10.0.0 0.0.3.255
   ```
2. **Mark interface roles:** `ip nat inside` (LAN/L3 uplinks) and `ip nat outside` (WAN).
3. **Bind overload rule:**
   ```cisco
   ip nat inside source list NAT_TRAFFIC interface GigabitEthernet0/0 overload
   ```

### DHCP Relay, NTP & Syslog Quick Reference
* **DHCP Relay:** Configured on the L3 gateway (`interface Vlan10`) pointing to the DHCP server IP (`ip helper-address <server-ip>`), **never** to the local HSRP VIP.
* **NTP Loopback Best Practice:** Advertise a `/32` `Loopback0` in OSPF and bind `ntp source Loopback0` on the master (`ntp master 4`) so clients stay synchronized if one physical link fails.
* **Syslog Severity Levels (`0–7`):** `logging trap warnings` sends levels `0` (*emergencies*) through `4` (*warnings*).

---

## 4. ACL Placement & Syntax Rules

| ACL Type | Placement Rule | Applied Command | Key Exam Traps |
| :--- | :--- | :--- | :--- |
| **Standard ACL** | Closest to **destination** (filters source IP only) | `ip access-group <name> in\|out` (interfaces) / `access-class <name> in` (VTY) | Always ends with **implicit `deny any`** |
| **Extended ACL** | Closest to **source** (filters src/dst IP, protocol, port) | `ip access-group <name> in` on source SVI | Use **`eq`** before port (`eq 80`, `eq 443`); use protocol **`ip`** (not `any`) for all IP traffic |

```cisco
! Extended ACL template (specific permits -> explicit block -> permit rest)
ip access-list extended USERS_TO_SERVERS
 permit tcp 10.10.0.0 0.0.0.127 10.10.0.128 0.0.0.31 eq 80
 permit tcp 10.10.0.0 0.0.0.127 10.10.0.128 0.0.0.31 eq 443
 permit icmp 10.10.0.0 0.0.0.127 10.10.0.128 0.0.0.31
 deny ip 10.10.0.0 0.0.0.127 10.10.0.128 0.0.0.31
 permit ip any any
```

---

## 5. Exam Traps & Troubleshooting Gotchas

* **`no ip routing` on L2 Switches:** If `ip routing` is active on a switch, `ip default-gateway` is completely ignored.
* **VTY Line Mode:** Always enter `line vty 0 15` (not `interface vty`) and bind with `access-class <ACL> in` (not `ip access-group`).
* **HSRP Tracking Math:** Default decrement is `10`. If Active priority is `110` and Standby is `100`, a decrement of `10` causes a tie (`100` vs `100`) — always decrement by **`20`** (or more) so Active drops below Standby (`90 < 100`).
* **OSPF `passive-interface`:** Stops sending/receiving Hello packets on the SVI, **while still advertising the connected subnet** into OSPF.

---

## 6. Verification Commands

| Domain | Command | What to Check |
| :--- | :--- | :--- |
| **L2 / Trunk / LACP** | `show interfaces trunk`, `show etherchannel summary` | Native VLAN `99`, allowed VLANs, flags `(SU)` / `(P)` |
| **RSTP** | `show spanning-tree root` | Root Bridge alignment with HSRP Active switch |
| **HSRP & Tracking** | `show standby brief`, `show track 1` | `Active`/`Standby`, `P` (preempt), priority drop on uplink down |
| **OSPFv2 / OSPFv3** | `show ip ospf neighbor`, `show ipv6 ospf neighbor`, `show ipv6 route ospf` | `FULL` state, ECMP dual next-hops |
| **NAT / ACL** | `show ip nat translations`, `show ip nat statistics`, `show access-lists` | Inside/Outside roles, hit counters (`matches`) |
| **NTP / Syslog** | `show ntp status`, `show ntp associations`, `show logging` | `Clock is synchronized, stratum 5`, trap level `warnings` |
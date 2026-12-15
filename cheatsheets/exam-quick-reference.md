# CCNA 200-301 — Exam Quick Reference

> High-yield last-minute reference covering core protocols, CLI templates, troubleshooting patterns, and common exam traps.

---

## 1. Subnetting & Wildcard Quick Table

| CIDR | Subnet Mask | Wildcard Mask | Total IPs | Usable Hosts |
| :---: | :--- | :--- | :---: | :---: |
| `/24` | `255.255.255.0` | `0.0.0.255` | 256 | 254 |
| `/25` | `255.255.255.128` | `0.0.0.127` | 128 | 126 |
| `/26` | `255.255.255.192` | `0.0.0.63` | 64 | 62 |
| `/27` | `255.255.255.224` | `0.0.0.31` | 32 | 30 |
| `/28` | `255.255.255.240` | `0.0.0.15` | 16 | 14 |
| `/29` | `255.255.255.248` | `0.0.0.7` | 8 | 6 |
| `/30` | `255.255.255.252` | `0.0.0.3` | 4 | 2 |

---

## 2. Routing, Administrative Distance & OSPF

### Route Selection Order (Strict)
1. **Longest Prefix Match** (most specific subnet mask always wins first)
2. **Lowest Administrative Distance (AD)** (when different routing sources advertise the exact same prefix)
3. **Lowest Metric** (within the same routing protocol)

### Default Administrative Distances & Protocol Types

| Route Source | AD | Category |
| :--- | :---: | :--- |
| **Directly Connected** | `0` | — |
| **Static Route** | `1` | — |
| **eBGP** | `20` | Path-Vector |
| **Internal EIGRP** | `90` | Advanced Distance-Vector |
| **OSPF** | `110` | Link-State |
| **IS-IS** | `115` | Link-State |
| **RIP / RIPv2** | `120` | Distance-Vector |
| **External EIGRP** | `170` | Advanced Distance-Vector |
| **iBGP** | `200` | Path-Vector |

* **Static Route on Ethernet:** Always include a **next-hop IP** (exit-interface only causes the router to ARP for the remote destination host, failing when `no ip proxy-arp` is set).
* **Floating Static Route:** Append an AD higher than the primary protocol (e.g., `ip route 192.168.50.0 255.255.255.0 10.0.0.2 120` to back up OSPF).
* **Summary to `Null0`:** Drops unmatched traffic inside a summarized block to prevent routing loops.

### OSPFv2 / OSPFv3 Essentials
* **States:** `Down → Init → 2-Way → ExStart → Exchange → Loading → Full`
* **Cost Formula:** `Reference BW (100 Mbps default) / Interface BW` → `10 Mbps = 10`, `100 Mbps = 1`, `1 Gbps+ = 1` (adjust with `auto-cost reference-bandwidth`).
* **DR / BDR Election (Multi-Access):** Highest **Interface Priority** (default `1`, `0` = never DR/BDR) → Highest **Router ID** (manual → highest `up` Loopback → highest `up` physical IP).
* **Adjacency Requirements (MUST match):** Area ID, Hello/Dead timers (default `10s / 40s`), Subnet Mask, Authentication, MTU (for `FULL`). **Process ID is locally significant** and does NOT need to match.
* **OSPF Troubleshooting Clues:**
  * Stuck in **`EXSTART` / `EXCHANGE`** → **MTU mismatch**.
  * **`2WAY/DROTHER`** → Normal steady state between two `DROTHER` routers.
  * **`FULL` neighbor but empty OSPF routing table** → Mismatched OSPF network types (`POINT_TO_POINT` vs. `BROADCAST`).
  * **`passive-interface`** → Suppresses Hello packets while **still advertising** the connected subnet.

---

## 3. Switching — STP/RSTP, DTP, EtherChannel & HSRP

### STP / RSTP Path Costs & Port States

| Link Speed | 802.1D Short Cost | 802.1w / 802.1t Long Cost |
| :--- | :---: | :---: |
| **10 Mbps** | `100` | `2,000,000` |
| **100 Mbps** | `19` | `200,000` |
| **1 Gbps** | `4` | `20,000` |
| **10 Gbps** | `2` | `2,000` |

* **Root Bridge Election:** **Lowest** Bridge ID (`Priority` default `32768 + VLAN ID`, then lowest MAC).
* **STP (802.1D) States:** `Blocking → Listening → Learning → Forwarding`
* **RSTP (802.1w) States:** `Discarding → Learning → Forwarding`
* **PortFast + BPDU Guard:** Access port set to PortFast immediately enters **`err-disable`** upon receiving any BPDU.
* **L2 Switch Gotcha:** `ip default-gateway` is ignored unless `no ip routing` is configured.

### DTP & EtherChannel Modes

| Protocol | Forms Bundle / Trunk | Does NOT Form |
| :--- | :--- | :--- |
| **DTP (Trunking)** | `desirable` + `auto`/`desirable`, or `trunk` + `trunk` | `auto` + `auto` → Access; `switchport nonegotiate` disables DTP |
| **LACP (IEEE 802.3ad)** | `active` + `active`, `active` + `passive` | `passive` + `passive` |
| **PAgP (Cisco)** | `desirable` + `desirable`, `desirable` + `auto` | `auto` + `auto` |
| **Static EtherChannel** | `on` + `on` | Never mix `on` with LACP or PAgP |

* **`show etherchannel summary` Flags:** `(P)` bundled · `(I)` stand-alone (peer not negotiating) · **`(s)` suspended** (config mismatch or no compatible LACP partner) · `(H)` LACP hot-standby · `(D)` down/shutdown · `(SU)` L2 in use · `(SD)` L2 down.

### HSRP (v1 vs. v2)
* **States:** `Initial → Learn → Listen → Speak → Standby → Active`
* **Election:** **Highest** Priority (default `100`) → Highest IP. Preemption is off by default (`standby <grp> preempt`).
* **HSRPv1:** Multicast `224.0.0.2` · Virtual MAC `0000.0c07.acXX` (groups `0–255`).
* **HSRPv2:** Multicast `224.0.0.102` · Virtual MAC `0000.0c9f.fXXX` (groups `0–4095`, **mandatory for IPv6**).
* **Interface Tracking:** Default decrement is `10`. If Active = `110` and Standby = `100`, decrement by **`20`** (`standby 10 track 1 decrement 20`) to avoid a tie.

---

## 4. IPv6 Fundamentals

| Address Type | Prefix / Scope | Behavior / Exam Rule |
| :--- | :--- | :--- |
| **Global Unicast** | `2000::/3` | Public, globally routable (1-to-1) |
| **Unique Local (ULA)** | `FC00::/7` (`FD00::/8`) | Private, internal site routing (not internet-routable) |
| **Link-Local** | `FE80::/10` | Auto-configured on every IPv6 interface; local link only |
| **Anycast** | Same as Unicast | **One-to-nearest** (multiple servers share one IP; routing picks closest) |
| **Multicast** | `FF00::/8` | **One-to-many** (replaces IPv4 broadcast; IPv6 has NO broadcast) |

* **Key Link-Local Multicast:** `FF02::1` = All Nodes · **`FF02::2` = All Routers** (NDP RS target) · `FF02::5` = OSPFv3 Routers · `FF02::6` = OSPFv3 DR/BDR.
* **NDP (ICMPv6):** Router Solicitation/Advertisement (SLAAC), Neighbor Solicitation/Advertisement (replaces ARP).
* **EUI-64:** Split 48-bit MAC in half → insert `FFFE` → invert the 7th bit (U/L bit).
* **CLI Essentials:** Enable routing/RAs globally with `ipv6 unicast-routing`; static routes to a `FE80::` next-hop **must** include the exit interface (`ipv6 route 2001:db8:20::/64 Gi0/0 fe80::2`).
* **NAT64:** Enables **IPv6-only** clients to reach **IPv4-only** servers.

---

## 5. NAT & ACL Zero-Mistake Templates

### NAT Terminology Matrix
> **Rule:** 1st word = **WHOSE host** (`Inside` = yours, `Outside` = internet). 2nd word = **VIEWPOINT** (`Local` = LAN view, `Global` = WAN/internet view).

| Term | Owner | Meaning |
| :--- | :--- | :--- |
| **Inside Local** | Your LAN | Private IP of your internal host |
| **Inside Global** | Your LAN | Public IP representing your internal host on the internet |
| **Outside Local** | Internet | External host IP as seen from inside your LAN |
| **Outside Global** | Internet | Real public IP of the external host on the internet |

* **Order of Operations:** `inside → outside`: **Routing first, then NAT** · `outside → inside`: **NAT first, then Routing**.

```cisco
! Static NAT (1:1 — no ACL, no 'outside' keyword between IPs)
ip nat inside source static 10.20.0.10 198.51.100.10

! Dynamic NAT / PAT Pool (ALWAYS uses 'netmask', NEVER wildcard; no 'inside' in pool cmd)
ip nat pool INET 203.0.113.10 203.0.113.14 netmask 255.255.255.248
ip nat inside source list 1 pool INET overload

! Interface PAT (NEVER apply the NAT ACL with 'ip access-group'!)
ip nat inside source list NAT_LAN interface GigabitEthernet0/0 overload
```

### ACL Rules & Placement
* **Placement:** **Standard ACL** closest to **destination** · **Extended ACL** closest to **source** · Policy enforcement in 3-tier design = **Distribution layer**.
* **Evaluation:** Top-down, first-match, ends with **implicit `deny any`**. Put specific host exceptions **before** subnet rules.
* **Port Operators (`eq`):** Require **`tcp`** or **`udp`** (never `ip`).
* **Direction on SVI:** Traffic originating from users in VLAN 20 enters the gateway → apply **`in`** on `interface Vlan20`.
* **Return Traffic (WAN `in`):** Server port is on the **source** side (`permit tcp any eq 443 203.0.113.16 0.0.0.15`).
* **VTY Lines:** Always use `access-class <ACL> in` under `line vty 0 15`.

---

## 6. Layer 2 Security (DHCP Snooping, DAI, Port Security, 802.1X)

```cisco
! DHCP Snooping (3 mandatory steps + Option 82 fix)
ip dhcp snooping
ip dhcp snooping vlan 10,20
no ip dhcp snooping information option
ip dhcp snooping database flash:snoop_db.txt
interface GigabitEthernet0/1
 ip dhcp snooping trust

! Dynamic ARP Inspection (validates ARP against Binding Table; default 15 pps -> err-disable)
ip arp inspection vlan 10,20
interface GigabitEthernet0/1
 ip arp inspection trust

! Static-IP Server Exception for DAI (ARP ACL)
arp access-list STATIC_SERVERS
 permit ip host 10.10.20.10 mac host aaaa.bbbb.cccc
exit
ip arp inspection filter STATIC_SERVERS vlan 20
```

* **Port Security Violation Modes:** `shutdown` (default — `err-disable`, logs, drops) · `restrict` (drops, logs, increments counter) · `protect` (drops silently). Static sticky MAC: `switchport port-security mac-address sticky <mac>`.
* **802.1X Roles:** **Supplicant** = endpoint PC · **Authenticator** = switch/AP (on `switchport mode access`) · **Authentication Server** = RADIUS/ISE. Non-802.1X devices fall back to **MAB**.

---

## 7. Well-Known Ports, IP Services & Syslog

| Service | Protocol & Port(s) | Service | Protocol & Port(s) |
| :--- | :--- | :--- | :--- |
| **FTP** | `TCP 20 / 21` | **HTTPS** | `TCP 443` |
| **SSH** | `TCP 22` | **NTP** | `UDP 123` |
| **Telnet** | `TCP 23` | **SNMP** | `UDP 161` (poll) / `162` (trap) |
| **SMTP** | `TCP 25` | **Syslog** | `UDP 514` |
| **TACACS+** | `TCP 49` | **RADIUS** | `UDP 1812 / 1813` (legacy `1645 / 1646`) |
| **DNS** | `UDP / TCP 53` | **CAPWAP** | `UDP 5246` (ctrl) / `5247` (data) |
| **DHCP** | `UDP 67` (srv) / `68` (cli) | **HTTP** | `TCP 80` |
| **TFTP** | `UDP 69` | **POP3 / IMAP** | `TCP 110` / `TCP 143` |

* **Syslog Severity Levels (`0–7`):** `0` Emergencies · `1` Alerts · `2` Critical · `3` Errors · `4` Warnings · `5` Notifications · `6` Informational · `7` Debugging (`logging trap warnings` sends `0–4`).
* **DHCP:** `ip helper-address <server-ip>` on gateway SVI/router interface (uses `GIADDR`); `ip dhcp excluded-address` is **inclusive** on both ends; Options: `6` DNS, `15` Domain, `43` WLC, **`66` TFTP**.
* **NTP:** Stratum `1–15` valid (`16` = unsynchronized). Auth requires all 3: `ntp authentication-key 1 md5 <key>`, `ntp trusted-key 1`, `ntp authenticate`.
* **SNMP:** `snmp-server host <ip>` sets trap target. SNMPv3 `authPriv` = authentication (SHA) + encryption (AES).
* **QoS:** L3 marking = **DSCP** (`EF / 46` for VoIP); L2 marking = **CoS** (802.1Q). **Policing** drops/re-marks excess; **Shaping** buffers excess. **LLQ** = strict priority queue for voice. Trust Boundary = IP phone or access switch port.
* **Interface Diagnostics:** `late collisions` (one end) + `CRC / input errors` (peer) = **Duplex mismatch**. EMI on copper = **CRC / input errors**. `giants` = frames `> 1518 B` (`1522 B` with 802.1Q).

---

## 8. Wireless, SDN & Automation

* **WLAN Basics:** **CAPWAP** tunnel connects **Lightweight AP ↔ WLC**. **SSID** = network name · **BSSID** = AP radio MAC · **BSS** = single AP cell · **ESS** = multiple APs sharing one SSID (roaming).
* **Channels & Security:** 2.4 GHz non-overlapping = **`1, 6, 11`** · **WPA3-Personal** uses **`SAE`** (prevents offline dictionary attacks, adds Forward Secrecy) · **802.11r** = Fast Roaming.
* **SDN Architecture:** **Underlay** = physical L3 fabric · **Overlay** = virtual VXLAN tunnels · **Southbound Interface (SBI)** = Controller ↔ Network Devices (NETCONF, RESTCONF, OpenFlow) · **Northbound Interface (NBI)** = Controller ↔ Apps (REST API).
* **Cisco Catalyst / DNA Center:** **Network Time Travel** = compare historical vs. current client performance · **Path Trace** = hop-by-hop packet path diagnostics.
* **JSON Syntax:** Keys in **double quotes** (`"key": value`), objects in **`{ }`**, arrays in **`[ ]`**, items separated by **commas `,`** (never `;`).
* **HTTP Status Codes:** `2xx` Success (`200`, `201`) · `3xx` Redirect · `4xx` Client Error (`401`, `404`) · `5xx` Server Error (`500`).
* **Config Management:** **Ansible** = agentless (SSH, YAML Playbooks; `ios_config` `match: exact` requires exact block match) · **Puppet** = agent-based (Manifests) · **Chef** = agent-based (Recipes/Cookbooks).

---

## 9. Exam-Day 60-Second Checklist

* Re-read every stem containing **`NOT`**, **`FALSE`**, **`LEAST`**, or **`EXCEPT`** before clicking Next.
* On `show` outputs, check in order: **interface status/speed/cost** → **timers/MTU/network type** → **trust/mode flags** → **ACL sequence order & implicit deny**.
* Remember **no going back** on Cisco exams — commit cleanly and keep a steady pace (~1 min per MCQ, ~5–7 min per lab simulation).
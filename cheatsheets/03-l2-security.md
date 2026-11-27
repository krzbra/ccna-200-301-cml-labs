# 03 — Layer 2 Security: Port Security, DHCP Snooping & DAI

## Port Security

**Prerequisites & Defaults:**
- Port **must** be statically configured as **`access`** (or static `trunk`) — fails on `dynamic auto` / `dynamic desirable`.
- Default `maximum`: **`1`** MAC address.
- Default `violation` mode: **`shutdown`**.
- **`sticky` MAC addresses** are written into `running-config` — they are **lost on reboot** unless saved with `copy running-config startup-config` (`wr`).

**Configuration:**
```cisco
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation shutdown          ! protect | restrict | shutdown (default)
 switchport port-security mac-address sticky          ! or static: mac-address aaaa.bbbb.cccc
```

**Violation Modes Comparison (MEMORIZE):**
| Mode | Port State | Drops Violating Frames | Increments Violation Counter | Syslog / SNMP Trap |
|---|---|---|---|---|
| **`protect`** | `up/up` | Yes | **No** | No |
| **`restrict`** | `up/up` | Yes | **Yes** | Yes |
| **`shutdown`** *(default)* | **`err-disabled`** | Yes *(all traffic)* | **Yes** | Yes |

**Verification:**
- `show port-security`
- `show port-security interface gi0/1`
- `show port-security address`

---

## DHCP Snooping

**Mitigates:**
1. **DHCP Spoofing (Rogue DHCP Server):** Drops server-originated messages (**`DHCPOFFER`**, **`DHCPACK`**, **`DHCPNAK`**) arriving on **`untrusted`** ports. Clients on untrusted ports may only send `DISCOVER` and `REQUEST`.
2. **DHCP Starvation:** Mitigated by rate-limiting DHCP packets on access ports (`ip dhcp snooping limit rate <pps>`) and verifying L2 source MAC matches DHCP `CHADDR` (`ip dhcp snooping verify mac-address`, enabled by default) paired with Port Security.

**Configuration:**
```cisco
! Global
ip dhcp snooping
ip dhcp snooping vlan 10
no ip dhcp snooping information option               ! Required on IOSvL2 when DHCP server is local (Option 82)

! Uplinks & port facing the legitimate DHCP server
interface GigabitEthernet0/0
 ip dhcp snooping trust

! Host-facing access ports (untrusted by default)
interface GigabitEthernet0/1
 ip dhcp snooping limit rate 15
```

**Verification:**
- `show ip dhcp snooping`
- `show ip dhcp snooping binding`

---

## Dynamic ARP Inspection (DAI)

**How It Works:**
- Mitigates **ARP Poisoning / ARP Spoofing (MITM)**.
- Inspects ARP packets arriving on **`untrusted`** ports against the **DHCP Snooping Binding Table** *(NOT the ARP table!)*.
- **Deployment Order (CRITICAL):** Always enable **DHCP Snooping first** and allow clients to populate the binding table before enabling DAI — otherwise DAI drops all ARP traffic on untrusted ports and breaks connectivity.

**Configuration:**
```cisco
! Global
ip arp inspection vlan 10

! Optional header validation checks
ip arp inspection validate src-mac dst-mac ip

! Uplinks & server-facing trusted ports
interface GigabitEthernet0/0
 ip arp inspection trust
```

**Handling Hosts with Static IP Addresses (ARP ACL):**
```cisco
arp access-list STATIC_SERVERS
 permit ip host 10.10.10.5 mac host aaaa.bbbb.cccc
!
ip arp inspection filter STATIC_SERVERS vlan 10
! Note: appending "static" at the end skips the DHCP Snooping Binding Table completely!
```

**Optional Validation Flags (`ip arp inspection validate`):**
- **`src-mac`**: Ethernet source MAC must match **Sender MAC** inside ARP Request/Reply.
- **`dst-mac`**: Ethernet destination MAC must match **Target MAC** inside ARP Reply.
- **`ip`**: Rejects invalid/unexpected ARP IP addresses (`0.0.0.0`, `255.255.255.255`, and all multicast addresses `224.0.0.0/4`).

**Verification:**
- `show ip arp inspection vlan 10`
- `show ip arp inspection interfaces`
- `show ip arp inspection statistics vlan 10`

---

## Quick Subnetting Reminder
- **$n$-th subnet formula (counting subnet zero as 1st):** $(n - 1) \times \text{block size}$ (e.g., 4th `/27` subnet in `.0/24` is $(4 - 1) \times 32 = .96$, NOT `.128`).

---

## Week 1 L2 Checkpoint — 5 Quick Exam Reminders
1. **PAgP vs LACP Modes:** `desirable` / `auto` = **PAgP** (Cisco, same keywords as DTP); `active` / `passive` = **LACP** (IEEE 802.3ad).
2. **EtherChannel `RU` Flag:** **`R`** = Routed (Layer 3), **`U`** = in Use — requires **`no switchport`** before assigning `channel-group` and IP on `Port-channel`.
3. **Root Port 4-Step Order:** (1) Lowest Root Path Cost → (2) Lowest **Sender** Bridge ID → (3) Lowest **Sender** Port ID → (4) Lowest **Local** Port ID (*"cost, neighbor twice, local last"*).
4. **RSTP (802.1w) 3 States:** **`Discarding`** *(replaces Disabled + Blocking + Listening)* → **`Learning`** → **`Forwarding`**.
5. **DHCP Snooping Untrusted Ports:** Drops **server-originated** messages only (**`OFFER`**, **`ACK`**, **`NAK`**) — client `DISCOVER` and `REQUEST` must pass.
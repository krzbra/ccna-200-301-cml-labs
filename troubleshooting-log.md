# CCNA CML Troubleshooting Log

A running log of real configuration issues, protocol mismatches, and lab quirks encountered and resolved during CCNA preparation.

---

## [2026-11-23] Lab 01 — OpenSSH Client Fails to Connect to Cisco IOSvL2 (`no matching key exchange method`)

- **Symptom:** Connecting via SSH from Alpine Linux (`ADMIN-PC`) to `SW3` (`10.10.99.3`) failed immediately:
  ```text
  Unable to negotiate with 10.10.99.3 port 22: no matching key exchange method found.
  Their offer: diffie-hellman-group-exchange-sha1,diffie-hellman-group14-sha1,diffie-hellman-group1-sha1
  ```
- **Root Cause:** Network connectivity (L2 trunks, SVI `Vlan99`, SSH daemon) was working properly. The modern OpenSSH client on Alpine Linux deprecates legacy SHA-1 key exchange algorithms and `ssh-rsa` host keys offered by the older Cisco IOS 15.2 (`IOSvL2`) image.
- **Resolution:** Configured legacy algorithm compatibility scoped strictly to the management subnet in `~/.ssh/config` on `ADMIN-PC`:
  ```text
  Host 10.10.99.*
      KexAlgorithms +diffie-hellman-group14-sha1
      HostKeyAlgorithms +ssh-rsa
  ```
- **Takeaway:** Very common in production when managing legacy Cisco Catalyst switches from modern Linux/macOS workstations.

---

## [2026-11-23] Lab 01 — `show ip ssh` Reported Version `1.99` Instead of `2.0`

- **Symptom:** After generating a 2048-bit RSA keypair, `show ip ssh` displayed `SSH Enabled - version 1.99`.
- **Root Cause:** Cisco IOS defaults to SSHv1/v2 compatibility mode (`1.99`) until version 2 is explicitly enforced.
- **Resolution:** Added `ip ssh version 2` in global configuration mode across `SW1`, `SW2`, and `SW3`, then verified `SSH Enabled - version 2.0` and saved config (`wr`).---

## [2026-11-24] Lab 02 — Missing VLAN `999` on Active Trunks After CML Node Wipe

- **Symptom:** After stopping and wiping `SW2` in CML to add extra interfaces for EtherChannel, `show interfaces trunk` showed `10,20,99,999` under *Vlans allowed on trunk*, but only `10,20,99` under *Vlans allowed and active in management domain* and *STP forwarding*.
- **Root Cause:** Performing **Wipe Node** in CML clears NVRAM and `vlan.dat`. Re-importing `running-config` restored interface/trunk commands, but VLAN definitions (stored separately in `vlan.dat` in default VTP Server mode) were lost and VLAN `999` had not been recreated.
- **Resolution:** Recreated `vlan 999` (`name NATIVE`) on `SW2` (and verified `show vlan brief` across all switches). Confirmed `10,20,99,999` appeared in all three sections of `show interfaces trunk`.
- **Takeaway:** Never stop reading `show interfaces trunk` at the first section — comparing *allowed* vs *allowed and active* immediately exposes missing or shut-down VLANs in `vlan.dat`.

---

## [2026-11-24] Lab 02 — EtherChannel Failed to Bundle Cleanly Due to Missing `switchport nonegotiate`

- **Symptom:** Member ports failed to aggregate cleanly into the Port-Channel during initial EtherChannel setup despite matching VLAN and trunk encapsulation settings.
- **Root Cause:** One physical member interface was missing `switchport nonegotiate` while the paired member port had DTP disabled, causing a configuration consistency mismatch across the bundle.
- **Resolution:** Audited member interface configs with `show running-config interface <port>` / `show interfaces <port> switchport`, standardized `switchport nonegotiate` across both physical ports and the logical `Port-channel`, and bounced the ports (`shutdown` / `no shutdown`). Both ports transitioned to `(P)` under `Po1(SU)`/`Po2(SU)`.
- **Takeaway:** Always apply trunk and DTP settings identically via `interface range` while ports are in `shutdown`, then verify every member port shows `(P)` in `show etherchannel summary`.

---

## [2026-11-25] Lab 03 — BPDU Guard `err-disabled` Trigger & Recovery Drill (`SW3 Gi0/3`)

- **Symptom:** After enabling `spanning-tree bpduguard enable` on inter-switch trunk `SW3 Gi0/3` (connected to `SW1`), the interface immediately dropped into `err-disabled` state upon receiving a BPDU from `SW1`.
- **Verification:** Confirmed root cause via `show interfaces status err-disabled` (reason: `bpduguard`).
- **Resolution:** Removed `no spanning-tree bpduguard enable` from the trunk port, then manually recovered the interface using `shutdown` followed by `no shutdown`. Verified the link returned cleanly to STP forwarding (`Root FWD` for VLAN 10, `Altn BLK` for VLAN 20).
- **Takeaway:** Unlike `Root Guard` and `Loop Guard` (which auto-recover once the condition clears), a `BPDU Guard` violation stays permanently `err-disabled` until manually bounced (`shut`/`no shut`) or auto-recovered via `errdisable recovery cause bpduguard`.
---

## [2026-11-26] Lab 04 — DHCP Pool Troubleshooting & Option 82 Handling with DHCP Snooping

- **Symptom:** Getting DHCP leases delivered from `R1-DHCP` across the L2 switching fabric to `PC1` and `PC2` required extended troubleshooting before `udhcpc` received addresses from `VLAN10_POOL`.
- **Root Causes / Checklist:** End-to-end DHCP with snooping breaks if any single link in the chain fails: router interface state/IP mismatch with pool network, `SW2 Gi0/3` not assigned to VLAN 10, missing `ip dhcp snooping trust` on the server port or inter-switch trunks, or Cisco IOSvL2 inserting **Option 82** (`giaddr 0.0.0.0`) causing the IOS DHCP server to drop `DHCPDISCOVER`.
- **Resolution:** Verified `R1-DHCP` pool configuration (`network 10.10.10.0/24`, excluded `.1–.20`), confirmed `SW2 Gi0/3` in VLAN 10 as `Trusted`, applied `no ip dhcp snooping information option` across `SW1`–`SW3`, and verified active binding on `SW1` (`52:54:00:74:7F:BB → 10.10.10.22`).
- **Takeaway:** Always verify DHCP end-to-end **before** enabling DAI, and trace the trust path hop-by-hop from client port to DHCP server via `show ip dhcp snooping`.

---

## [2026-11-26] Lab 04 — Port Security (`Shutdown` vs `Restrict`) & DAI Spoofing Drills (`SW1`)

- **Symptom (Controlled Drills):**
  1. Changing MAC address on `PC1` triggered `err-disabled` on `SW1 Gi0/1` (`violation shutdown`, `Security Violation Count: 3`).
  2. Changing MAC address on `PC3` kept `SW1 Gi0/2` `up/up` while silently dropping unauthorized frames and incrementing `Security Violation Count: 37` (`violation restrict`).
  3. Manually assigning unauthorized static IP `10.10.10.99/24` on `PC1` triggered DAI drops (`DHCP Drops: 6` in `show ip arp inspection statistics vlan 10`).
- **Resolution:** Restored original MACs, bounced `SW1 Gi0/1` (`shutdown` / `no shutdown`), and renewed `PC1` lease via `udhcpc -i eth0`. Confirmed `Forwarded: 12` / `DHCP Permits: 5` and full `PC1 ↔ PC2` reachability.

---

## [2026-11-27] Lab 05 — CML `vlan.dat` Loss on Lab Cloning & Stale `Edit Config`

- **Symptom:** Cloning previous CML labs or wiping nodes repeatedly reverted switch configs to Day 1 and dropped VLAN definitions (`10`, `20`, `30`, `99`, `999`), requiring daily recreation.
- **Root Cause:** In default `VTP Server` mode, IOSvL2 stores VLANs in binary `vlan.dat` rather than `running-config`, so CML's `Extract Configurations` omits them. Additionally, running `Extract Configurations` while consoles sit at password/banner prompts fails to overwrite `Edit Config`.
- **Resolution:** Configured `vtp mode transparent` on `SW1`–`SW3` (saving VLAN definitions directly into `running-config`) and ensured every device console is left at the privileged `#` prompt after `wr` before running **Extract Configurations**.
- **Takeaway:** Always verify `show running-config | section ^vlan` and inspect the CML **Edit Config** tab before exporting or cloning a lab.

---

## [2026-11-27] Lab 05 — Trunk Allowed-VLAN Overwrite & Native VLAN Mismatch (`SW2 Gi0/0`)

- **Symptom:** Typing `switchport trunk allowed vlan 30` (missing `add`) wiped VLANs `10,20,99,999` from the trunk, while changing Native VLAN to `1` triggered `%CDP-4-NATIVE_VLAN_MISMATCH` and STP `PVID_Inc` blocking.
- **Resolution:** Restored `switchport trunk native vlan 999` and `switchport trunk allowed vlan 10,20,99,999`, verified `add`/`remove` syntax, and confirmed `0` entries in `show spanning-tree inconsistentports`.

---

## [2026-11-27] Lab 05 — STP Root Guard Trigger & Auto-Recovery (`SW1 Gi0/3`)

- **Symptom:** Lowering VLAN 10 priority to `4096` on `SW3` caused `SW1 Gi0/3` (configured with `spanning-tree guard root`) to immediately block VLAN 10 as `Root Inconsistent` (`show spanning-tree inconsistentports`).
- **Resolution:** Removed the superior priority on `SW3`. Without issuing `shutdown`/`no shutdown` on `SW1`, Root Guard automatically unblocked the port (`%SPANTREE-2-ROOTGUARD_UNBLOCK: Root guard unblocking port GigabitEthernet0/3 on VLAN0010`).
- **Takeaway:** Root Guard is configured per-interface, blocks per-VLAN, and auto-recovers as soon as superior BPDUs cease.

---

## [2026-11-27] Lab 05 — Static-IP Server Blocked by DAI (`PC2: 10.10.10.50` on `SW3 Gi0/1`)

- **Symptom:** Assigning static IP `10.10.10.50/24` on `PC2` (untrusted DAI port) caused pings to `10.10.10.1` to fail while `DHCP Drops` incremented to `3` in `show ip arp inspection statistics vlan 10`.
- **Root Cause:** Static hosts do not perform DORA exchanges and have no entry in the DHCP Snooping Binding Table used by DAI.
- **Resolution:** Created `arp access-list STATIC_SERVERS` permitting `10.10.10.50` ↔ `5254.00bc.2549`, attached it via `ip arp inspection filter STATIC_SERVERS vlan 10` (omitting `static` so DHCP clients keep working), and verified `ACL Permits: 1` with `0%` ping loss to both `10.10.10.1` and `10.10.10.22`.

---

## [2026-11-28] Lab 06 — `PC3` Unreachable in VLAN 20 After Lab Cloning (`SW1 Gi0/2` Port Security)

- **Symptom:** During Stage A (ROAS) testing, `R1-DHCP` could ping `PC4` (`10.10.20.12`) at 100%, but `PC3` (`10.10.20.11`) failed all pings in both directions despite `SW1 Gi0/2` showing `up/up`.
- **Root Cause:** Cloning the CML lab regenerated `PC3`'s MAC address, while `SW1 Gi0/2` retained the previous day's `switchport port-security mac-address sticky` entry in `violation restrict` mode — silently dropping all frames from `PC3` while keeping the port `up/up`.
- **Resolution:** Cleared the stale sticky MAC on `SW1 Gi0/2` (`clear port-security sticky interface gi0/2` / removed old sticky entry from interface config). `PC3` immediately learned its new MAC and regained full cross-VLAN reachability.

---

## [2026-11-28] Lab 06 — L2 Switch SVIs (`10.10.99.1–.3`) Unreachable from Other VLANs (`IOSvL2` Default `ip routing`)

- **Symptom:** In Stage A (ROAS), `PC1` (`VLAN 10`) could ping `PC3`/`PC4` (`VLAN 20`) and all router subinterfaces, but received `0%` replies from switch management SVIs (`10.10.99.1–.3`) despite `ip default-gateway 10.10.99.254` being configured.
- **Root Cause:** Cisco `IOSvL2` images in CML ship with **`ip routing` enabled by default**. When `ip routing` is active, IOS ignores `ip default-gateway`, leaving the switches with no return route to `10.10.10.0/24`.
- **Resolution:** Disabled L3 routing (`no ip routing`) on L2 switches (`SW1`, `SW3`, and temporarily `SW2` during Stage A) and verified `show ip route` displayed `Default gateway is 10.10.99.254`. Pings and `traceroute` from `PC1` to `10.10.99.1` succeeded immediately.

---

## [2026-11-29] Lab 07 — Remote Router (`R3`) Does Not Fail Over Static Route on Upstream Link Failure

- **Symptom:** Shutting down `R1 Gi0/0` immediately triggered `R1`'s Floating Static backup (`[5/0] via 10.0.13.2`), but `R3# show ip route static` continued using its primary route via `10.0.23.1` (`R2`). Return traffic became asymmetric (or blackholed if `R2` lacked a path back to `R1`).
- **Root Cause:** Standard static routes only monitor the status of the **local exit interface**. Because `R3 Gi0/1` (towards `R2`) remained `up/up`, `R3` had no visibility into the remote `R1–R2` link failure.
- **Takeaway / Resolution:** Expected architectural limitation of pure static routing. In production, detecting remote failures requires either **IP SLA + Enhanced Object Tracking** bound to the static route or migrating to a dynamic routing protocol with neighbor keepalives (e.g., **OSPFv2**, covered in Lab 08).

---

## [2026-11-30] Lab 08 — Missing OSPF Adjacency Between `R2` and `R3` (`Subnet Mask Mismatch`)

- **Symptom:** Traffic from `PC1` to `PC2` bypassed `R2` and used the high-cost backup link (`R1–R3`, cost `50`). `show ip ospf neighbor` on `R2` and `R3` showed only `R1`, with no adjacency on `R2 Gi0/1 ↔ R3 Gi0/1` (`10.0.23.0/30`).
- **Root Cause:** `R2 Gi0/1` was misconfigured with a `/24` subnet mask (`255.255.255.0`) while `R3 Gi0/1` used `/30` (`255.255.255.252`). On Broadcast networks, OSPF verifies the subnet mask inside Hello packets and drops mismatched neighbors.
- **Resolution:** Corrected `R2 Gi0/1` to `10.0.23.1 255.255.255.252`. The `R2–R3` adjacency immediately transitioned to `FULL`, and traffic shifted to the preferred `R1 → R2 → R3` path (total cost `30`).

---

### [Day 14 — 2026-12-06] NTP Clients Stuck in `.INIT.` / `reach 0` Against Cisco IOSv `ntp master 3`
* **Symptom:** After configuring `clock set` and `ntp master 3` on `R2`, `R2# show ntp associations` showed `*~127.127.1.1 (reach 377)`, yet `R2# show ntp status` reported `Clock is unsynchronized`, and NTP clients (`R1`, `R3`) remained stuck at `st 16`, `.INIT.`, `reach 0` with `poll 256`.
* **Root Cause:** In Cisco IOS 15.x (NTPv4), a newly started IOSv router without saved drift calibration enters **`loopfilter state is 'FREQ' (Drift being measured)`** for **900 seconds (15 minutes)** before declaring itself synchronized (`CTRL`). While in `FREQ`, the master marks outgoing NTP replies as unsynchronized, so clients reject it and back off their poll interval.
* **Fix & Lesson Learned:** Avoid re-running `clock set` or `no ntp master` (which resets the 900s timer). Wait for `ntp uptime` on the master to pass `90000` (1/100s) and transition to `Clock is synchronized` (`CTRL`), then cycle `no ntp server` / `ntp server` on clients to reset the `poll 256` backoff immediately.
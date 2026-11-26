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
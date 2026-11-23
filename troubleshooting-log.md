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
- **Resolution:** Added `ip ssh version 2` in global configuration mode across `SW1`, `SW2`, and `SW3`, then verified `SSH Enabled - version 2.0` and saved config (`wr`).
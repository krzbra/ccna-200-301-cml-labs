# 01 — Cisco IOS Basics & SSHv2 Hardening

## Base Device Hardening

**Configuration:**
```cisco
hostname SW1
no ip domain-lookup
service password-encryption
enable secret Cisco123!
banner motd # Authorized Access Only! #

line console 0
 logging synchronous
 exec-timeout 5 0
```

## SSHv2-Only Remote Management

**Prerequisites before generating RSA keys:**
1. Non-default `hostname` (cannot remain `Switch` or `Router`)
2. Configured `ip domain-name` (keys are bound to `<hostname>.<domain>`)

**Configuration:**
```cisco
ip domain-name ccnalab.local
username admin privilege 15 secret Admin123!
crypto key generate rsa modulus 2048
ip ssh version 2

line vty 0 4
 login local
 logging synchronous
 transport input ssh

! Optional: block unused VTY lines
line vty 5 15
 transport input none
```

**Verification:**
- `show ip ssh` — confirm **`SSH Enabled - version 2.0`** (NOT `1.99`)
- `show ssh` — active SSH sessions
- `show running-config | section line vty` — check `login local` and `transport input ssh`

**CCNA Exam Gotchas:**
- **Minimum RSA key size for SSHv2:** **`768` bits** (below 768 bits, IOS only enables SSHv1). While `2048` bits is best practice in production, exam questions often test the `768`-bit minimum.
- **`SSH Enabled - version 1.99`** means both SSHv1 and SSHv2 are accepted. Always run `ip ssh version 2` when asked for SSHv2-only.
- **Always save config in exam labs:** `copy running-config startup-config` (or `wr`).
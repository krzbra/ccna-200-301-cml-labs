# IP Services Cheat Sheet — DHCP, NTP, Syslog, SNMP, CDP/LLDP & QoS (CCNA 200-301)

## 1. Key Ports & Transport Protocols (Exam Must-Know)
| Service | Protocol & Port(s) | Notes |
|---|---|---|
| **DHCPv4** | **`UDP 67`** (Server) / **`UDP 68`** (Client) | Process: **DORA** (Discover, Offer, Request, Acknowledge) |
| **TFTP** | **`UDP 69`** | Connectionless file transfer (no auth, no encryption) |
| **NTP** | **`UDP 123`** | Hierarchical clock synchronization |
| **SNMP** | **`UDP 161`** (Poll/Get/Set) / **`UDP 162`** (Traps/Informs) | Agent listens on `161`, Manager receives traps on `162` |
| **Syslog** | **`UDP 514`** | Centralized event logging |
| **SSH** | **`TCP 22`** | Encrypted remote CLI management |

## 2. DHCPv4 Relay Agent (`ip helper-address`)
* Configured on the **client-facing interface** (where broadcast `DHCP Discover` arrives).
* Router modifies two key fields before forwarding:
  1. Converts destination `255.255.255.255` to **unicast** (the DHCP server IP).
  2. Sets source IP and the **`GIADDR` (Gateway IP Address)** field to the receiving LAN interface IP so the central DHCP server knows **which pool** to lease from.

## 3. NTP Stratum Hierarchy
* **`Stratum 0`:** Physical authoritative clock (atomic clock / GPS — not directly on the network).
* **`Stratum 1`–`15`:** Valid network NTP servers (`Stratum 1` = best, **`Stratum 15`** = max valid hop count).
* **`Stratum 16`:** **Unsynchronized** / unusable clock.
* Each client increments its server's stratum by `+1` (e.g., `ntp master 3` → clients become `Stratum 4`).

## 4. Syslog Severity Levels (`0` = Most Critical → `7` = Least Critical)
> Mnemonic: **E**very **A**wesome **C**isco **E**ngineer **W**ill **N**eed **I**cecream **D**aily

| Level | Keyword | Level | Keyword |
|---|---|---|---|
| **`0`** | **Emergencies** | **`4`** | **Warnings** |
| **`1`** | **Alerts** | **`5`** | **Notifications** |
| **`2`** | **Critical** | **`6`** | **Informational** |
| **`3`** | **Errors** | **`7`** | **Debugging** |

* `logging trap warnings` (`4`) sends levels **`0–4`** (everything equal to or more severe than `4`).

## 5. SNMPv2c vs SNMPv3 Security Levels
* **SNMPv2c:** Uses plaintext community strings (`RO` / `RW`) — no encryption.
* **SNMPv3** (all levels use a **username**):
  * **`noAuthNoPriv`:** Username only; no hashing, no encryption.
  * **`authNoPriv`:** Authentication via **MD5 / SHA**; no encryption.
  * **`authPriv`:** Authentication (**MD5 / SHA**) **AND** encryption (**DES / 3DES / AES**).

## 6. CDP vs LLDP (Layer 2 Neighbor Discovery)
* **CDP:** Cisco proprietary, **enabled by default**. Disable globally: **`no cdp run`** | per-interface: **`no cdp enable`**.
* **LLDP:** Open standard (**IEEE `802.1AB`**), **disabled by default**. Enable globally: **`lldp run`** | per-interface: `lldp transmit` / `lldp receive`.

## 7. QoS Fundamentals (VoIP Targets & Policing vs Shaping)
* **3 Key VoIP Metrics & CCNA Limits:** **Latency** $\le 150\text{ ms}$, **Jitter** $\le 30\text{ ms}$, **Packet Loss** $\le 1\%$.
* **Policing:** Immediately **drops** (or re-marks DSCP) traffic exceeding the rate limit (causes TCP retransmissions).
* **Shaping:** **Buffers/queues** excess traffic and releases it smoothly to avoid drops (adds slight delay; typically applied outbound on WAN).
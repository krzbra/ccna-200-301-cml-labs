# Wireless Networking Cheat Sheet — Architecture, CAPWAP, RF & Security (CCNA 200-301)

## 1. Wireless Architectures: Autonomous vs Lightweight AP (Split-MAC)
| Feature | Autonomous AP | Lightweight AP (LAP) + WLC (Split-MAC) |
|---|---|---|
| **Management** | Standalone, configured individually per AP | Centralized via Wireless LAN Controller (WLC) |
| **Traffic Path** | Bridged directly to local switch VLANs | Tunneled to WLC over **CAPWAP** (default `Local` mode) |
| **Switch Port** | `Trunk` (802.1Q) if serving multiple SSIDs/VLANs | `Access` port (AP management VLAN) in `Local` mode |
| **Use Case** | Small office / SOHO (1–3 APs) | Enterprise campus & branch deployments |

## 2. CAPWAP Tunnels & Ports (Exam Must-Know)
* **Protocol:** **UDP** (NOT TCP!).
* **`UDP 5246` — Control Channel:** AP management, configuration, authentication; encrypted with **DTLS** by default.
* **`UDP 5247` — Data Channel:** User wireless traffic tunneled between LAP and WLC; unencrypted by default (optional DTLS).

## 3. Key Lightweight AP Modes: `Local` vs `FlexConnect`
* **`Local` (Default):**
  * All client traffic is tunneled to the central WLC via CAPWAP.
  * Switch port to AP = **`Access`** port (single management VLAN).
  * If WAN link to WLC fails, AP stops broadcasting SSIDs and drops clients.
* **`FlexConnect` (Branch Office Mode):**
  * **Connected mode:** CAPWAP control stays with central WLC, while client traffic can be **locally switched** onto branch VLANs (saves WAN bandwidth).
  * **Standalone mode:** If WAN to WLC fails, AP continues broadcasting SSIDs and switching local traffic.
  * Switch port to AP = **`Trunk` (802.1Q)** allowing all local SSID VLANs + AP management VLAN set as **`Native VLAN`**.

## 4. RF Spectrum & Channel Planning (2.4 GHz vs 5 GHz)
| Band | Non-Overlapping Channels | Characteristics & Best Use |
|---|---|---|
| **2.4 GHz** | **`1`, `6`, `11`** (20 MHz wide) | Longer range, better wall penetration, heavily congested, lower throughput |
| **5 GHz** | **20+ channels** (e.g., 36, 40, 44, 48...) | Shorter range, higher throughput, minimal interference — ideal for **high-density** spaces (conference rooms, open offices) |

## 5. WLC Interfaces & WLAN-to-VLAN Mapping
* **Management Interface:** Used for WLC admin GUI/SSH, RADIUS communication, and terminating CAPWAP tunnels.
* **Dynamic Interfaces:** Logical interfaces mapped to specific **VLANs** (e.g., `Corp → VLAN 10`, `Guest → VLAN 20`). Each **WLAN (SSID)** is bound to a Dynamic Interface.
* **WLC Uplink:** Connects to the core/distribution switch via a **Trunk (802.1Q)** port (commonly bundled in a **LAG / EtherChannel**).

## 6. Wireless Security: WPA2 vs WPA3 & Personal vs Enterprise
| Mode / Standard | Encryption & Auth Mechanism | Key Exam Detail |
|---|---|---|
| **WPA2-Personal** | **AES (CCMP)** + Pre-Shared Key (**PSK**) | Vulnerable to **offline dictionary attacks** if 4-way handshake is captured; single shared password |
| **WPA3-Personal** | **AES (GCMP/CCMP)** + **`SAE`** (*Simultaneous Authentication of Equals*) | Replaces PSK; eliminates offline dictionary attacks and adds **Forward Secrecy** |
| **WPA2/WPA3-Enterprise** | **802.1X / EAP** + **RADIUS** | Per-user credentials/certificates; revoke a departing employee in RADIUS without touching other users |

### 802.1X Architecture Roles
1. **Supplicant:** Client device (laptop / smartphone).
2. **Authenticator:** Access Point / WLC (controls network access).
3. **Authentication Server:** Central **RADIUS** server (validates credentials, e.g., Cisco ISE / Active Directory).

## 7. Quick Exam Traps from Day 16 Review
* **CAPWAP runs over `UDP 5246 / 5247`** — never TCP.
* **WPA3-Personal uses `SAE`** — `EAP-TLS` belongs to Enterprise (802.1X with certificates).
* **Syslog runs over `UDP 514`** (TFTP = `UDP 69`, SNMP = `UDP 161/162`).
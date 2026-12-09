# Network Architecture & Enterprise Security Cheat Sheet (CCNA 200-301)

## 1. Campus & Data Center Architectures (Domain 1.2)
| Architecture | Topology & Layers | Key Exam Characteristics |
|---|---|---|
| **3-Tier (Enterprise Campus)** | **Access → Distribution → Core** | Access: VLANs, PoE, Port Security; Distribution: L2/L3 boundary, routing, ACLs, HSRP; Core: high-speed packet switching only (no filtering) |
| **2-Tier (Collapsed Core)** | **Access → Collapsed Core/Dist** | Combines Core and Distribution into a single L3 switch pair for medium-sized networks |
| **Spine-Leaf (Data Center)** | **Leaf ↔ Spine** (full mesh between layers) | Every Leaf connects to every Spine (no Leaf-to-Leaf or Spine-to-Spine links); **L3 ECMP routing** eliminates STP blocking; predictable **2-hop** East-West latency (`Leaf → Spine → Leaf`) |
| **SOHO** | Single all-in-one device | Combines router, switch, wireless AP, and basic firewall for home/small office |

## 2. Cloud Service Models & Shared Responsibility
| Model | Provider Manages | Customer Manages | Examples |
|---|---|---|---|
| **IaaS** | Physical hardware, networking, hypervisor | OS, patches, runtime, applications, data, user access | AWS EC2, Azure VMs |
| **PaaS** | Hardware, OS, runtime, middleware | Application code, data, user access | Heroku, Azure App Service |
| **SaaS** | Entire application stack & infrastructure | **Data, user accounts/permissions, MFA, endpoints** | Microsoft 365, Gmail, Salesforce |

## 3. AAA Protocols: TACACS+ vs RADIUS (Domain 5.0)
| Feature | **TACACS+** (Cisco Proprietary) | **RADIUS** (Open Standard) |
|---|---|---|
| **Transport & Port** | **`TCP 49`** | **`UDP 1812 / 1813`** (legacy: `1645 / 1646`) |
| **Packet Encryption** | **Entire packet** encrypted | **Password only** encrypted |
| **AAA Architecture** | **Separates** Authentication, Authorization, and Accounting | **Combines** Authentication + Authorization into one step |
| **Primary Use Case** | **Device administration** (per-command CLI authorization & logging) | **Network access** (Wi-Fi 802.1X, VPN authentication) |

## 4. VPN Types & GRE over IPsec
* **Site-to-Site VPN:** Permanent encrypted tunnel between network gateways (router/firewall ↔ router/firewall); transparent to end hosts.
* **Remote-Access VPN:** On-demand encrypted tunnel from an individual user's device (e.g., Cisco Secure Client / browser TLS) to the corporate VPN headend.
* **GRE over IPsec:**
  * **GRE** encapsulates multicast/broadcast traffic (e.g., OSPF `224.0.0.5`) into unicast IP packets, but provides **no encryption**.
  * **IPsec** provides confidentiality, integrity, and authentication, but natively carries **unicast only**.
  * Combining them (**GRE over IPsec**) allows dynamic routing protocols to run securely over the public Internet (reduces effective MTU due to extra headers).

## 5. Security Fundamentals, Threats & MFA
* **Core Terminology:**
  * **Vulnerability:** A weakness or flaw in code, system, or configuration.
  * **Threat:** A potential danger or threat actor capable of exploiting a weakness.
  * **Exploit:** Specific code, tool, or technique used to take advantage of a vulnerability.
* **Common Attack Vectors & Mitigations:**
  * **Social Engineering / Phishing:** Manipulating users into revealing credentials → mitigated primarily via **user awareness training**.
  * **Reconnaissance:** Information gathering / port scanning prior to an attack.
  * **Man-in-the-Middle (MitM):** Intercepting/altering traffic between two parties → mitigated with encryption (SSH, HTTPS/TLS, IPsec) and L2 protections (DAI, DHCP Snooping).
  * **DDoS:** Distributed flooding to exhaust bandwidth or compute resources.
* **Multi-Factor Authentication (MFA):** Requires at least **two distinct factors**:
  1. *Something you know* (password, PIN)
  2. *Something you have* (hardware token / YubiKey, authenticator app, smart card)
  3. *Something you are* (biometrics — fingerprint, iris scan)

## 6. Cisco IOS Hardening & SSHv2 Configuration (Exam Must-Know)
* **`enable secret <pass>`** vs **`service password-encryption`**:
  * `enable secret` stores a strong one-way cryptographic hash (Type 5/8/9).
  * `service password-encryption` only applies weak reversible obfuscation (Type 7) to plaintext passwords in `running-config`.
* **Complete SSHv2 Setup (5 Mandatory Steps):**
```cisco
hostname R1
ip domain-name ccna.lab
crypto key generate rsa modulus 2048    ! Required before enabling SSH!
username admin secret StrongPass123
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
```

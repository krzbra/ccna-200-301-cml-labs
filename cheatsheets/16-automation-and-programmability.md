# Automation & Programmability Cheat Sheet (CCNA 200-301 v1.1 — Domain 6.0)

## 1. Network Planes & SDN Architecture
* **Three Device Planes:**
  * **Data Plane (Forwarding Plane):** Physically forwards frames/packets between ports using MAC/CEF tables.
  * **Control Plane:** The "brain" — runs protocols like **OSPF, STP, ARP** to build routing and switching tables.
  * **Management Plane:** Administrative access and monitoring (**SSH, SNMP, Syslog, REST API**).
* **Controller-Based Networking (SDN — e.g., Cisco Catalyst Center):**
  * Moves the **Control Plane** from individual devices to a centralized SDN controller; switches/routers focus on high-speed Data Plane forwarding.
  * **Northbound API (NBI):** Connects the SDN controller upward to external scripts and applications (typically **REST API**).
  * **Southbound API (SBI):** Connects the SDN controller downward to network devices (**NETCONF, RESTCONF, SSH, OpenFlow**).
* **Cisco SD-Access Layers:**
  * **Underlay:** Physical switches, routers, and cabling providing basic IP reachability (e.g., OSPF/IS-IS).
  * **Overlay:** Logical virtual network built on top of the underlay (e.g., VXLAN tunnels) carrying user traffic and security policies.
  * **Fabric:** The combined Underlay + Overlay managed centrally as a single system.

## 2. REST API & HTTP Basics
* **Stateless:** Every request is independent — the client must send authentication credentials/token in **every** request header.
* **CRUD Mapping:**
  * **`GET`** → Read / retrieve data
  * **`POST`** → Create a new resource
  * **`PUT` / `PATCH`** → Update an existing resource
  * **`DELETE`** → Delete a resource
* **Key HTTP Status Codes:**
  * **`200 OK`** — Request succeeded
  * **`201 Created`** — New resource created (typical for `POST`)
  * **`401 Unauthorized`** — Missing or invalid authentication token
  * **`403 Forbidden`** — Authenticated, but lacks permissions
  * **`404 Not Found`** — Endpoint/resource does not exist
  * **`500 Internal Server Error`** — Server-side failure

## 3. Data Serialization Formats: JSON vs YAML vs XML
| Feature | **JSON** | **YAML** | **XML** |
|---|---|---|---|
| **Syntax** | Braces `{ }`, brackets `[ ]`, quotes `" "`, commas `,` | **Indentation (spaces)** and dashes `-` for lists | Opening/closing tags `<tag>value</tag>` |
| **Comments** | ❌ Not supported | ✅ Supported (`# comment`) | ✅ Supported (`<!-- comment -->`) |
| **Primary Exam Use** | **REST API / RESTCONF** payloads | **Ansible Playbooks** (human-readable) | **NETCONF** (`TCP 830` over SSH) |

```json
{
  "hostname": "SW1",
  "vlans": [10, 20],
  "up": true
}
```

```yaml
# Switch configuration
hostname: SW1
vlans:
  - 10
  - 20
up: true
```

```xml
<switch>
  <hostname>SW1</hostname>
  <vlans>
    <vlan>10</vlan>
    <vlan>20</vlan>
  </vlans>
</switch>
```

## 4. Configuration Management & IaC Tools
| Tool | Agent? | Model | Language / Files | Primary Purpose |
|---|---|---|---|---|
| **Ansible** | **Agentless** | **Push** (over SSH / API) | **YAML** (*Playbooks*) | Network & server configuration management |
| **Puppet** | **Agent** | **Pull** | **Ruby** (*Manifests*) | Configuration management |
| **Chef** | **Agent** | **Pull** | **Ruby** (*Recipes / Cookbooks*) | Configuration management |
| **Terraform** | **Agentless** | **Push** (via API) | **HCL** | **IaC** (*Infrastructure as Code*) — cloud/infra provisioning |

## 5. AI & Machine Learning in Network Operations (CCNA v1.1)
* **Predictive AI:** Analyzes historical and real-time telemetry to detect anomalies, forecast link saturation, or predict hardware/Wi-Fi failures before they happen.
* **Generative AI:** Generates new content from prompts (e.g., Cisco IOS configs, Ansible playbooks, Python scripts, log summaries).
* **Key Exam Risk & Mitigation:** Generative AI can **hallucinate** invalid commands or syntax — always perform **human verification and lab testing** before deploying to production, and never paste sensitive credentials/configs into public models.
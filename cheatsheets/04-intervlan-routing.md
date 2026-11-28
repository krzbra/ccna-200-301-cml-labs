# Inter-VLAN Routing & Layer 3 Fundamentals Cheat Sheet

## 1. Router-on-a-Stick (ROAS)
* Physical interface on router: **`no ip address`**, **`no shutdown`** (if physical interface is down, all subinterfaces go down).
* Subinterfaces: **`encapsulation dot1Q <vlan-id>`** MUST be configured **before** `ip address`.
* Native VLAN subinterface: **`encapsulation dot1Q <native-vlan> native`** (no IP required if native VLAN is unused).
* **Drawback:** Single physical link bottleneck + single point of failure (all inter-VLAN traffic hairpins through one link).

## 2. Multilayer Switch (SVI vs Routed Port)
| Feature | SVI (`interface VlanX`) | Routed Port (`no switchport`) |
|---|---|---|
| **Scope** | Virtual L3 interface for an entire VLAN (broadcast domain) | Dedicated physical L3 interface (acts like a router port) |
| **L2 Behavior** | Tied to VLAN database, STP, and MAC table | No VLAN membership, no STP, no L2 switching |
| **Use Case** | Default gateway for user/server/mgmt VLANs | Point-to-point L3 uplinks to routers, firewalls, or other L3 switches |

### Mandatory Conditions for an SVI to Reach `up / up`
After `no shutdown` on `interface VlanX`, line protocol stays `down` unless **both** L2 conditions are met:
1. VLAN `X` exists in the VLAN database (`show vlan brief`) and is **`active`**.
2. At least **one access port** in VLAN `X` OR **one trunk port** allowing VLAN `X` is **`up/up`** and in **STP Forwarding** state.

## 3. `ip default-gateway` vs `ip route 0.0.0.0 0.0.0.0`
* **`ip default-gateway <ip>`:** Works **ONLY when `ip routing` is disabled** (L2 switch). Used solely for the switch's own management traffic (SSH, ping, SNMP, Syslog) destined for remote subnets.
* **`ip route 0.0.0.0 0.0.0.0 <next-hop>`:** Used when **`ip routing` is enabled** (router or L3 switch). If `ip routing` is active on a switch, `ip default-gateway` is **ignored**.

## 4. Routing Lookup & Packet Walk (Exam Must-Knows)
* **Longest Prefix Match (LPM):** Always wins **before** Administrative Distance (AD) and Metric (e.g., `/24` RIP AD `120` beats `/22` Static AD `1`).
* **Headers across a Router (no NAT):**
  * **Source & Destination IP:** **UNCHANGED** end-to-end (`PC1` → `PC3`).
  * **Source & Destination MAC:** **REWRITTEN at every L3 hop** (`PC1 → R1`: Dst MAC = R1; `R1 → PC3`: Src MAC = R1, Dst MAC = PC3).
  * **TTL:** Decremented by **1** at each router hop.

## 5. DHCP Relay (`ip helper-address`)
* Configured on the **client-facing gateway interface** (e.g., `interface Vlan10` or `Gi0/0.10`).
* Converts client broadcast `DHCPDISCOVER` (`255.255.255.255`) into a **unicast** packet to the DHCP server IP and populates **`giaddr`** with the receiving interface's IP so the server selects the correct address pool.
# IPv4 Access Control Lists (ACLs) Cheat Sheet (CCNA 200-301)

## 1. Standard vs Extended ACLs (Exam Must-Know)
| Feature | Standard IPv4 ACL | Extended IPv4 ACL |
|---|---|---|
| **Number Ranges** | `1–99` and `1300–1999` | `100–199` and `2000–2699` |
| **Filtering Criteria** | **Source IP ONLY** | Source IP, Destination IP, Protocol (`ip`/`tcp`/`udp`/`icmp`), Source/Dest Ports |
| **Best Placement** | **Closest to Destination** (avoids blocking legitimate traffic to other subnets) | **Closest to Source** (drops unwanted traffic before it consumes WAN/LAN bandwidth) |
| **Typical Uses** | VTY access (`access-class`), NAT source matching, route filtering | Granular data-plane filtering between subnets/servers |

## 2. Core Processing Rules & Exam Traps
1. **Top-Down, First-Match:** Router evaluates ACEs sequentially from lowest sequence number to highest and stops at the first match. Putting `permit ip any any` at the top makes all rules below it unreachable.
2. **Implicit Deny (`deny any`):** Every ACL ends with an invisible `deny ip any any`. An ACL with only `deny` statements blocks **100% of traffic** — at least one `permit` statement is required.
3. **Rule of One:** Maximum **1 ACL per interface, per direction (`in`/`out`), per Layer 3 protocol** → max **2 IPv4 ACLs** on one interface (`1 in` + `1 out`).
4. **Router-Generated (Local) Traffic Trap:** An outbound ACL (`ip access-group <name> out`) filters **ONLY transit traffic** passing *through* the router — it does **NOT** filter packets originated locally by the router itself (e.g., `ping`/`telnet` from router CLI).
5. **Interface vs VTY Binding:**
   * Physical / SVI interface: **`ip access-group <name|num> {in | out}`**
   * VTY lines (`line vty 0 4`): **`access-class <name|num> {in | out}`**

## 3. Wildcard Mask Quick Reference
* `0` bit = **must match** | `1` bit = **ignore (don't care)**.
* `host 192.168.10.10` $\equiv$ `192.168.10.10 0.0.0.0`
* `any` $\equiv$ `0.0.0.0 255.255.255.255`
* **Non-contiguous wildcard exam trick:**
  * Odd IPs in `192.168.10.0/24`: `192.168.10.1 0.0.0.254` (last bit fixed to `1`).
  * Even IPs in `192.168.10.0/24`: `192.168.10.0 0.0.0.254` (last bit fixed to `0`).

## 4. Editing & Verification Commands
* Insert rule without deleting ACL: `ip access-list extended HQ-IN` → `15 deny ...`
* Resequence cleanly: `ip access-list resequence HQ-IN 10 10`
* Verify rules & hit counters: `show access-lists` / `show ip access-lists`
* Verify where ACLs are applied: `show ip interface GigabitEthernet0/2 | include access list`
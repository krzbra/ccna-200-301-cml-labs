# Lab 07: Static Routing, Floating Static (AD), Summary, Host & Default Routes

**Date:** 2026-11-29  
**Duration:** 2h 00m (`2.0 h`)  
**CML Nodes:** 3× `IOSv` (`R1`, `R2`, `R3`), 2× `Alpine Linux` (`PC1`, `PC2`)  
**Topology Export:** [`topology.yaml`](./topology.yaml)  
**Device Configs:** [`R1.cfg`](./configs/R1.cfg) | [`R2.cfg`](./configs/R2.cfg) | [`R3.cfg`](./configs/R3.cfg)

---

## Topology & Addressing

```mermaid
graph LR
    PC1[PC1<br>192.168.10.10/24<br>GW: .10.1] ---|Gi0/2| R1((R1<br>Gi0/0: 10.0.12.1/30<br>Gi0/1: 10.0.13.1/30<br>Gi0/2: 192.168.10.1/24))
    R1 ---|Primary Path<br>10.0.12.0/30| R2((R2<br>Gi0/0: 10.0.12.2/30<br>Gi0/1: 10.0.23.1/30))
    R2 ---|Primary Path<br>10.0.23.0/30| R3((R3<br>Gi0/0: 10.0.13.2/30<br>Gi0/1: 10.0.23.2/30<br>Gi0/2: 192.168.30.1/24<br>Lo0-3: 172.16.0-3.1/24<br>Lo100: 8.8.8.8/32))
    R1 -.-|Backup Floating Static AD 5<br>10.0.13.0/30| R3
    R3 ---|Gi0/2| PC2[PC2<br>192.168.30.10/24<br>GW: .30.1]
```

---

## Lab Objectives
- [x] **Warm-up (Route Summarization `/22`, VLSM, `/19`, LPM vs AD):** 4 / 4 (100%)
- [x] **Primary & Floating Static Routes:** Route HQ–Branch traffic via `R1 ↔ R2 ↔ R3` (AD `1`) with backup failover across `R1 ↔ R3` using Floating Static Route (AD `5`)
- [x] **Failover Verification:** Shut down `R1 Gi0/0` and verify automatic installation of `[5/0] via 10.0.13.2` and live path cutover via `traceroute`
- [x] **Route Summarization & Longest Prefix Match (LPM):** Summarize `R3` loopbacks `172.16.0.0/24`–`172.16.3.0/24` into `172.16.0.0/22` via `R2`, then override `172.16.3.1/32` with a `/32` host route directly to `R3`
- [x] **Default Route (`0.0.0.0/0`):** Configure `Gateway of last resort` on `R1` and `R2` to reach simulated Internet destination `8.8.8.8/32` (`R3 Lo100`)

---

## Key Configuration Snippets

### `R1` (Primary, Floating Static, Summary, Host & Default Routes)
```cisco
ip route 0.0.0.0 0.0.0.0 10.0.12.2
ip route 172.16.0.0 255.255.252.0 10.0.12.2
ip route 172.16.3.1 255.255.255.255 10.0.13.2
ip route 192.168.30.0 255.255.255.0 GigabitEthernet0/0 10.0.12.2
ip route 192.168.30.0 255.255.255.0 GigabitEthernet0/1 10.0.13.2 5
```

### `R2` (Transit Static & Default Routes)
```cisco
ip route 0.0.0.0 0.0.0.0 10.0.23.2
ip route 172.16.0.0 255.255.252.0 10.0.23.2
ip route 192.168.10.0 255.255.255.0 10.0.12.1
ip route 192.168.30.0 255.255.255.0 10.0.23.2
```

### `R3` (Return Static & Floating Static Backup)
```cisco
ip route 192.168.10.0 255.255.255.0 GigabitEthernet0/1 10.0.23.1
ip route 192.168.10.0 255.255.255.0 GigabitEthernet0/0 10.0.13.1 5
```

---

## Verification Outputs

### Normal State (`R1# show ip route static`)
```text
Gateway of last resort is 10.0.12.2 to network 0.0.0.0
S*    0.0.0.0/0 [1/0] via 10.0.12.2
      172.16.0.0/16 is variably subnetted, 2 subnets, 2 masks
S        172.16.0.0/22 [1/0] via 10.0.12.2
S        172.16.3.1/32 [1/0] via 10.0.13.2
S     192.168.30.0/24 [1/0] via 10.0.12.2
```

### Failover State After `R1 Gi0/0` `shutdown`
```text
R1# show ip route static
Gateway of last resort is not set
S     192.168.30.0/24 [5/0] via 10.0.13.2

PC1$ traceroute -n 192.168.30.10
 1  192.168.10.1  1.022 ms  0.681 ms  0.767 ms
 2  10.0.13.2     2.556 ms  1.252 ms  1.285 ms
 3  192.168.30.10 1.159 ms  1.178 ms  1.431 ms
```

### LPM (`/32` vs `/22`) & Default Route Verification (`PC1`)
```text
PC1$ traceroute -n 172.16.0.1
 1  192.168.10.1  0.876 ms  0.839 ms  0.687 ms
 2  10.0.12.2     1.398 ms  2.693 ms  1.471 ms
 3  10.0.23.2     2.085 ms  1.984 ms

PC1$ traceroute -n 172.16.3.1
 1  192.168.10.1  0.868 ms  0.843 ms  0.790 ms
 2  10.0.13.2     1.443 ms  1.970 ms

PC1$ ping -c 3 8.8.8.8
3 packets transmitted, 3 packets received, 0% packet loss (avg 1.849 ms)
```
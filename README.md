# Enterprise & Home-Office Network Topology (Cisco Packet Tracer)

A multi-router IPv4 network built in Cisco Packet Tracer featuring VLSM subnetting, single-area OSPF dynamic routing with redundant serial links, centralized DHCP with relay agents (`ip helper-address`), local DNS resolution, HTTP/HTTPS web hosting, and a NAT-enabled home wireless router.

![Network topology](images/topology.png)

## Table of Contents

- [Architecture & Services](#architecture--services)
- [Device Naming](#device-naming)
- [VLSM Subnet Allocation](#vlsm-subnet-allocation)
- [Test Plan & Verification Results](#test-plan--verification-results)
- [Repository Contents](#repository-contents)
- [How to Open the Project](#how-to-open-the-project)

## Architecture & Services

- **Routing protocol:** Single-area OSPF (Area 0, Process 1) interconnecting five routers (R1–R5) across a central Ethernet backbone (Switch4) and redundant point-to-point serial links (R1–R5–R4).
- **IPv4 subnetting (VLSM):** Carved from `221.136.141.0/24` to right-size five client LANs (N1–N5), the core switch backbone, point-to-point serial links, and a home router WAN uplink.
- **DHCP (Server1, `221.136.141.2`):** Centralized DHCP pools (N1–N5) reached across routed subnets via `ip helper-address 221.136.141.2`. Wireless Router0 runs local DHCP (`192.168.1.100–149`) behind NAT (`221.136.141.202`).
- **DNS (Server0, `221.136.141.162`):** Resolves `www.cs.ubbcluj.ro` (A record) to `221.136.141.66`.
- **Web server (Server2, `221.136.141.66`):** Serves a custom `index.html` page over both HTTP and HTTPS (`http://www.cs.ubbcluj.ro` / `https://www.cs.ubbcluj.ro`).

> **Note:** The `221.136.141.0/24` block was chosen for this exercise only. It is not an address range assigned to me; the network is entirely simulated and has no connection to the real Internet.

## Device Naming

The hostnames used in the configs and this document (R1–R5) differ from the default labels shown in Packet Tracer:

| Name in this document | Label in Packet Tracer | Connects to |
|---|---|---|
| R1 | Router0 | Switch8 (N1), Switch4, serial link to R5 |
| R2 | Router2 | Switch6 (N3), Switch4 |
| R3 | Router4 | Switch9 (N2), Switch4 |
| R4 | Router3 | Switch5 (N4), Switch4, serial link to R5 |
| R5 | Router1 | Switch7 (N5), Wireless Router0, serial links to R1 and R4 |

## VLSM Subnet Allocation

| Subnet | Network / CIDR | Subnet Mask | Usable Host Range | Gateway | Connected Devices |
|---|---|---|---|---|---|
| N1 | 221.136.141.0/26 | 255.255.255.192 | .1 – .62 | .1 (R1) | Switch8, Server1 (.2), PC4, PC5 |
| N2 | 221.136.141.64/26 | 255.255.255.192 | .65 – .126 | .65 (R3) | Switch9, Server2 (.66), PC6, PC7 |
| N4 | 221.136.141.128/27 | 255.255.255.224 | .129 – .158 | .129 (R4) | Switch5, Access Point0, PC8, PC9, Laptop0 |
| N3 | 221.136.141.160/28 | 255.255.255.240 | .161 – .174 | .161 (R2) | Switch6, Server0 (.162), PC0, PC1 |
| N5 | 221.136.141.176/29 | 255.255.255.248 | .177 – .182 | .177 (R5) | Switch7, PC2, PC3 |
| Backbone LAN | 221.136.141.184/29 | 255.255.255.248 | .185 – .190 | n/a | Switch4, R1 (.185), R3 (.186), R4 (.187), R2 (.188) |
| Link R4–R5 | 221.136.141.192/30 | 255.255.255.252 | .193 – .194 | n/a | Serial P2P (R4 S0/1/0 ↔ R5 S0/1/0) |
| Link R5–R1 | 221.136.141.196/30 | 255.255.255.252 | .197 – .198 | n/a | Serial P2P (R5 S0/1/1 ↔ R1 S0/1/0) |
| WAN R5–Home | 221.136.141.200/30 | 255.255.255.252 | .201 – .202 | .201 (R5) | R5 Gig0/0/0 ↔ Wireless Router0 Internet |
| Home NAT LAN | 192.168.1.0/24 | 255.255.255.0 | .1 – .254 | .1 | Wireless Router0, PC10, Smartphone0 |

## Test Plan & Verification Results

### 1. DHCP Lease Verification

| Client | Subnet | Assigned IPv4 | Default Gateway | DNS Server | Status |
|---|---|---|---|---|---|
| PC4, PC5 | N1 | 221.136.141.3 – .4 | 221.136.141.1 | 221.136.141.162 | OK |
| PC6, PC7 | N2 | 221.136.141.67 – .68 | 221.136.141.65 | 221.136.141.162 | OK |
| PC0, PC1 | N3 | 221.136.141.163 – .164 | 221.136.141.161 | 221.136.141.162 | OK |
| PC8, PC9, Laptop0 | N4 | 221.136.141.130 – .132 | 221.136.141.129 | 221.136.141.162 | OK |
| PC2, PC3 | N5 | 221.136.141.178 – .179 | 221.136.141.177 | 221.136.141.162 | OK |
| PC10, Smartphone0 | Home NAT | 192.168.1.100 – .101 | 192.168.1.1 | 221.136.141.162 | OK |

### 2. End-to-End Connectivity, DNS & Web Access

| Test Case | Source | Destination | Verification Method | Result |
|---|---|---|---|---|
| Inter-subnet ICMP (crosses R1, backbone, R2) | PC4 (N1) | Server0 (221.136.141.162, N3) | `ping 221.136.141.162` | [fill in after re-running] |
| Inter-subnet ICMP (crosses R1, serial link, R5) | PC4 (N1) | PC2 (N5) | `ping <PC2 address>` | [fill in after re-running] |
| Web page access (wired) | PC4 (N1) | Server2 (`www.cs.ubbcluj.ro`) | Web browser (`http://www.cs.ubbcluj.ro`) | OK (page rendered) |
| Web page access (wired) | PC0 (N3) | Server2 (`www.cs.ubbcluj.ro`) | Web browser (`http://www.cs.ubbcluj.ro`) | OK (page rendered) |
| Web page access (AP Wi-Fi) | Laptop0 (N4) | Server2 (`www.cs.ubbcluj.ro`) | Web browser (`http://www.cs.ubbcluj.ro`) | OK (page rendered) |
| NAT + DNS + web (wireless) | Smartphone0 | Server2 (`www.cs.ubbcluj.ro`) | Web browser (`https://www.cs.ubbcluj.ro`) | OK (page rendered) |
| NAT + DNS + web (wired) | PC10 | Server2 (`www.cs.ubbcluj.ro`) | Web browser (`http://www.cs.ubbcluj.ro`) | OK (page rendered) |

### 3. Redundant Path Failover Test (OSPF)

The topology includes a redundant triangular path between R1 (Router0), R4 (Router3) and R5 (Router1): R5 connects to R1 and to R4 over two serial links (`221.136.141.196/30` and `221.136.141.192/30`), and R1 and R4 are joined through Switch4 (`221.136.141.184/29`).

Both paths from R5 to R3 would normally have the same OSPF cost (a serial link plus an Ethernet hop), so traffic could take either one. To make the baseline path predictable, the link toward R4 is given a higher cost:

```
R5(config)# interface Serial0/1/0
R5(config-if)# ip ospf cost 100
```

| Step | Action | Expected Behavior | Result |
|---|---|---|---|
| 1. Baseline | Run `show ip route ospf` on R5, then `tracert 221.136.141.66` from PC2 (N5) | Traffic routes R5 → R1 (221.136.141.198) → R3 (221.136.141.186) → Server2 | OK |
| 2. Link failure | Run `shutdown` on Serial0/1/1 of R5 (221.136.141.196/30) | OSPF declares the neighbor dead and reconverges via R4 | OK |
| 3. Reroute check | Run `show ip ospf neighbor` and `show ip route ospf` on R5, then `tracert 221.136.141.66` and reload `www.cs.ubbcluj.ro` on PC2 | Traffic reroutes R5 → R4 (221.136.141.193) → R3 (221.136.141.186) → Server2 | OK |
| 4. Restore | Run `no shutdown` on Serial0/1/1 of R5 | OSPF neighbor with R1 returns; traffic goes back to the baseline path | OK |

Screenshots of the command output are in `images/`:

- Before the failure: `images/failover-before.png`
- After the failure: `images/failover-after.png`

#### Simulating the link failure via CLI

On R5 (Router1), disable the direct serial link to R1:

```
enable
configure terminal
interface Serial0/1/1
 shutdown
end
```

To restore the link:

```
enable
configure terminal
interface Serial0/1/1
 no shutdown
end
```

## Repository Contents

```
.
├── README.md
├── network.pkt              # Packet Tracer project file
├── images/
│   ├── topology.png         # Network diagram
│   ├── failover-before.png  # show ip route ospf / tracert before the failure
│   └── failover-after.png   # same commands after the failure
└── configs/
    ├── R1-Router0.txt       # show running-config output
    ├── R2-Router2.txt
    ├── R3-Router4.txt
    ├── R4-Router3.txt
    ├── R5-Router1.txt
    └── switches.txt
```

## How to Open the Project

1. Install Cisco Packet Tracer (version used: `[add your version, e.g. 8.2.2]`). It is free with a Cisco Networking Academy account.
2. Open `network.pkt` and wait about 30 seconds (or use fast forward) until all switch ports turn green and STP has converged.
3. The configs in `configs/` can be read without Packet Tracer.

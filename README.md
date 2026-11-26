# Enterprise & Home-Office Network Topology (Cisco Packet Tracer)

A multi-router IPv4 network built in **Cisco Packet Tracer** featuring VLSM subnetting, single-area **OSPF** dynamic routing with redundant serial links, centralized **DHCP** with relay agents (`ip helper-address`), local **DNS** resolution, **HTTP/HTTPS** web hosting, and a NAT-enabled home wireless router.

---

## Architecture & Services

* **Routing Protocol:** Single-area **OSPF (`Area 0`, Process `1`)** interconnecting five routers (`R1`–`R5`) across a central Ethernet backbone (`Switch4`) and redundant point-to-point serial links (`R1`–`R5`–`R4`).
* **IPv4 Subnetting (VLSM):** Carved from `221.136.141.0/24` to right-size five client LANs (`N1`–`N5`), the core switch backbone, point-to-point serial links, and a home router WAN uplink.
* **DHCP (`Server1` — `221.136.141.2`):** Centralized DHCP pools (`N1`–`N5`) reached across routed subnets via `ip helper-address 221.136.141.2`. `Wireless Router0` runs local DHCP (`192.168.1.100–149`) behind NAT (`221.136.141.202`).
* **DNS (`Server0` — `221.136.141.162`):** Resolves `www.cs.ubbcluj.ro` (`A Record`) to `221.136.141.66`.
* **Web Server (`Server2` — `221.136.141.66`):** Serves the custom `index.html` page over both HTTP and HTTPS (`http://www.cs.ubbcluj.ro` / `https://www.cs.ubbcluj.ro`).

---

## VLSM Subnet Allocation

| Subnet | Network / CIDR | Subnet Mask | Usable Host Range | Gateway | Connected Devices |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **N1** | `221.136.141.0/26` | `255.255.255.192` | `.1` – `.62` | `.1` (`R1`) | `Switch8`, `Server1` (`.2`), `PC4`, `PC5` |
| **N2** | `221.136.141.64/26` | `255.255.255.192` | `.65` – `.126` | `.65` (`R3`) | `Switch9`, `Server2` (`.66`), `PC6`, `PC7` |
| **N4** | `221.136.141.128/27` | `255.255.255.224` | `.129` – `.158` | `.129` (`R4`) | `Switch5`, `Access Point0`, `PC8`, `PC9`, `Laptop0` |
| **N3** | `221.136.141.160/28` | `255.255.255.240` | `.161` – `.174` | `.161` (`R2`) | `Switch6`, `Server0` (`.162`), `PC0`, `PC1` |
| **N5** | `221.136.141.176/29` | `255.255.255.248` | `.177` – `.182` | `.177` (`R5`) | `Switch7`, `PC2`, `PC3` |
| **Backbone LAN** | `221.136.141.184/29` | `255.255.255.248` | `.185` – `.190` | — | `Switch4`, `R1` (`.185`), `R3` (`.186`), `R4` (`.187`), `R2` (`.188`) |
| **Link R4–R5** | `221.136.141.192/30` | `255.255.255.252` | `.193` – `.194` | — | Serial P2P (`R4` `S0/1/0` ↔ `R5` `S0/1/0`) |
| **Link R5–R1** | `221.136.141.196/30` | `255.255.255.252` | `.197` – `.198` | — | Serial P2P (`R5` `S0/1/1` ↔ `R1` `S0/1/0`) |
| **WAN R5–Home** | `221.136.141.200/30` | `255.255.255.252` | `.201` – `.202` | `.201` (`R5`) | `R5` `Gig0/0/0` ↔ `Wireless Router0` `Internet` |
| **Home NAT LAN** | `192.168.1.0/24` | `255.255.255.0` | `.1` – `.254` | `.1` | `Wireless Router0`, `PC10`, `Smartphone0` |

---

## Test Plan & Verification Results

### 1. DHCP Lease Verification

| Client | Subnet | Assigned IPv4 | Default Gateway | DNS Server | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PC4`, `PC5` | `N1` | `221.136.141.3` – `.4` | `221.136.141.1` | `221.136.141.162` | **OK** |
| `PC6`, `PC7` | `N2` | `221.136.141.67` – `.68` | `221.136.141.65` | `221.136.141.162` | **OK** |
| `PC0`, `PC1` | `N3` | `221.136.141.163` – `.164` | `221.136.141.161` | `221.136.141.162` | **OK** |
| `PC8`, `PC9`, `Laptop0` | `N4` | `221.136.141.130` – `.132` | `221.136.141.129` | `221.136.141.162` | **OK** |
| `PC2`, `PC3` | `N5` | `221.136.141.178` – `.179` | `221.136.141.177` | `221.136.141.162` | **OK** |
| `PC10`, `Smartphone0` | Home NAT | `192.168.1.100` – `.101` | `192.168.1.1` | `221.136.141.162` | **OK** |

### 2. End-to-End Connectivity, DNS & Web Access

| Test Case | Source | Destination | Verification Method | Result |
| :--- | :--- | :--- | :--- | :--- |
| Inter-VLAN/Subnet ICMP | `PC4` (`N1`) | `Server1` (`221.136.141.2`) | `ping 221.136.141.2` | **OK** (`0% loss`) |
| Web Page Access (Wired) | `PC4` (`N1`) | `Server2` (`www.cs.ubbcluj.ro`) | Web Browser (`http://www.cs.ubbcluj.ro`) | **OK** (Page rendered) |
| Web Page Access (Wired) | `PC0` (`N3`) | `Server2` (`www.cs.ubbcluj.ro`) | Web Browser (`http://www.cs.ubbcluj.ro`) | **OK** (Page rendered) |
| Web Page Access (AP Wi-Fi) | `Laptop0` (`N4`) | `Server2` (`www.cs.ubbcluj.ro`) | Web Browser (`http://www.cs.ubbcluj.ro`) | **OK** (Page rendered) |
| NAT + DNS + Web (Wireless) | `Smartphone0` | `Server2` (`www.cs.ubbcluj.ro`) | Web Browser (`https://www.cs.ubbcluj.ro`) | **OK** (Page rendered) |
| NAT + DNS + Web (Wired) | `PC10` | `Server2` (`www.cs.ubbcluj.ro`) | Web Browser (`http://www.cs.ubbcluj.ro`) | **OK** (Page rendered) |

### 3. Redundant Path Failover Test (OSPF)

The topology includes a redundant triangular path between **`R1` (`Router0`)**, **`R4` (`Router3`)**, and **`R5` (`Router1`)** via `Switch4` (`221.136.141.184/29`) and two serial links (`221.136.141.192/30` and `221.136.141.196/30`).

| Step | Action | Expected Behavior | Result |
| :--- | :--- | :--- | :--- |
| **1. Baseline** | Run `tracert 221.136.141.66` from `PC2` (`N5`) | Traffic routes `R5` → `R1` (`221.136.141.198`) → `R3` (`221.136.141.186`) → `Server2` | **OK** |
| **2. Link Failure** | Disconnect or `shutdown` `Serial0/1/1` on `R5` (`221.136.141.196/30`) | OSPF detects dead neighbor and reconverges via `R4` (`221.136.141.193`) | **OK** |
| **3. Reroute Check** | Run `tracert 221.136.141.66` and reload `www.cs.ubbcluj.ro` on `PC2` | Traffic reroutes `R5` → `R4` (`221.136.141.193`) → `R3` (`221.136.141.186`) → `Server2` | **OK** |

---

## Optional Demonstrations

### Option A: Simulate Link Failover via CLI

1. On **`R5` (`Router1`)**, disable the direct serial link to `R1`:
   ```ios
   enable
   configure terminal
   interface Serial0/1/1
    shutdown
   end

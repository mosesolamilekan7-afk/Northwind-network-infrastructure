# Northwind Print Co. Secure Segmented Network Infrastructure

## 📌 Project Overview
Design and implementation of a secure, segmented enterprise network infrastructure for Northwind Print Co. using Cisco Packet Tracer. The project addresses business growth and security needs by isolating internal departments, implementing inter-VLAN routing, centralizing network services, and applying access control policies to restrict unauthorized guest access.

---

## 📐 Network Architecture & Subnetting (VLSM)
The `192.168.0.0/16` network was subnetted using Variable Length Subnet Masking (VLSM) to optimize address allocation based on host requirements:

| VLAN | Name | Purpose | Subnet Mask | Gateway IP | Usable IP / DHCP Range |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | Staff | General office devices (~20 hosts) | `255.255.255.224` (/27) | `192.168.0.30` | `192.168.0.1 - 192.168.0.29` |
| **VLAN 20** | Admin & Printer | Admin devices & shared printer (~8 hosts) | `255.255.255.240` (/28) | `192.168.0.46` | `192.168.0.33 - 192.168.0.45` |
| **VLAN 30** | Guest | Visitors & contractors (~6 hosts) | `255.255.255.248` (/29) | `192.168.0.54` | `192.168.0.49 - 192.168.0.53` |
| **VLAN 40** | Server | Centralized services & infrastructure | `255.255.255.252` (/30) | `192.168.0.58` | `192.168.0.57` (Static) |

---

## 🛠️ Key Technical Implementation

* 🔀 **Inter-VLAN Routing:** Configured a Router-on-a-Stick setup utilizing 802.1Q encapsulation over subinterfaces (`G0/0.10` through `G0/0.40`) to route traffic across segments.
* 🖥️ **Centralized DHCP:** Deployed a dedicated DHCP server on VLAN 40 using `ip helper-address` forwarding on subinterfaces, separating core network management services from routing tasks.
* 🛡️ **Traffic Control (Extended ACL):** Applied an inbound extended access list (`block_guest`) on the Guest interface to block guest devices from reaching internal Staff, Admin, and Server segments while permitting outbound internet traffic.

### ⚙️ Extended ACL Configuration:

```text
ip access-list extended block_guest
 deny ip 0.0.0.0 255.255.255.248 0.0.0.0 255.255.255.224
 deny ip 0.0.0.0 255.255.255.248 0.0.0.0 255.255.255.240
 deny ip 0.0.0.0 255.255.255.248 0.0.0.2 255.255.255.240
 permit ip 0.0.0.0 255.255.255.248 any

```
## 🧪 Security Policy Verification Matrix

Connectivity was tested using `ping` and `tracert` to verify compliance with security requirements:

| Source Device | Destination Device & IP | Action / Expected Result | Test Outcome | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Guest (PC5)** | Shared Printer (`192.168.0.34`) | BLOCKED by ACL | 100% Packet Loss / Timed Out | **PASS** |
| **Guest (PC5)** | Staff (`192.168.0.1`) | BLOCKED by ACL | 100% Packet Loss / Timed Out | **PASS** |
| **Guest (PC5)** | Admin (`192.168.0.36`) | BLOCKED by ACL | 100% Packet Loss / Timed Out | **PASS** |
| **Guest (PC5)** | Internet (`0.0.0.0`) | PERMITTED | 0% Packet Loss / 4/4 Replies | **PASS** |
| **Admin (PC6)** | Shared Printer (`192.168.0.34`) | PERMITTED | 0% Packet Loss / 4/4 Replies | **PASS** |
| **Staff (PC2)** | Admin (`192.168.0.36`) | PERMITTED | 0% Packet Loss / 4/4 Replies | **PASS** |

💡 Key Design Decisions & Scalability
---
📡 Server-Based DHCP vs. Router DHCP: Chosen to maintain centralized IP scope administration and scale efficiently as additional VLANs or subnets are added.

🎯 Extended ACL vs. Standard ACL: Selected to filter traffic at the ingress point closer to the source, reducing unneeded traffic traversing the core router interface.

🚀 Future Enterprise Scaling (~200 Users): As host density increases, inter-VLAN routing will be migrated from Router-on-a-Stick to a Layer 3 Switch (Multilayer Switching) to eliminate single-link subinterface bottlenecks and ensure wire-speed routing performance.

📁 Repository Files
📄 SEGMENTED LAB1.pkt — Cisco Packet Tracer lab environment and topology simulation.

📄 SEGMENTED-LAB.docx — Complete technical documentation and lab breakdown.

📄 Northwind Print Co.pptx — Presentation deck outlining problem statements, VLSM tables, and verification matrices.

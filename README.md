# Enterprise Network Segmentation & Security Lab (EVE-NG)

A corporate network design and implementation lab built in **EVE-NG** using Cisco IOS. The project demonstrates **VLSM subnetting**, **Router-on-a-Stick** inter-VLAN routing, **DHCP** service provisioning, **SNAT (PAT) / DNAT** translation, and **Extended ACL** traffic isolation between corporate departments.

![Network Topology](topology/topology.png)

## Architecture Overview

The network isolates three functional segments behind an edge router (`RT1-EDGE`) and an access/distribution switch (`SW1-HQ`):
* **VLAN 10 (Marketing):** User workstations receiving dynamic IP addresses via DHCP. Isolated from HR.
* **VLAN 20 (HR):** User workstations receiving dynamic IP addresses via DHCP. Isolated from Marketing.
* **VLAN 30 (Servers):** Internal server segment hosting a web server with a static IP address, accessible from both internal departments and external clients via port forwarding.

## IP Addressing & VLSM Plan

| Segment | VLAN ID | Network / Prefix | Subnet Mask | Default Gateway (`RT1-EDGE`) | Host Assignment |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Marketing** | `10` | `192.168.60.0/26` | `255.255.255.192` | `192.168.60.1` (`e0/0.10`) | DHCP Pool (`192.168.60.2` – `.62`) |
| **HR** | `20` | `192.168.60.64/26` | `255.255.255.192` | `192.168.60.65` (`e0/0.20`) | DHCP Pool (`192.168.60.66` – `.126`) |
| **Servers** | `30` | `192.168.60.128/27` | `255.255.255.224` | `192.168.60.129` (`e0/0.30`) | Static IP (`192.168.60.130`) |
| **WAN (ISP)** | — | `203.0.113.0/29` | `255.255.255.248` | `203.0.113.1` (ISP Next-Hop) | Static WAN IP (`203.0.113.5` on `e0/1`) |

## Switch Port Allocation (`SW1-HQ`)

| Interface | Mode | Allowed / Assigned VLAN | Connected Device |
| :--- | :--- | :--- | :--- |
| `Ethernet0/0` | Trunk (`802.1Q`) | `10, 20, 30` | `RT1-EDGE` (`Ethernet0/0`) |
| `Ethernet0/1` | Access | `10` | Marketing Workstation |
| `Ethernet0/2` | Access | `20` | HR Workstation |
| `Ethernet0/3` | Access | `30` | Web Server (`Servers`) |

## Implemented Security & Routing Features

1. **Inter-VLAN Routing (Router-on-a-Stick):** Configured `802.1Q` subinterfaces (`e0/0.10`, `e0/0.20`, `e0/0.30`) on `RT1-EDGE` with a default static route (`0.0.0.0/0`) pointing to the ISP gateway (`203.0.113.1`).
2. **DHCP Services:** Deployed on-router DHCP pools for VLAN 10 and VLAN 20 with gateway IP exclusions and DNS (`8.8.8.8`) provisioning.
3. **NAT & Port Forwarding:**
   * **SNAT (PAT):** Configured dynamic overload translation (`ip nat inside source list 1 interface Ethernet0/1 overload`) to provide internet access for all internal subnets.
   * **DNAT (Static Port Forwarding):** Mapped external TCP port `80` (`203.0.113.5:80`) to the internal web server (`192.168.60.130:80`).
4. **Departmental Traffic Isolation (Extended ACLs):** Applied inbound extended ACLs (`BLOCK_VLAN20` on `e0/0.10` and `BLOCK_VLAN10` on `e0/0.20`) to block direct inter-departmental traffic while preserving access to the server segment and external internet.

## Verification & Testing

* **Inter-VLAN Isolation:** ICMP requests between Marketing (`192.168.60.2`) and HR (`192.168.60.66`) are blocked by `RT1-EDGE` (`ICMP Communication administratively prohibited`), while access to the server segment (`192.168.60.130`) remains operational.
* **NAT Translations:** Confirmed active dynamic TCP translation entries in `show ip nat translations` upon external connection attempts to `203.0.113.5:80` from the ISP node.
* **External Connectivity:** Verified outbound internet reachability (`ping 8.8.8.8`) from DHCP clients in both user VLANs.

## Repository Contents

## Repository Contents

* [`configs/RT1-EDGE.txt`](configs/RT1-EDGE.txt) — Full Cisco IOS running configuration for the edge router.
* [`configs/SW1-HQ.txt`](configs/SW1-HQ.txt) — Full Cisco IOS running configuration for the access switch.
* [`topology/topology.drawio`](topology/topology.drawio) — Editable logical network diagram.
* [`topology/topology.png`](topology/topology.png) — High-resolution network topology diagram.
* [`screenshots/`](screenshots/) — Verification outputs for ACL isolation, DNAT translations, and outbound connectivity.


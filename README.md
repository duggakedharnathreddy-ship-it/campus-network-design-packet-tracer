# Campus Network Design using Cisco Packet Tracer

A multi-department campus network architecture designed for Cisco Packet Tracer, implementing **VLAN segmentation**, **inter-VLAN routing**, **DHCP**, **static routing**, and **OSPF**, along with connectivity verification procedures using `ping` and `traceroute`.

> **Note:** This repository provides the complete Cisco IOS device configurations, IP addressing plan, topology diagram, and verification checklist. To save a native `.pkt` simulation file, build the topology in Cisco Packet Tracer using the diagram below and paste the configs from `configs/` into each device's CLI.

## Objectives

- Segment campus departments into isolated broadcast domains using IEEE 802.1Q VLANs.
- Automate IP address assignment for end-user subnets via router-based DHCP pools.
- Provide inter-VLAN routing and WAN/branch connectivity using **static routing** and **OSPF (Area 0)**.
- Document the addressing scheme and validate end-to-end reachability with `ping` and `traceroute`.

## Network Topology

```mermaid
flowchart TB
    ISP["ISP Router (Simulated WAN)<br/>203.0.113.1/30"]
    R1["Core Router (R1)<br/>OSPF Router-ID: 1.1.1.1<br/>DHCP + Inter-VLAN Routing"]
    R2["Branch Router (R2)<br/>OSPF Router-ID: 2.2.2.2<br/>Remote Building"]
    SW1["Distribution Switch (SW1)<br/>VLANs 10, 20, 30, 40, 50, 99"]
    SW2["Access Switch (SW2)<br/>ECE & Lab Wing"]

    V10["VLAN 10: Admin<br/>192.168.10.0/24"]
    V20["VLAN 20: ECE Dept<br/>192.168.20.0/24"]
    V30["VLAN 30: CSE Dept<br/>192.168.30.0/24"]
    V40["VLAN 40: Computer Labs<br/>192.168.40.0/24"]
    V50["VLAN 50: Servers (Static)<br/>192.168.50.0/24"]
    BR["Branch LAN<br/>192.168.60.0/24"]

    ISP <-->|"Serial/Eth 203.0.113.0/30<br/>Static Default Route"| R1
    R1 <-->|"10.0.12.0/30<br/>OSPF Area 0"| R2
    R1 <-->|"802.1Q Trunk (G0/1)"| SW1
    SW1 <-->|"802.1Q Trunk (G0/2)"| SW2
    SW1 --- V10
    SW1 --- V30
    SW1 --- V50
    SW2 --- V20
    SW2 --- V40
    R2 --- BR
```

## VLAN & Subnet Summary

| VLAN ID | Name | Subnet | Default Gateway | DHCP Pool | Notes |
| --- | --- | --- | --- | --- | --- |
| 10 | ADMIN | `192.168.10.0/24` | `192.168.10.1` | Yes (`.11–.254`) | Admin & office PCs |
| 20 | ECE | `192.168.20.0/24` | `192.168.20.1` | Yes (`.11–.254`) | Electronics & Comm. dept |
| 30 | CSE | `192.168.30.0/24` | `192.168.30.1` | Yes (`.11–.254`) | Computer Science dept |
| 40 | LABS | `192.168.40.0/24` | `192.168.40.1` | Yes (`.11–.254`) | Student lab workstations |
| 50 | SERVERS | `192.168.50.0/24` | `192.168.50.1` | No (Static) | DNS, Web, File servers |
| 99 | MGMT | `192.168.99.0/24` | `192.168.99.1` | No (Static) | Switch management SVIs |

Full subnetting and interface mapping is documented in [`docs/ip-addressing-plan.md`](docs/ip-addressing-plan.md).

## Repository Structure

```text
campus-network-design-packet-tracer/
├── configs/
│   ├── core-router-r1.cfg          # Inter-VLAN subinterfaces, DHCP, static default route, OSPF
│   ├── branch-router-r2.cfg        # Branch LAN, DHCP pool, OSPF Area 0, backup static route
│   ├── distribution-switch-sw1.cfg # VLAN DB, 802.1Q trunks, Admin/CSE/Server access ports
│   └── access-switch-sw2.cfg       # VLAN DB, uplink trunk, ECE/Labs access ports
├── docs/
│   ├── ip-addressing-plan.md       # Complete VLAN, subnet, and point-to-point IP table
│   └── verification-checklist.md   # ping, traceroute, OSPF, DHCP & VLAN verification guide
├── .gitignore
└── README.md
```

## How to Build in Cisco Packet Tracer

1. Place **2 routers** (e.g., Cisco 2911 or 1941 for `R1`, `R2`), **1 ISP router**, and **2 Catalyst 2960 switches** (`SW1`, `SW2`).
2. Cable interfaces according to [`docs/ip-addressing-plan.md`](docs/ip-addressing-plan.md).
3. Add PCs to each department access port set to **DHCP**, and static-IP servers on `VLAN 50`.
4. Paste each file from `configs/` into the matching device's privileged/global config CLI (`enable` → `configure terminal`).
5. Save startup configs with `copy running-config startup-config`.
6. Follow [`docs/verification-checklist.md`](docs/verification-checklist.md) to verify VLANs, DHCP leases, OSPF adjacencies, and end-to-end `ping` / `traceroute`.

## Author

**D. Kedharnath Reddy** — B.Tech ECE, Saveetha Institute of Medical and Technical Sciences, Chennai
- GitHub: [@duggakedharnathreddy-ship-it](https://github.com/duggakedharnathreddy-ship-it)
- LinkedIn: [kedarnadh-reddy-3b8ba0254](https://www.linkedin.com/in/kedarnadh-reddy-3b8ba0254)

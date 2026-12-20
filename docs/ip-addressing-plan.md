# IP Addressing Plan

## 1. Department & Service Subnets

| VLAN | Department / Role | Network Address | Subnet Mask | Prefix | Default Gateway | Usable Host Range | Assignment |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 10 | Admin | `192.168.10.0` | `255.255.255.0` | `/24` | `192.168.10.1` | `.11 – .254` | DHCP (`ADMIN_POOL`) |
| 20 | ECE Department | `192.168.20.0` | `255.255.255.0` | `/24` | `192.168.20.1` | `.11 – .254` | DHCP (`ECE_POOL`) |
| 30 | CSE Department | `192.168.30.0` | `255.255.255.0` | `/24` | `192.168.30.1` | `.11 – .254` | DHCP (`CSE_POOL`) |
| 40 | Computer Labs | `192.168.40.0` | `255.255.255.0` | `/24` | `192.168.40.1` | `.11 – .254` | DHCP (`LABS_POOL`) |
| 50 | Servers | `192.168.50.0` | `255.255.255.0` | `/24` | `192.168.50.1` | `.10 – .50` | Static |
| 60 | Branch LAN (R2) | `192.168.60.0` | `255.255.255.0` | `/24` | `192.168.60.1` | `.11 – .254` | DHCP (`BRANCH_POOL`) |
| 99 | Management | `192.168.99.0` | `255.255.255.0` | `/24` | `192.168.99.1` | `.2 – .10` | Static |

## 2. Static Server Addresses (VLAN 50)

| Server | IP Address | Subnet Mask | Default Gateway | Service |
| --- | --- | --- | --- | --- |
| DNS Server | `192.168.50.10` | `255.255.255.0` | `192.168.50.1` | DNS resolution |
| Web Server | `192.168.50.20` | `255.255.255.0` | `192.168.50.1` | Internal campus portal |
| File Server | `192.168.50.30` | `255.255.255.0` | `192.168.50.1` | Shared department files |

## 3. Point-to-Point & Management Interfaces

| Link / Device | Interface | IP Address | Mask | Neighbor |
| --- | --- | --- | --- | --- |
| R1 → ISP | `G0/0` | `203.0.113.2` | `255.255.255.252` | ISP (`203.0.113.1`) |
| R1 → R2 | `G0/2` | `10.0.12.1` | `255.255.255.252` | R2 (`10.0.12.2`) |
| R2 → R1 | `G0/1` | `10.0.12.2` | `255.255.255.252` | R1 (`10.0.12.1`) |
| SW1 | `Vlan99` | `192.168.99.2` | `255.255.255.0` | GW `192.168.99.1` |
| SW2 | `Vlan99` | `192.168.99.3` | `255.255.255.0` | GW `192.168.99.1` |

## 4. Cabling Guide

- `R1 G0/1` ↔ `SW1 G0/1` (Straight-through, 802.1Q trunk)
- `SW1 G0/2` ↔ `SW2 G0/1` (Crossover / auto-MDIX, 802.1Q trunk)
- `R1 G0/2` ↔ `R2 G0/1` (Crossover / auto-MDIX, routed link)
- `R1 G0/0` ↔ `ISP G0/0` (Crossover / auto-MDIX, simulated WAN)

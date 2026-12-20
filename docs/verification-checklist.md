# Verification Checklist

Run these checks after applying all configurations in Cisco Packet Tracer.

## 1. Switch VLAN & Trunk Verification (`SW1`, `SW2`)

```text
show vlan brief
show interfaces trunk
show spanning-tree summary
```

**Expected:**
- All assigned access ports appear under VLANs `10`, `20`, `30`, `40`, and `50`.
- Trunks (`SW1 G0/1`, `SW1 G0/2`, `SW2 G0/1`) report `mode: on`, `encapsulation: 802.1q`, `status: trunking`, and native VLAN `99`.

## 2. DHCP Verification (`R1`, `R2`, and End Hosts)

```text
show ip dhcp binding
show ip dhcp pool
```

**Expected:**
- PCs on VLANs `10`, `20`, `30`, `40`, and Branch LAN (`192.168.60.0/24`) automatically receive IPs starting at `.11` with DNS `192.168.50.10`.

## 3. Routing & OSPF Verification (`R1`, `R2`)

```text
show ip interface brief
show ip ospf neighbor
show ip route
```

**Expected:**
- `R1` and `R2` reach `FULL` OSPF neighbor state over `10.0.12.0/30`.
- `R1` learns `192.168.60.0/24` via `O` (OSPF) and has a static default route `S* 0.0.0.0/0 via 203.0.113.1`.
- `R2` learns `192.168.10.0/24`–`192.168.50.0/24`, `192.168.99.0/24`, and `O*E2 0.0.0.0/0` from `R1`.

## 4. Connectivity Verification (`ping` & `traceroute`)

Run from an Admin PC (`VLAN 10`) or ECE PC (`VLAN 20`):

| Test | Command | Expected Path / Result |
| --- | --- | --- |
| Local gateway | `ping 192.168.10.1` | 4/4 replies |
| Inter-VLAN routing | `ping 192.168.20.11` | 4/4 replies (after initial ARP) |
| Server reachability | `ping 192.168.50.10` | 4/4 replies |
| Branch LAN via OSPF | `ping 192.168.60.11` | 4/4 replies |
| WAN next hop | `ping 203.0.113.1` | 4/4 replies |
| Path trace to Branch | `tracert 192.168.60.11` | `192.168.10.1` → `10.0.12.2` → `192.168.60.11` |
| Switch management | `ping 192.168.99.2` / `.3` | 4/4 replies |

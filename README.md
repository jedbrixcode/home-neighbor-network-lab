# Home & Neighbor Network Infrastructure Lab

A Cisco Packet Tracer project demonstrating a routed multi-network environment with VLAN segmentation, router-on-a-stick, DHCP, NAT overload (PAT), and static routing through an ISP router.

## Project Overview

This lab simulates two separate customer networks connected through a shared ISP router:

- **R-HOME** — a segmented home network with three VLANs: WORK, SERVER, and HOME.
- **R-NEIGHBOR** — a separate network containing two small LAN segments.
- **ISP** — provides WAN addressing to both customer routers and routes traffic toward the Neighbor LAN subnets.

The project focuses on configuring and verifying connectivity between VLANs and separate routed networks.

## Network Topology

![Full network topology](Screenshots/topology-overview.png)

The topology uses three routers:

- **R-HOME:** Cisco 2911
- **ISP:** Cisco router acting as the service-provider network
- **R-NEIGHBOR:** Cisco 2911

R-HOME uses 802.1Q trunking and router-on-a-stick to route between its three VLANs. R-NEIGHBOR serves two separate `/30` LANs. Both customer routers receive their WAN addresses through DHCP from the ISP.

## Network Features

- VLAN segmentation:
  - VLAN 10 — WORK
  - VLAN 20 — SERVER
  - VLAN 30 — HOME
- IEEE 802.1Q trunking
- Router-on-a-stick configuration
- Inter-VLAN routing
- DHCP services for R-HOME VLANs
- DHCP services for both R-NEIGHBOR LANs
- ISP-provided DHCP addressing for customer-router WAN interfaces
- NAT overload (PAT) on both customer routers
- ISP static routes to the Neighbor LAN subnets
- ICMP ping tests for connectivity verification

## IP Addressing Plan

### R-HOME VLANs

| VLAN | Name | Network | Default Gateway |
|---:|---|---|---|
| 10 | WORK | `192.168.10.0/24` | `192.168.10.1` |
| 20 | SERVER | `192.168.20.0/24` | `192.168.20.1` |
| 30 | HOME | `192.168.30.0/24` | `192.168.30.1` |

### WAN Links

| Link | Network | ISP Address | Customer Router Address |
|---|---|---|---|
| ISP–R-HOME | `203.0.113.0/30` | `203.0.113.1` | R-HOME: `203.0.113.2` |
| ISP–R-NEIGHBOR | `203.0.113.4/30` | `203.0.113.5` | R-NEIGHBOR: `203.0.113.6` |

### R-NEIGHBOR LANs

| LAN | Network | Default Gateway | Endpoint |
|---|---|---|---|
| Neighbor LAN 1 | `192.168.40.8/30` | `192.168.40.9` | PC-NEIGHBOR2: `192.168.40.10` |
| Neighbor LAN 2 | `192.168.40.12/30` | `192.168.40.13` | PC-NEIGHBOR1: `192.168.40.14` |

### Endpoint Address Inventory

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC-WORK1 | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| PC-WORK2 | `192.168.10.11` | `255.255.255.0` | `192.168.10.1` |
| SERVER0 | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` |
| GamingPC1 | `192.168.30.10` | `255.255.255.0` | `192.168.30.1` |
| Laptop1 | `192.168.30.11` | `255.255.255.0` | `192.168.30.1` |
| HOME endpoint used in ping test | `192.168.30.12` | `255.255.255.0` | `192.168.30.1` |
| Phone3 | `192.168.30.13` | `255.255.255.0` | `192.168.30.1` |
| PC-NEIGHBOR2 | `192.168.40.10` | `255.255.255.252` | `192.168.40.9` |
| PC-NEIGHBOR1 | `192.168.40.14` | `255.255.255.252` | `192.168.40.13` |

The `.12` HOME endpoint is included because it was confirmed and used successfully in the final connectivity test.

## Configuration Summary

### R-HOME

- Cisco 2911 router.
- `GigabitEthernet0/0` is used for router-on-a-stick.
- Subinterfaces:
  - `GigabitEthernet0/0.10` — `192.168.10.1/24`
  - `GigabitEthernet0/0.20` — `192.168.20.1/24`
  - `GigabitEthernet0/0.30` — `192.168.30.1/24`
- DHCP pools provide addresses for WORK, SERVER, and HOME.
- The WAN interface `GigabitEthernet0/1` receives its IP address from the ISP through DHCP.
- NAT overload (PAT) is configured for outbound traffic.

### ISP Router

- `GigabitEthernet0/1` connects to R-HOME using `203.0.113.0/30`.
- `GigabitEthernet0/2` connects to R-NEIGHBOR using `203.0.113.4/30`.
- DHCP pools provide WAN addressing to the customer routers.
- Static routes direct traffic for the Neighbor LANs to R-NEIGHBOR at `203.0.113.6`:
  - `192.168.40.8/30`
  - `192.168.40.12/30`

### R-NEIGHBOR

- Cisco 2911 router.
- `GigabitEthernet0/0` receives its WAN address from the ISP through DHCP.
- `GigabitEthernet0/1` provides the Neighbor LAN 1 gateway: `192.168.40.9/30`.
- `GigabitEthernet0/2` provides the Neighbor LAN 2 gateway: `192.168.40.13/30`.
- Separate DHCP pools provide addresses to the two Neighbor LANs.
- NAT overload (PAT) is configured on the WAN interface.

## Problems Encountered and Solutions

### 1. DHCP Failure — Clients Receiving APIPA Addresses

**Symptom:** Some clients received `169.254.x.x` APIPA addresses instead of valid addresses from their DHCP pools.

**Troubleshooting:** The DHCP path was checked from the client through the switch, VLAN and trunk configuration, router subinterface, and DHCP pool. The `debug ip packet` command was used, and the DHCP request was observed reaching `GigabitEthernet0/0.10`. This indicated that the request was reaching the router.

**Solution:** The DHCP pool configuration on the router was recreated.

**Result:** DHCP address assignment subsequently worked, and clients received addresses from their intended subnets.

### 2. Inter-Network Routing Failure — Missing ISP Static Routes

**Symptom:** PC-WORK could not reach endpoints in the Neighbor network. The ping response showed `Destination host unreachable` from `203.0.113.1`.

**Diagnosis:** The ISP router did not have routes for the two Neighbor LAN subnets.

**Solution:** Static routes were added to the ISP router, using R-NEIGHBOR's WAN address (`203.0.113.6`) as the next hop:

```text
ip route 192.168.40.8 255.255.255.252 203.0.113.6
ip route 192.168.40.12 255.255.255.252 203.0.113.6
```

**Result:** PC-WORK1 successfully reached endpoints in both Neighbor LANs, with 0% packet loss in the recorded tests.

## Connectivity Verification

### PC-WORK1 End-to-End Tests

Source device: `PC-WORK1`  
Source address: `192.168.10.10/24`  
Default gateway: `192.168.10.1`

| Destination | Test Purpose | Result |
|---|---|---|
| `192.168.10.1` | R-HOME WORK VLAN gateway | 4/4 replies — 0% loss |
| `192.168.30.12` | HOME network endpoint | 4/4 replies — 0% loss |
| `192.168.40.10` | Neighbor LAN 1 endpoint | 4/4 replies — 0% loss |
| `192.168.40.14` | Neighbor LAN 2 endpoint | 4/4 replies — 0% loss |

### Additional Tests

| Source | Destination | Result |
|---|---|---|
| R-HOME | ISP `203.0.113.1` | 5/5 replies — 0% loss |
| R-NEIGHBOR | ISP `203.0.113.5` | 5/5 replies — 0% loss |
| PC-NEIGHBOR1 (`192.168.40.14`) | Gateway `192.168.40.9` | 4/4 replies — 0% loss |
| PC-NEIGHBOR2 (`192.168.40.10`) | Gateway `192.168.40.13` | 4/4 replies — 0% loss |
| PC-WORK2 | SERVER0 (`192.168.20.10`) | Repeat test confirmed successful by project owner |

The recorded PC-WORK1 tests confirm reachability to its local gateway, a device in the HOME VLAN, and endpoints in both Neighbor LANs.

![Ping test results](Screenshots/ping-tests.png)

## Screenshots and Configuration Evidence

### Overall Topology

![Topology overview](Screenshots/topology-overview.png)

### Router Interfaces

![Router interface configuration](Screenshots/router-interface.png)

### VLAN Configuration

![VLAN configuration](Screenshots/vlan-configuration.png)

### R-HOME DHCP Operation

![Home network DHCP operation](Screenshots/dhcp-working-home.png)

### R-NEIGHBOR DHCP Operation

![Neighbor network DHCP operation](Screenshots/dhcp-working-neighbor.png)

### Connectivity Tests

![Ping test evidence](Screenshots/ping-tests.png)

## Project Files

| File | Description |
|---|---|
| [`Packet-Tracer/home_network_proj.pkt`](Packet-Tracer/home_network_proj.pkt) | Editable Cisco Packet Tracer network simulation |
| [`Screenshots/topology-overview.png`](Screenshots/topology-overview.png) | Complete network topology |
| [`Screenshots/router-interface.png`](Screenshots/router-interface.png) | Router interface configuration evidence |
| [`Screenshots/vlan-configuration.png`](Screenshots/vlan-configuration.png) | VLAN configuration evidence |
| [`Screenshots/dhcp-working-home.png`](Screenshots/dhcp-working-home.png) | DHCP operation in the HOME network |
| [`Screenshots/dhcp-working-neighbor.png`](Screenshots/dhcp-working-neighbor.png) | DHCP operation in the Neighbor network |
| [`Screenshots/ping-tests.png`](Screenshots/ping-tests.png) | Connectivity test evidence |
| [`Documentation/ip-addressing-table.md`](Documentation/ip-addressing-table.md) | Detailed IP addressing table |
| [`Documentation/configuration-notes.md`](Documentation/configuration-notes.md) | Router configuration summary |
| [`Documentation/ping-test-results.md`](Documentation/ping-test-results.md) | Detailed connectivity test results |

## Repository Structure

```text
home-neighbor-network-lab/
├── README.md
├── Packet-Tracer/
│   └── home_network_proj.pkt
├── Screenshots/
│   ├── dhcp-working-home.png
│   ├── dhcp-working-neighbor.png
│   ├── ping-tests.png
│   ├── router-interface.png
│   ├── topology-overview.png
│   └── vlan-configuration.png
└── Documentation/
    ├── ip-addressing-table.md
    ├── configuration-notes.md
    └── ping-test-results.md
```

## Scope and Notes

This is a simulated networking lab built in Cisco Packet Tracer. The `203.0.113.0/24` address block is reserved for documentation and examples, and is used here as a simulated WAN addressing range. This project demonstrates configuration and testing in a lab environment; it does not represent a production ISP deployment.

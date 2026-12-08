# IP Addressing Table

## R-HOME networks

| VLAN | Name | Network | Gateway |
|---:|---|---|---|
| 10 | WORK | `192.168.10.0/24` | `192.168.10.1` |
| 20 | SERVER | `192.168.20.0/24` | `192.168.20.1` |
| 30 | HOME | `192.168.30.0/24` | `192.168.30.1` |

## WAN links

| Link | Network | ISP interface | Customer-router address |
|---|---|---|---|
| ISP–R-HOME | `203.0.113.0/30` | `203.0.113.1` | R-HOME: `203.0.113.2` |
| ISP–R-NEIGHBOR | `203.0.113.4/30` | `203.0.113.5` | R-NEIGHBOR: `203.0.113.6` |

## R-NEIGHBOR LANs

| LAN | Network | Gateway | Endpoint |
|---|---|---|---|
| Neighbor LAN 1 | `192.168.40.8/30` | `192.168.40.9` | PC-NEIGHBOR2: `192.168.40.10` |
| Neighbor LAN 2 | `192.168.40.12/30` | `192.168.40.13` | PC-NEIGHBOR1: `192.168.40.14` |

## Endpoint inventory

| Device | IPv4 address | Mask | Default gateway |
|---|---|---|---|
| PC-WORK1 | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| PC-WORK2 | `192.168.10.11` | `255.255.255.0` | `192.168.10.1` |
| SERVER0 | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` |
| GamingPC1 | `192.168.30.10` | `255.255.255.0` | `192.168.30.1` |
| Laptop1 | `192.168.30.11` | `255.255.255.0` | `192.168.30.1` |
| HOME Phone3 | `192.168.30.13` | `255.255.255.0` | `192.168.30.1` |
| HOME endpoint tested | `192.168.30.12` | `255.255.255.0` | `192.168.30.1` |
| PC-NEIGHBOR2 | `192.168.40.10` | `255.255.255.252` | `192.168.40.9` |
| PC-NEIGHBOR1 | `192.168.40.14` | `255.255.255.252` | `192.168.40.13` |

Note: The `.12` HOME endpoint was confirmed by the project owner after the initial endpoint inventory was provided.

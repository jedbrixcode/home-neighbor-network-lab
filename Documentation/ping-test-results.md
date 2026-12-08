# Ping Test Results

## 1. PC-WORK1 connectivity verification

Source device: `PC-WORK1`  
Source IPv4 address: `192.168.10.10/24`  
Default gateway: `192.168.10.1`

| Destination | Purpose | Result |
|---|---|---|
| `192.168.10.1` | R-HOME WORK VLAN gateway | 4/4 replies, 0% loss |
| `192.168.30.12` | HOME network endpoint | 4/4 replies, 0% loss |
| `192.168.40.10` | Neighbor LAN 1 endpoint (PC-NEIGHBOR2) | 4/4 replies, 0% loss |
| `192.168.40.14` | Neighbor LAN 2 endpoint (PC-NEIGHBOR1) | 4/4 replies, 0% loss |

**Result:** PC-WORK1 successfully reached its local gateway, a device in the HOME subnet, and endpoints in both Neighbor LAN subnets.

## 2. Server reachability

Source device: `PC-WORK2`  
Destination: `SERVER0` (`192.168.20.10`)

The initial recorded test had one timeout followed by three replies (25% packet loss). The project owner subsequently repeated the test and confirmed that the repeat test completed cleanly. The project screenshot evidence is included in `Screenshots/ping-tests.png`.

## 3. Customer-router WAN reachability

| Source | Destination | Result |
|---|---|---|
| R-HOME | ISP `203.0.113.1` | 5/5 replies, 100% success |
| R-NEIGHBOR | ISP `203.0.113.5` | 5/5 replies, 100% success |

## 4. Neighbor gateway checks

| Source | Destination | Result |
|---|---|---|
| PC-NEIGHBOR1 (`192.168.40.14`) | Gateway `192.168.40.9` | 4/4 replies, 0% loss |
| PC-NEIGHBOR2 (`192.168.40.10`) | Gateway `192.168.40.13` | 4/4 replies, 0% loss |

## Evidence note

Only the results reported from the Packet Tracer tests are documented here. The screenshot files should show the actual command output from the final simulation.

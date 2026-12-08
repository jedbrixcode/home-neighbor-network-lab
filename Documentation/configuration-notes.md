# Configuration Notes

## R-HOME

- Cisco 2911 router.
- Router-on-a-stick using subinterfaces on `GigabitEthernet0/0`.
- VLAN 10 / WORK gateway: `192.168.10.1/24`.
- VLAN 20 / SERVER gateway: `192.168.20.1/24`.
- VLAN 30 / HOME gateway: `192.168.30.1/24`.
- DHCP pools configured for WORK, SERVER, and HOME.
- WAN interface `GigabitEthernet0/1` receives its address from the ISP using DHCP.
- NAT overload (PAT) configured for outbound traffic.

## ISP router

- ISP interface toward R-HOME: `203.0.113.1/30`.
- ISP interface toward R-NEIGHBOR: `203.0.113.5/30`.
- DHCP pools provide WAN addresses to the customer routers.
- Static routes point the Neighbor LAN subnets to R-NEIGHBOR at `203.0.113.6`:
  - `192.168.40.8/30`
  - `192.168.40.12/30`

## R-NEIGHBOR

- Cisco 2911 router.
- WAN interface `GigabitEthernet0/0` receives its address from the ISP using DHCP.
- Neighbor LAN 1 gateway: `192.168.40.9/30`.
- Neighbor LAN 2 gateway: `192.168.40.13/30`.
- Separate DHCP pools configured for the two LANs.
- NAT overload (PAT) configured on the WAN interface.

## Troubleshooting outcome

The initial PC-WORK-to-Neighbor ping returned `Destination host unreachable` from the ISP-side R-HOME gateway (`203.0.113.1`). The issue was resolved by adding static routes on the ISP router for both Neighbor LAN subnets via R-NEIGHBOR (`203.0.113.6`). After the routing correction, PC-WORK1 successfully pinged both Neighbor endpoint addresses.

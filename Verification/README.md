# Network Verification & Testing

This directory contains technical evidence demonstrating the functionality, redundancy, security, and connectivity of the ISP Core Network with MPLS L3VPN.

## Verification Areas

- OSPF neighbor adjacencies
- MPLS LDP sessions
- MPLS label forwarding
- MP-BGP VPNv4 sessions
- VRF routing and customer isolation
- Internet connectivity and NAT
- Firewall and ingress security
- Core network failover
- Configuration backups

## Test Results

The laboratory successfully demonstrated customer site-to-site connectivity, centralized internet access, customer isolation, and redundant core routing.

Core failover was verified after convergence. Exact convergence time was not measured.

## Environment

- PNETLab
- MikroTik RouterOS 7.6
- Cisco IOS 15.2
- Virtual PC Simulator (VPCS)


# ISP Core Network Infrastructure with MPLS L3VPN, BGP & OSPF

![Platform](https://img.shields.io/badge/Platform-PNETLab-blue)
![RouterOS](https://img.shields.io/badge/RouterOS-7.6-red)
![MPLS](https://img.shields.io/badge/MPLS-L3VPN-orange)
![Status](https://img.shields.io/badge/Status-Lab%20Completed-green)

## 1. Project Overview

This project demonstrates the design, implementation,
and verification of an ISP-style core network using
MikroTik RouterOS and PNETLab.

The network provides isolated MPLS Layer 3 VPN services
for multiple customers, centralized internet connectivity,
redundant core routing, and network security policies.

## 2. Project Objectives

- Design a scalable ISP core network architecture.
- Implement OSPF as the provider routing protocol.
- Establish MPLS label distribution using LDP.
- Implement MP-BGP VPNv4 route exchange.
- Provide isolated customer services using VRFs.
- Deliver centralized internet connectivity.
- Implement customer isolation and security policies.
- Validate core network redundancy and failover.

## 3. Network Topology

The network consists of 16 devices and one internet cloud,
connected through 19 network links.

| Device Type | Quantity |
|---|---:|
| Upstream ISP Router | 1 |
| BGP Edge Router | 1 |
| Provider Core Routers | 2 |
| Provider Edge Routers | 2 |
| Customer Edge Routers | 4 |
| Cisco Layer 2 Switches | 2 |
| Virtual PCs | 4 |

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| PNETLab | Network emulation |
| MikroTik RouterOS 7.6 | Routing and MPLS services |
| Cisco IOS | Layer 2 switching |
| OSPF | Provider core routing |
| MPLS | Label-based packet forwarding |
| LDP | MPLS label distribution |
| MP-BGP VPNv4 | Customer VPN route exchange |
| eBGP | Upstream ISP connectivity |
| VRF | Customer routing isolation |
| ECMP | Equal-cost redundant routing |
| NAT | Centralized internet access |
| Firewall | Network security and isolation |

## 5. Customer VPN Services

Two independent MPLS Layer 3 VPN services were implemented.

| Customer | VRF | Site 1 | Site 2 | Route Target |
|---|---|---|---|---|
| Customer A | VRF-A | 192.168.10.0/24 | 192.168.20.0/24 | 65000:100 |
| Customer B | VRF-B | 192.168.30.0/24 | 192.168.40.0/24 | 65000:200 |

Each customer can communicate between its own remote
sites and access the internet while remaining isolated
from the other customer network.

## 6. Network Security

The implemented security architecture includes:

- VRF-based customer separation.
- Route target-based VPN route isolation.
- Customer ingress anti-spoofing policies.
- Inter-customer traffic filtering.
- Provider network protection.
- BGP route filtering.
- Connection marking and VRF-aware return routing.

## 7. Testing and Verification

| Test | Result |
|---|---|
| OSPF Core Adjacencies | 7 Established |
| MPLS LDP Sessions | 7 Operational |
| BGP Peerings | 4 Established |
| Customer A VPN Connectivity | Passed |
| Customer B VPN Connectivity | Passed |
| Customer Internet Connectivity | 100/100 Successful Pings |
| Cross-Customer Isolation | Passed |
| P1 Failure Simulation | Passed |
| P2 Failure Simulation | Passed |
| Post-Failover Connectivity | 40/40 Successful Pings |
| Final Core Recovery | Passed |

## 8. Project Advantages

- Redundant provider core architecture.
- Scalable multi-customer VPN services.
- Logical separation of customer networks.
- Centralized internet service management.
- Efficient routing through ECMP.
- Improved core network resilience.
- Simplified customer service provisioning.

## 9. Current Limitations and Future Improvements

This project is a functional network engineering lab,
rather than a production deployment.

Future improvements include:

- Dual upstream ISP connectivity.
- Redundant BGP edge routers.
- Redundant customer access connections.
- BFD and faster failure detection.
- Network monitoring using SNMP and syslog.
- IPv6 and dual-stack services.
- Automated configuration management.
- Comprehensive convergence and performance testing.
- Conditional VPN default-route withdrawal testing.

Exact failover convergence time was not measured.
DNS and application-level connectivity were not tested.
Anti-spoofing drop traffic requires further analysis.

## 10. Project Deliverables

- Network topology.
- Technical project documentation.
- Sanitized device configurations.
- Implementation and verification screenshots.
- Project overview presentation.
- Network testing and failover results.

Project files will be added as the repository is organized.

## 11. Skills Demonstrated

- ISP Network Architecture
- MikroTik RouterOS
- MPLS Layer 3 VPN
- OSPF and BGP Routing
- VRF and Route Target Management
- Network Security
- Network Redundancy
- Network Troubleshooting
- Technical Documentation

## 12. Conclusion

This project demonstrates the practical implementation
of a multi-customer ISP network using MPLS L3VPN,
dynamic routing, centralized internet services,
and redundant core infrastructure.

The lab provides a foundation for understanding
service provider networks and enterprise connectivity
solutions.

## Author

**Abdirahman Abdulkadir Yusuf**

Network Engineering Portfolio Project

Completed: December 2026

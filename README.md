# ISP Core Network Infrastructure with MPLS L3VPN, BGP & OSPF

![Platform](https://img.shields.io/badge/Platform-PNETLab-blue)
![RouterOS](https://img.shields.io/badge/RouterOS-7.6-red)
![MPLS](https://img.shields.io/badge/MPLS-L3VPN-green)
![Status](https://img.shields.io/badge/Lab-Completed-success)

## Project Overview

This project demonstrates the design, implementation, and validation of a simulated Internet Service Provider (ISP) network infrastructure using MikroTik RouterOS and Cisco IOS.

The network delivers isolated MPLS Layer 3 VPN services, centralized internet connectivity, redundant core routing, and customer security policies.

## Network Topology

![Network Topology](Topology/Network-Topology.png)

## Project Objectives

- Design a redundant ISP core network.
- Implement OSPF as the provider routing protocol.
- Establish MPLS transport using LDP.
- Implement MP-BGP VPNv4 routing.
- Provide isolated customer connectivity using VRFs.
- Deliver centralized internet access using BGP and NAT.
- Implement customer isolation and ingress security.
- Validate core network failover.

## Technologies Used

| Technology | Purpose |
|---|---|
| PNETLab | Network simulation |
| MikroTik RouterOS 7.6 | Routing and MPLS |
| Cisco IOS 15.2 | Layer 2 switching |
| OSPF | Provider core routing |
| MPLS / LDP | Label switching and distribution |
| MP-BGP VPNv4 | Customer VPN route exchange |
| eBGP | Upstream ISP connectivity |
| VRF | Customer routing isolation |
| ECMP | Redundant core paths |
| NAT | Centralized internet access |
| Firewall | Customer and provider protection |

## Network Infrastructure

| Component | Quantity |
|---|---:|
| Upstream ISP Router | 1 |
| BGP Edge Router | 1 |
| Provider Core Routers | 2 |
| Provider Edge Routers | 2 |
| Customer Edge Routers | 4 |
| Layer 2 Switches | 2 |
| Virtual PCs | 4 |
| Total Devices | 16 |
| Network Links | 19 |
| Customer VPNs | 2 |

## Customer VPN Services

| Customer | VRF | Route Target | LAN Networks |
|---|---|---|---|
| Customer A | VRF-A | 65000:100 | 192.168.10.0/24, 192.168.20.0/24 |
| Customer B | VRF-B | 65000:200 | 192.168.30.0/24, 192.168.40.0/24 |

## Implementation Results

| Test | Result |
|---|---|
| OSPF Adjacencies | 7/7 established |
| MPLS LDP Sessions | 7/7 operational |
| BGP Sessions | 4 established |
| Customer Site-to-Site Connectivity | Passed |
| Customer Internet ICMP Tests | 100/100 successful |
| Customer Isolation | Passed |
| Provider Network Protection | Passed |
| Core Failover Tests | 40/40 successful after convergence |
| 1500-byte DF Connectivity | Passed under normal operation |
| Configuration Backups | Completed |

## Repository Structure

| Directory | Description |
|---|---|
| [Topology](Topology/) | Network architecture and editable Draw.io diagram |
| [Documentation](Documentation/) | Detailed technical implementation report |
| [Configurations](Configurations/) | Router and switch configuration files |
| [Verification](Verification/) | Network testing and verification evidence |
| [Presentation](Presentation/) | Professional project presentation |
| [PNETLab](PNETLab/) | Downloadable PNETLab lab topology and import instructions |

## Key Benefits

- Redundant provider core connectivity.
- Isolated customer routing environments.
- Centralized internet service delivery.
- Scalable MPLS VPN architecture.
- Improved network segmentation and security.
- Practical service-provider engineering experience.

## Limitations and Future Improvements

- Implement redundant upstream ISP and BGP edge routers.
- Implement conditional VPN default route withdrawal.
- Measure network convergence and transition packet loss.
- Introduce BFD and centralized network monitoring.
- Validate DNS, application traffic and network throughput.
- Extend security and production-scale testing.

## Disclaimer

This project is an educational laboratory implementation. It demonstrates practical networking concepts and is not intended to represent a fully production-ready ISP deployment.

## Conclusion

The project successfully demonstrates the integration of OSPF, MPLS, MP-BGP, VRF, NAT, and network security within a simulated service-provider infrastructure.

It provides a practical foundation for advanced network engineering and scalable ISP service design.

## Author

**Baracetamol**

Network Engineering | ISP Infrastructure | Routing & Switching | MPLS | BGP

GitHub: [baracetamol](https://github.com/baracetamol)

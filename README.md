# MyLab Enterprise Network Infrastructure
![Network Topology](enterprise-topology.png)
![Ping Test](ping-test.png)
![Router Config](router-config.png)
A multi-site enterprise network designed and implemented using **Cisco Packet Tracer**.

## Project Overview

This project demonstrates the design, configuration, and implementation of an enterprise network connecting three locations:

- Head Office (HQ)
- Branch 1
- Branch 2

The network provides inter-site communication, centralised services, network segmentation, security, and WAN redundancy.

## Network Architecture

The infrastructure consists of three Cisco 2911 routers interconnected through a triangular WAN topology.

Each location has a Cisco 2960 switch, two departmental VLANs, end-user devices, and a network printer.

The Head Office hosts the central server, providing DNS, HTTP, and email services.

## Technologies Implemented

| Technology | Purpose |
|---|---|
| VLANs | Departmental network segmentation |
| Router-on-a-Stick | Inter-VLAN routing |
| DHCP | Automatic IP allocation |
| OSPF | Dynamic routing |
| SSH | Secure remote administration |
| ACL | Traffic filtering and access control |
| Port Security | Restricting unauthorised devices |
| DNS | Domain name resolution |
| HTTP | Web hosting |
| SMTP/POP3 | Email communication |
| WAN Redundancy | Alternative routing paths |

## IP Addressing Scheme

| Location | Department | Network |
|---|---|---|
| HQ | Sales | 192.168.10.0/24 |
| HQ | IT | 192.168.20.0/24 |
| Branch 1 | Sales | 192.168.30.0/24 |
| Branch 1 | IT | 192.168.40.0/24 |
| Branch 2 | Sales | 192.168.50.0/24 |
| Branch 2 | IT | 192.168.60.0/24 |

## WAN Connections

| Connection | Network |
|---|---|
| HQ - Branch 1 | 10.0.0.0/30 |
| Branch 1 - Branch 2 | 10.0.1.0/30 |
| HQ - Branch 2 | 10.0.2.0/30 |

## Network Security

An extended Access Control List (ACL) is used to restrict Branch 2 access to the Head Office web server over TCP port 80.

Other permitted network communication, including ICMP connectivity and email traffic, is intended to remain available.

SSH and switch port security provide additional network protection.

## Testing and Validation

The project includes testing of:

- DHCP address allocation
- Inter-VLAN communication
- Inter-site connectivity
- OSPF routing
- DNS resolution
- HTTP access restrictions
- Email communication
- WAN failover
- SSH administration
- Printer connectivity

## Project Structure

```text
MyLab-Enterprise-Network/
│
├── README.md
├── topology/
├── configurations/
├── screenshots/
└── documentation/
```

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- GitHub

## Learning Outcomes

Through this project, I gained practical experience in:

- Enterprise network design
- Router and switch configuration
- IPv4 addressing and subnetting
- Dynamic routing protocols
- Network security
- Network troubleshooting
- Redundant network architecture

## Project Status

Network implementation and simulation completed. Supporting configurations, screenshots, and documentation are being organised for publication.

---

**Author:** Ntokozo Ngcobo  
**Field:** Information and Communications Technology  
**Institution:** Durban University of Technology

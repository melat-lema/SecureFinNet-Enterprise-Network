# SecureFinNet-Enterprise-Network
A multi-site, dynamically routed, and securely segmented enterprise network simulation built in Cisco Packet Tracer.
 
**Tools Used:** Cisco Packet Tracer, Cisco IOS CLI  

##  Project Overview
SecureFinNet is a comprehensive, enterprise-grade network simulation designed for a fictional financial institution. It features a centralized Headquarters and three regional branches (Hawassa, Adama, Bahir Dar). This project demonstrates advanced network design, dynamic routing, strict security segmentation, and automated enterprise services.

##  Network Architecture

* **Headquarters (HQ):** Features a Layer 3 Core Switch (3650) for high-speed inter-VLAN routing, connected to 4 Layer 2 Access Switches. Departments include Finance, HR, IT, Employees, Management, and a DMZ.
* **Branch Offices:** Three remote branches utilizing a cost-effective **Router-on-a-Stick** design for inter-VLAN routing.
* **WAN Connectivity:** Branches connect to HQ via Serial links using PPP encapsulation.
* **Wireless Integration:** Dedicated corporate and guest wireless networks at both HQ and branch locations.

##  Key Technologies & Configurations

### 1. Dynamic Routing (OSPF)
* Implemented **OSPF Area 0** across all routers and the Layer 3 Core Switch.
* Configured a default route on the HQ Edge Router with `default-information originate` to seamlessly route branch traffic to the ISP.

### 2. Cybersecurity & Access Control (ACLs)
* **Guest Isolation:** Extended Named ACLs prevent Guest VLANs from accessing internal corporate networks, restricting them to the Internet and DMZ only.
* **Crown Jewel Protection:** The Database Server (VLAN 55) is strictly locked down; only the App Server (VLAN 50) and Management (VLAN 70) can communicate with it.
* **Device Hardening:** Standard ACLs applied to VTY lines ensure only authorized Management VLANs can SSH/Telnet into network devices.

### 3. Network Services & NAT
* **DHCP Automation:** Configured centralized DHCP pools on the HQ Core Switch and Branch Routers to automatically assign IP addresses, with excluded ranges for static servers and printers.
* **NAT Overload (PAT):** Configured on the HQ Edge Router to translate all private `10.x.x.x` internal addresses into a single public IP for secure internet access.

##  IP Addressing & VLAN Schema

| VLAN ID | Name | Subnet | Location |
| :--- | :--- | :--- | :--- |
| 10 | Finance | 10.10.10.0/26 | HQ |
| 20 | HR | 10.10.10.64/27 | HQ |
| 30 | IT | 10.10.10.96/27 | HQ |
| 40 | Employees | 10.10.10.128/26 | HQ |
| 50 | App Servers | 10.10.10.192/27 | HQ |
| 55 | Database | 10.10.10.224/28 | HQ |
| 60 | Guest Wi-Fi | 10.10.11.0/26 | HQ |
| 70 | Management | 10.10.11.64/27 | HQ & Branches |
| 80 | DMZ | 10.10.11.96/28 | HQ |
| 100 | Branch Users | 10.20/30/40.100.0/24 | Branches |
| 200 | Branch Guest | 10.20/30/40.200.0/26 | Branches |

## Verification & Testing

### Security Validation (ACL Drop)
Using Packet Tracer's Simulation Mode, we verified that Guest VLAN traffic is successfully blocked at the branch edge. The router intercepts the ICMP packet and returns an "Administratively Prohibited" message, preventing unauthorized access to the corporate WAN.
![ACL Security Drop](acl-security-drop.png)

### Inter-VLAN & Inter-Site Routing
A ping from the Hawassa Branch (VLAN 100) successfully traverses the Serial WAN link via OSPF, is routed by the HQ Layer 3 Core Switch, and reaches the HQ Application Server (VLAN 50). The TTL of 125 confirms successful 3-hop routing across the enterprise.
![Inter-VLAN Routing Success](intervlan-routing.png)

---
*This project was built from the ground up to demonstrate enterprise networking principles, including subnetting, VLAN segmentation, Router-on-a-Stick, OSPF, ACLs, and NAT.*

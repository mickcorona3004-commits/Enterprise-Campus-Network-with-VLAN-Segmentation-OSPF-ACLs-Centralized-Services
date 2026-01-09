# Enterprise Campus Network with VLAN Segmentation, OSPF,ACLs & Centralized Services

## Project Overview
This project demonstrates the design and implementation of an enterprise campus network using Cisco Packet Tracer.  
The network is segmented using VLANs, employs dynamic routing with OSPF, and includes centralized network services with access control rules.

The goal of this project is to showcase practical enterprise networking skills aligned with real-world scenarios.

---

## Network Topology
- Access Layer and Distribution Layer switches
- Router-on-a-Stick for inter-VLAN routing
- Two routers running OSPF
- Centralized server providing network services
- ACL-based security between VLANs

---

## VLAN Design

| VLAN ID | Name        | Network           |
|--------|-------------|-------------------|
| 10     | ADMIN       | 192.168.10.0/24   |
| 20     | SALES       | 192.168.20.0/24   |
| 30     | GUEST       | 192.168.30.0/24   |
| 40     | IT_SUPPORT  | 192.168.40.0/24   |
| 99     | SERVER      | 192.168.99.0/24   |

---

## Routing
- OSPF (Area 0) implemented between R1 and R2
- Inter-VLAN routing configured using subinterfaces (Router-on-a-Stick)

---

## Centralized Server Services
The server located in VLAN 99 provides:
- DHCP (multiple pools for each VLAN)
- DNS
- HTTP
- Email (SMTP / POP3)

All user VLANs obtain IP addresses dynamically via DHCP relay.

---

## Security (ACLs)
Extended ACLs are applied on Router R1 to:
- Allow ADMIN and SALES access to HTTP, DNS and Mail services
- Restrict GUEST VLAN to HTTP-only access
- Provide full access to IT_SUPPORT VLAN
- Block unauthorized inter-VLAN communication

---

## Device Access Credentials

Basic security measures have been implemented across all network infrastructure devices.

- Privileged EXEC mode protected using an enable secret
- Password encryption enabled using `service password-encryption`

For lab and evaluation purposes, the following credentials are configured:

- **Router R1**: `cisco123`
- **Distribution Switch**: `cisco123`
- **Access Switch**: `cisco123`

---
## Testing & Verification
- DHCP address assignment per VLAN
- OSPF neighbor adjacency verification
- Inter-VLAN connectivity tests
- ACL enforcement validation
- Web and Email service testing

---

## Technologies Used
- Cisco Packet Tracer
- VLANs & Trunking
- Inter-VLAN Routing
- OSPF (Dynamic Routing)
- DHCP Relay (ip helper-address)
- Access Control Lists (ACLs)
- Centralized Network Services

---

## Screenshots
See the `/screenshots` folder for:
- Network topology
- VLAN configuration
- OSPF neighbor status
- DHCP address allocation
- ACL configuration
- EMail test

---


---

##  Author
Miguel Corona Flores 

.

# Cisco Enterprise Network & Security Lab

## Project Overview

This project demonstrates the design, implementation, security,
and troubleshooting of a small-business network infrastructure
using Cisco Packet Tracer.

The network includes five VLANs, centralized DHCP, Layer 3
switching, static routing, NAT/PAT, extended access control
lists, and sticky MAC port security.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- Cisco 3650 Layer 3 Switch
- Cisco 2960 Access Switches
- Cisco Routers
- VLANs and 802.1Q Trunking
- Inter-VLAN Routing
- DHCP and DHCP Relay
- Static and Default Routing
- NAT/PAT
- Extended ACLs
- Port Security

## Network Topology

![Network Topology](diagrams/network-topology.png)

## IP Addressing and VLAN Design

| VLAN | Department | Network | Default Gateway |
|------|------------|---------|-----------------|
| 10 | Management | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Staff | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Guest | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Servers | 192.168.50.0/24 | 192.168.50.1 |

### Server Infrastructure

| Server | IP Address |
|--------|------------|
| AD/DNS/DHCP Server (simulated) | 192.168.50.10 |
| File Server (simulated) | 192.168.50.20 |

## 1. VLAN Configuration

VLANs were configured to logically separate departments
and organize network traffic.

### Access Switch 1

![ASW1 VLANs](screenshots/asw1-vlan-configuration.png)

### Access Switch 2

![ASW2 VLANs](screenshots/asw2-vlan-configuration.png)

## 2. Trunk Configuration

802.1Q trunk links connect both access switches to the
Layer 3 Core Switch.

### Access Switch 1

![ASW1 Trunk](screenshots/asw1-trunk-configuration.png)

### Access Switch 2

![ASW2 Trunk](screenshots/asw2-trunk-configuration.png)

### Core Switch

![Core Trunks](screenshots/core-trunk-configuration.png)

## 3. Inter-VLAN Routing

Switch Virtual Interfaces (SVIs) were configured on the
Core Switch to provide default gateways and routing
between VLANs.

![Core Interfaces](screenshots/core-interfaces.png)

Successful communication between Staff and IT devices
verified inter-VLAN routing.

![Internal Connectivity](screenshots/internal-connectivity.png)

## 4. DHCP and DHCP Relay

A centralized DHCP server provides automatic IPv4
configuration to Management, Staff, IT, and Guest clients.

DHCP relay was configured on the client VLAN interfaces
using the helper address 192.168.50.10.

## 5. Static Routing

Static and default routes were configured between the
Core Switch, R2 Internal Router, R1 Edge Router, and
the simulated ISP.

| Connection | Network |
|------------|---------|
| Core to R2 | 10.0.0.0/30 |
| R2 to R1 | 10.0.0.4/30 |
| R1 to ISP | 203.0.113.0/30 |

### Core Routing Table

![Core Routing](screenshots/core-routing-table.png)

### R2 Routing Table

![R2 Routing](screenshots/r2-routing-table.png)

### R1 Routing Table

![R1 Routing](screenshots/r1-routing-table.png)

## 6. NAT/PAT Configuration

PAT overload was configured on R1 to allow internal
devices to share the simulated WAN address 203.0.113.2.

- NAT Inside: GigabitEthernet0/0
- NAT Outside: GigabitEthernet0/1
- NAT ACL: All five internal VLAN networks

Successful ICMP translations confirmed NAT/PAT operation.

![NAT Verification](screenshots/nat-pat-verification.png)

### ISP Connectivity

![ISP Connectivity](screenshots/r1-interfaces-and-isp-connectivity.png)

## 7. Access Control Lists

An extended ACL named GUEST-ACL was applied inbound
on the VLAN 40 interface of the Core Switch.

The ACL restricts Guest access to the Management
and IT networks while permitting remaining traffic.

| Source | Destination | Policy |
|--------|-------------|--------|
| Guest | Management | Denied |
| Guest | IT | Denied |
| Guest | Staff | Permitted |
| Guest | Servers | Permitted |
| Guest | Simulated Internet | Permitted |

### ACL Configuration

![ACL Configuration](screenshots/acl-configuration.png)

### ACL Interface Assignment

![ACL Assignment](screenshots/acl-interface-assignment.png)

### Guest to Management — Blocked

![Management Denied](screenshots/guest-to-management-denied.png)

### Guest to IT — Blocked

![IT Denied](screenshots/guest-to-it-denied.png)

### Guest to Simulated Internet — Allowed

![Internet Connectivity](screenshots/internet-connectivity.png)

The implemented ACL provides selective restrictions,
not complete Guest network isolation.

## 8. Port Security

Sticky MAC port security was implemented and tested
on selected IT and Management access ports during
the original lab.

The configuration used:

- Maximum one MAC address per protected port
- Sticky MAC learning
- Shutdown violation mode

A controlled unauthorized-device test demonstrated
a security violation and secure-shutdown state.

The original test evidence is included in the technical
report. Port security has not been retested in the
latest project revision.

## 9. Troubleshooting and Problem Solving

| Problem | Resolution |
|---------|------------|
| DHCP addressing failure | Corrected access-port VLAN assignment |
| Missing Guest ACL assignment | Applied GUEST-ACL inbound on VLAN 40 |
| Incorrect NAT outside interface | Changed NAT outside from G0/2 to G0/1 |
| Incorrect PAT overload interface | Updated overload to use G0/1 |

Configuration verification and connectivity testing
were performed to validate the corrections.

## 10. Verification Results

| Test | Result |
|------|--------|
| VLAN configuration | Passed |
| Trunk connectivity | Passed |
| Inter-VLAN routing | Passed |
| DHCP addressing | Passed |
| Static routing | Passed |
| NAT/PAT translation | Passed |
| Guest to Management restriction | Passed |
| Guest to IT restriction | Passed |
| Simulated Internet connectivity | Passed |
| Port security | Passed in original test |

## Skills Demonstrated

- Network infrastructure design
- IPv4 addressing and subnetting
- Cisco IOS configuration
- Layer 2 and Layer 3 switching
- Network segmentation
- Network access control
- DHCP administration
- Static routing
- NAT/PAT configuration
- Network troubleshooting
- Technical documentation

## Project Files

### Cisco Packet Tracer

Download the network simulation to explore the topology
and device configurations.

[Download Packet Tracer Project](packet-tracer/cisco-enterprise-network-lab.pkt)

### Full Technical Documentation

The complete technical report includes detailed
configuration explanations, screenshots, troubleshooting,
and verification results.

[View Technical Report (PDF)](documentation/cisco-enterprise-network-report.pdf)

## Author

**Abdul Khaliq**

Network & IT Security Student at Noroff, Oslo, Norway.

[LinkedIn](https://www.linkedin.com/in/abdul-khaliq-ashfaq/)

[GitHub](https://github.com/abdulk-ashfaq)

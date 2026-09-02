# Secure Enterprise Network Design

This repository documents a practical enterprise network design and security project completed at Linnaeus University.

## Project Overview

The objective was to build and secure a segmented enterprise network containing trusted users, guest users, public servers and network-management systems.

The project covered switching, routing, firewall integration, wireless enterprise authentication and performance testing of security mechanisms.

## Network Design

The network was divided into four VLANs:

| VLAN | Name       | Purpose                            |
| ---- | ---------- | ---------------------------------- |
| 10   | Trusted    | Internal users and trusted devices |
| 20   | DMZ        | Publicly accessible servers        |
| 30   | Guest      | Guest users with restricted access |
| 99   | Management | Administration of network devices  |

## Implemented Features

### Switching and Routing

* Reset and secured Cisco switches
* Configured VTP server and clients
* Created and distributed VLANs
* Configured IEEE 802.1Q trunk links
* Disabled Dynamic Trunking Protocol
* Assigned access ports to appropriate VLANs
* Enabled PortFast on end-device ports
* Configured inter-VLAN routing using SVIs
* Configured DHCP pools for each VLAN

### Network Security

* Designed access-control rules between network segments
* Restricted guest access to internal and management networks
* Isolated the management VLAN
* Deployed an Apache web server inside the DMZ
* Applied firewall rules according to network requirements

### Firewall and Internet Connectivity

* Integrated a Netgate firewall
* Configured static and default routes
* Configured outbound NAT
* Created a virtual IP address
* Configured port forwarding to the DMZ web server
* Verified internal Internet access and external web-server access

### Enterprise Wireless Authentication

* Configured Windows Server with Active Directory
* Installed and configured Network Policy Server
* Configured a RADIUS client and authentication policy
* Created an Active Directory security group
* Configured PEAP authentication
* Integrated UniFi access points with RADIUS
* Deployed a WPA3-Enterprise wireless network
* Verified authentication using an Active Directory account

### Security-Overhead Testing

The performance impact of security was evaluated using four scenarios:

1. Open Wi-Fi with HTTP
2. Open Wi-Fi with HTTPS
3. WPA2/WPA3 Wi-Fi with HTTP
4. WPA2/WPA3 Wi-Fi with HTTPS

The tests demonstrated that HTTPS introduces application-layer encryption overhead, while WPA2/WPA3 adds wireless-layer encryption overhead.

## Technologies and Tools

* Cisco switching
* VLANs and VTP
* IEEE 802.1Q
* Inter-VLAN routing
* DHCP
* Access Control Lists
* Netgate/pfSense
* NAT and port forwarding
* Ubuntu Server
* Apache
* Windows Server
* Active Directory
* Network Policy Server
* RADIUS
* PEAP
* UniFi
* WPA3-Enterprise
* HTTP and HTTPS

## Project Report

The complete report, including the network topology, configurations, screenshots and test results, is available here:

[View the network design report](network-design-report.pdf)

## What I Learned

This project strengthened my practical experience in enterprise network design, segmentation, access control, firewall configuration, secure wireless authentication, server deployment and network-security testing.

## Author

Osamah Ali

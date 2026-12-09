# Enterprise Wireless Network Deployment with Cisco WLC

Cisco Packet Tracer lab demonstrating the end-to-end deployment and management of centralized enterprise wireless networks using a Cisco Wireless LAN Controller (WLC).

## Scope & Implementation
- **Wireless LAN Controller (WLC):** Centralized management and provisioning of Lightweight Access Points (LAPs) via CAPWAP.
- **WLAN Segmentation:** Separated **Corporate** and **Guest** SSIDs mapped to dedicated VLANs for traffic isolation.
- **Security & Authentication:** Configured **WPA2-Enterprise** with **RADIUS** server integration for Corporate user authentication, alongside isolated access policies for Guest clients.
- **Core Network Services:** Integrated **DHCP** pools and **DNS** resolution across management and wireless client subnets.

## Repository Contents
- `*.pkt` — Initial and fully configured Cisco Packet Tracer topology files.
- `configs/` — Running configurations for switches, routers, and WLC parameters.
- `docs/` — Lab topology diagrams, step-by-step instructions, and verification guide.

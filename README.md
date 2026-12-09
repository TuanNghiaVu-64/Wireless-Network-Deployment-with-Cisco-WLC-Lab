# Enterprise Wireless Network Deployment with Cisco WLC

Cisco Packet Tracer lab demonstrating the end-to-end deployment and management of centralized enterprise wireless networks using a Cisco Wireless LAN Controller (WLC).

## Network Topology

<p align="center">
  <img src="docs/topology.png" alt="Enterprise Wireless Network Topology" width="750" />
</p>

## Scope & Implementation
- **Wireless LAN Controller (WLC):** Centralized management and provisioning of Lightweight Access Points (LAPs) via CAPWAP.
- **WLAN Segmentation:** Separated Corporate and Guest SSIDs mapped to dedicated VLANs for traffic isolation.
- **Security & Authentication:** Configured WPA2-Enterprise with RADIUS server integration for Corporate user authentication, alongside isolated access policies for Guest clients.
- **Core Network Services:** Integrated DHCP pools and DNS resolution across management and wireless client subnets.

## Configuration & Verification

### WLC WLANs & VLAN Mapping
<p align="center">
  <img src="docs/wlc-wlans.png" alt="WLC WLAN Configuration" width="700" />
</p>

### RADIUS Authentication & Client Association
<p align="center">
  <img src="docs/wlc-verification.png" alt="Wireless Client Verification" width="700" />
</p>

## Repository Contents
- `*.pkt` — Initial and fully configured Cisco Packet Tracer topology files.
- `configs.zip` — Running configurations for switches, routers, and WLC parameters.
- `docs/` — Topology diagram (`topology.png`), WLC GUI screenshots (`wlc-wlans.png`, `wlc-verification.png`), and lab guide.

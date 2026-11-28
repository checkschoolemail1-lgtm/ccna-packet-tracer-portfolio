# ccna-packet-tracer-portfolio
Cisco CCNA networking labs and enterprise infrastructure projects
# Orion Enterprise Network — Cisco Packet Tracer

**Project Type:** Enterprise Network Design and Deployment  
**Platform:** Cisco Packet Tracer  
**Completion Time:** 65 minutes  
**Status:** Completed

## 1. Project Overview

Designed and deployed a simulated enterprise network for Orion Technologies, a regional organization with Administration, IT, Operations, and Guest departments.

The network provides segmented connectivity, centralized network services, Internet access, and secure infrastructure management.

## 2. Network Technologies

### Layer 2 Switching
- VLANs and 802.1Q trunking
- VTP(check config not screenshots)
- LACP EtherChannel
- Rapid PVST+(dsw1 is root of all vlans)
- Port Security
- PortFast
- BPDU Guard

### Layer 3 Routing
- Inter-VLAN routing
- Static routing
- NAT/PAT

### Network Services
- DHCP
- DHCP relay
- DNS
- HTTP

### Network Security
- Departmental ACLs
- Guest network isolation
- SSH version 2(only IT pc is allowed)
- Restricted infrastructure management access

## 3. Network Architecture

The network contains:
- 2 Cisco 2911 routers
- 1 Cisco 3560 multilayer switch
- 2 Cisco 2960 access switches
- 4 PCs
- 1 network printer
- 2 servers

Three two-link LACP EtherChannels provide redundant switching connections:
- DSW1 ↔ ASW1
- ASW1 ↔ ASW2
- ASW2 ↔ DSW1

Rapid PVST+ provides Layer 2 loop prevention across the redundant switching topology.

## 4. VLAN Addressing

| VLAN | Department | Network |
|---|---|---|
| 10 | Administration | 10.80.10.0/24 |
| 20 | IT | 10.80.20.0/24 |
| 30 | Operations | 10.80.30.0/24 |
| 40 | Guest | 10.80.40.0/24 |
| 50 | Services | 10.80.50.0/24 |
| 99 | Management | 10.80.99.0/24 |

## 5. Security Policies

- Guest users are isolated from internal enterprise resources.
- Departmental access is controlled using ACLs.
- Only the authorized IT workstation can access network devices through SSH.
- Port Security protects user-facing switch ports.
- PortFast and BPDU Guard protect appropriate endpoint connections.

## 6. Testing and Verification

Successfully tested:
- Inter-VLAN communication
- DHCP address assignment
- DNS resolution
- Internal HTTP access
- External connectivity through NAT/PAT
- Guest network restrictions
- SSH management restrictions
- LACP EtherChannel operation
- Rapid PVST+ operation

## 7. Limitations

IPv6 was not implemented because the Packet Tracer device/feature combination used in this lab did not support the required configuration.

This does not mean Packet Tracer generally lacks IPv6 support.

## 8. Project Files

- `orion-network.pkt` — Complete Packet Tracer topology.
- `evidence/` — Screenshots and verification evidence.

## 9. Learning Outcomes

Practiced integrating enterprise switching, routing, redundancy, network services, access control, and infrastructure administration into one functional network.

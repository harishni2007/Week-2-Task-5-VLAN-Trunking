# Task Five – Week Two

## Design and Implementation of VLAN Trunking and 802.1Q Encapsulation Using Cisco Packet Tracer

### Description
This project demonstrates VLAN configuration and trunk communication between two Cisco switches using Cisco Packet Tracer. It focuses on IEEE 802.1Q encapsulation, allowed VLAN configuration, DTP concepts and native VLAN mismatch troubleshooting.

### Objectives
- Configure multiple VLANs.
- Assign PCs to different VLANs.
- Establish trunk communication between two switches.
- Configure allowed VLANs.
- Understand DTP.
- Examine IEEE 802.1Q frame tagging.
- Detect and correct native VLAN mismatch.
- Capture packets using Simulation Mode.

### VLAN Configuration

| VLAN ID | VLAN Name |
|---|---|
| 10 | HR |
| 20 | IT |
| 30 | FINANCE |

### Devices Used
- 2 Cisco 2960 switches
- 6 PCs
- Ethernet cables

### Concepts Covered
- VLAN Configuration
- VLAN Trunking
- Dynamic Trunking Protocol (DTP)
- IEEE 802.1Q Encapsulation
- Allowed VLANs
- Native VLAN Mismatch
- Packet Capture and Analysis

### Simulation Results
An ICMP packet was sent from PC1 to PC3 in VLAN 20.

The captured frame showed:
- TPID: `0x8100`
- TCI: `0x0014`
- VLAN ID: `20`
- Source IP: `192.168.20.1`
- Destination IP: `192.168.20.2`

### Files Included
- Project report (DOCX)
- Cisco Packet Tracer project (PKT)

### Conclusion
This project provided practical knowledge of VLAN configuration, trunk communication and 802.1Q encapsulation. It also demonstrated native VLAN mismatch troubleshooting and packet analysis using Cisco Packet Tracer.

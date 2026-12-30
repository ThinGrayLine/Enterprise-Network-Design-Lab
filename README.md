# Enterprise-Network-Design-Lab
Network design lab based on CCNA topics.

Goal: Design a single-site entreprise branch using OSPF and multiple VLANs.
Design choices:
- OSPF: for dynamic routing versus static routes. better for scaling. Fine for ECMP but if unequal cost routes need to be accounted, will swap to EIGRP.
- Multi-layer: fault isolation, redundancy, scalability, centralized policy.
- Etherchannels between CSWs and DSWs: link redundancy and less reliance on upper-layers for traffic handling.
- ASWs: connected to each DSW but not to the other ASW, ensures properly handling of inter-VLAN traffic and prevents layer 2 loops.

Devices:
- 1 router
- 2 core switches
- 4 distribution switches
- 6 access switches
- dedicated DNS server
- RADIUS server
- WLC
- multiple PCs, wireless devices

Features:
- OSPF
- HSRPv2 / Spanning-tree
- 802.1X
- RADIUS (AAA)
- WPA2-PSK
- Port-security
- DHCP Snooping + Dynamic ARP Inspection
- DHCP
- Inter-VLAN communication
- VoIP
- ACLs for Guest/Voice/Management VLAN
- Etherchannels (Core layer, Distribution layer)

HSRP:
DSW1/2:
- VLAN10: 10.10.0.2
- VLAN15: 10.15.0.2
- VLAN20: 10.20.0.2
- VLAN40: 10.40.0.2
- VLAN50: 10.50.0.2
- VLAN100: 10.100.0.2

DSW3/4:
- VLAN10 (group 11): 10.10.0.3
- VLAN15 (group 16): 10.15.0.3
- VLAN20 (group 21): 10.20.0.3
- VLAN40 (group 41): 10.40.0.3
- VLAN50 (group 51): 10.50.0.3
- VLAN100 (group 101): 10.100.0.3

HSRP root / STP
vlan 10 - DSW1/3 root/active
vlan 15 - DSW1/3 root/active
vlan 20 - DSW2/4 root/active
vlan 40 - DSW2/4 root/active 
vlan 50 - DSW2/4 root/active
vlan 100 - DSW1/3 root/active


DHCP:
- 10.x.0.0 255.255.0.0
- domain: grayson.com
- dns: 10.0.2.102
excluded addresses: .1 - .9, 10.0.2.100

OSPF Router IDs:
R1: 10.140.255.254
CSW1: 10.140.255.250
CSW2: 10.140.255.245
DSW1: 10.140.255.240
DSW2: 10.140.255.235
DSW3: 10.140.255.230
DSW4: 10.140.255.225

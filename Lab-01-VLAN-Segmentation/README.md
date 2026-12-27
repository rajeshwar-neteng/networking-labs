# Lab 01: Enterprise VLAN Segmentation 

## Goal
Separate HR, IT and Sales into different VLANs.

## Topology
2 Cisco 2960 switches, 6 PCs, 1 trunk (Gi0/1).

| VLAN | Name  | Subnet          | PCs      |
|------|-------|-----------------|----------|
| 10   | HR    | 192.168.10.0/24 | PC1, PC4 |
| 20   | IT    | 192.168.20.0/24 | PC2, PC5 |
| 30   | Sales | 192.168.30.0/24 | PC3, PC6 |

## What I configured
VLANs, access ports and an 802.1Q trunk.

## Test results
- Same VLAN across switches: ping successful
- Different VLANs: ping failed (expected, no router)

## Limitations
Packet Tracer simulation. No inter-VLAN routing.

## Troubleshooting: Wrong access VLAN

**Problem:** PC2 could not ping PC5 (100% loss).

**Cause:** I put SW1 port Fa0/2 in VLAN 10 instead of VLAN 20 (fault made for testing).

**Check:** `show vlan brief` shows the VLAN of each port.

**Fix:**
'''
    interface fa0/2
     switchport access vlan 20
'''

**Result:** PC2 pinged PC5 successfully (0% loss).

![Break-fix test](09-break-fix.png)

## Extra configuration

- Port security (sticky MAC, restrict mode) on PC ports
- SW1 STP priority set to 0 for VLANs 10, 20, 30 (preferred root bridge)
- Management VLAN 99: SW1 192.168.99.2, SW2 192.168.99.3
- Unused ports Fa0/4-24 shut down
# Etherchannel-Pagp-Lacp-Packet-Tracer
Cisco Packet Tracer lab: Layer 2 EtherChannel with PAgP (S1-S2) and LACP (S3-S4), with redundant links and spanning tree.
# EtherChannel Lab: PAgP and LACP (Cisco Packet Tracer)

## Overview
This project bundles multiple physical links between switches into one logical link using **EtherChannel**. The top pair of switches uses **PAgP** (Cisco proprietary) and the bottom pair uses **LACP** (IEEE 802.3ad standard). The two pairs are joined by single links, which forms a loop that spanning tree has to manage.

## Topology
![Network Topology](ETHERCHANNEL.png)
![Network Topology](ETHERCHANNELCLI.png)

## Network Design

| Section | Colour | Switches | Protocol | Member ports |
|---------|--------|----------|----------|--------------|
| Top bundle | Blue | S1 and S2 | PAgP | Fa0/2, Fa0/3, Fa0/4 |
| Bottom bundle | Orange | S3 and S4 | LACP | `[add your ports]` |
| Vertical links | - | S1 to S3, S2 to S4 | Single links | Fa0/5 on each end |

- **PCs:** PC0 on S1, PC1 on S2, PC0(1) on S3, PC1(1) on S4.
- **Why bundle links:** more bandwidth, and if one member link fails the others keep carrying traffic.
- **Spanning tree** treats each bundle as one logical link, so the member ports are not blocked individually.

## PAgP vs LACP

| | PAgP | LACP |
|---|------|------|
| Standard | Cisco proprietary | IEEE 802.3ad (open) |
| Modes | desirable, auto | active, passive |
| Forms a bundle when | desirable/desirable or desirable/auto | active/active or active/passive |
| Does not form when | auto/auto | passive/passive |

## Technologies Used
- EtherChannel (Layer 2 link aggregation)
- PAgP and LACP
- 802.1Q trunking `[remove if not used]`
- Spanning tree behaviour with port-channels
- Cisco 2960 switches

## Objectives
- Configure a PAgP EtherChannel between S1 and S2
- Configure an LACP EtherChannel between S3 and S4
- Compare the two protocols and their modes
- Verify the bundles and confirm connectivity
- Test redundancy by shutting down a member link

## Verification
- `show etherchannel summary` shows the port-channel as `SU` (Layer 2, in use) with member ports flagged `P` (bundled)
- `show interfaces trunk` to confirm the port-channels are trunks
- `show spanning-tree` to see the port-channel treated as one link
- Ping between PCs across the bundles
- Start a continuous ping, shut down one member port, and confirm the ping continues

## Sample Configuration
```
! PAgP (S1)
interface range fa0/2 - 4
 channel-group 2 mode desirable
interface port-channel 2
 switchport mode trunk

! PAgP (S2)
interface range fa0/2 - 4
 channel-group 2 mode auto

! LACP (S3)
interface range fa0/2 - 4
 channel-group 1 mode active

! LACP (S4)
interface range fa0/2 - 4
 channel-group 1 mode passive
```

## How to Open
Download the `.pkt` file (or the zip) and open it in Cisco Packet Tracer.

## Result
The PAgP and LACP bundles form successfully, link redundancy works, and the PCs can communicate across the switches.

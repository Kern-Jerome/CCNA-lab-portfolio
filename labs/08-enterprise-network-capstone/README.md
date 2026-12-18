# Lab 08 — Enterprise Network Capstone (Jeremy's IT Lab Mega Lab)

**Status:** Completed December 3, 2026 · **Platform:** Cisco Packet Tracer · **Final score:** 1751/1753 (99.9%)
**Packet Tracer project:** [CCNA_Mega_Lab__Jeremy_s_IT_Lab__PART_9_COMPLETE.pka](./CCNA_Mega_Lab__Jeremy_s_IT_Lab__PART_9_COMPLETE.pka)

A multi-site enterprise network built end to end as the capstone of my CCNA studies — every major blueprint domain integrated into one topology instead of practiced in isolation. This was a guided, untimed capstone (references open, corrections allowed), so it demonstrates integration and verification discipline rather than timed independent recall; my independent evidence lives in timed mock exams and cold practicals.

## What I built

- **Switching:** VLANs and 802.1Q trunking across multiple sites, VTP, STP root placement, EtherChannel (including Layer 3 EtherChannel), SVIs with inter-VLAN routing on multilayer switches
- **Redundancy:** HSRPv2 gateway redundancy for management, PC, and phone VLANs
- **Routing:** OSPFv2 across seven Layer-3 devices (13 FULL adjacencies, ECMP paths installed), static and floating routes
- **IP services:** DHCP (pools and relay), NAT/PAT, NTP synchronization, SNMP (traps vs. informs), Syslog — all verified end to end, not just configured
- **Security:** Extended ACLs, port security, DHCP snooping, Dynamic ARP Inspection, SSH/VTY hardening
- **IPv6:** Addressing and routing alongside the IPv4 design
- **Wireless:** WLC configuration with WLANs mapped to VLANs, WPA2/WPA3 security profiles

## What broke, and what I fixed

- **Verification gaps, not config errors, cost the most points early.** Final configs were usually right; missing `show` output to prove it was the recurring miss. Fix: a verification checklist run after every section — SVI states, HSRP roles, adjacency states, translation tables.
- **DHCP client syntax** (`ip dhcp` vs. `ip address dhcp`) failed twice under recall before it stuck; closed with delayed cold retests.
- **SNMP Trap vs. Inform** was reversed in application twice before a cold 8/8 retention pass closed it.
- **Two ACL assessment points** remained unresolved at the end (suspected Packet Tracer grading quirk, never conclusively proven) — retested later in independent practicals rather than assumed correct.

## Verification

- Packet Tracer assessment: **1751/1753 (99.89%)** self-reported, 1750/1753 screenshot-verified
- OSPF adjacencies confirmed FULL; ECMP routes confirmed in the routing table
- NTP synchronized, SNMP polling/traps received, Syslog messages received at the server
- HSRP active/standby roles verified per VLAN; end-to-end connectivity tested across sites

## Takeaway

Individual labs taught me commands; the capstone taught me sequencing — addressing before routing, trunks before SVIs, verification after every change, and how one missed `no shutdown` or subnet mask surfaces three sections later. The biggest lesson was evidence discipline: a network isn't done when it's configured, it's done when you can prove it works.

# Lab 08 — Build a whole enterprise network

**In one sentence:** I built a multi-site enterprise network end to end — switching, routing, redundancy, security, IPv6, and wireless in one topology — as the capstone of my CCNA studies, finishing at 1751/1753 (99.9%).

## The problem

Individual labs practice one skill at a time. A real network needs all of them working together: departments separated but able to communicate, backup paths that don't loop, gateways that fail over, addresses handed out automatically, and security that doesn't break legitimate traffic.

## What I built

- **Switching:** VLANs and trunking across multiple sites, spanning-tree root placement, EtherChannel, and inter-VLAN routing on multilayer switches.
- **Redundancy:** HSRPv2 so gateways fail over for management, PC, and phone VLANs.
- **Routing:** OSPFv2 across seven Layer-3 devices with equal-cost paths, plus static and floating routes.
- **IP services:** DHCP with relay, NAT/PAT, NTP, SNMP, and Syslog — each verified end to end.
- **Security:** Extended ACLs, port security, DHCP snooping, Dynamic ARP Inspection, and SSH hardening.
- **IPv6 and wireless:** IPv6 addressing/routing alongside IPv4; WLC with WLANs mapped to VLANs and WPA2/WPA3 profiles.

## What I verified

- Packet Tracer assessment: **1751/1753 (99.89%)** self-reported, 1750/1753 screenshot-verified.
- OSPF adjacencies FULL; equal-cost routes present in the routing table.
- NTP synchronized; SNMP traps and Syslog messages received at the server.
- HSRP active/standby roles correct per VLAN; connectivity tested across sites.

This was a guided, untimed capstone with references open — it demonstrates integration and verification discipline rather than timed independent recall.

## What went wrong — and what I learned

The recurring miss early on wasn't configuration, it was proof: configs were usually right, but I hadn't captured the `show` output to demonstrate it. A verification checklist after every section fixed that. Two ACL assessment points stayed unresolved (suspected simulator grading quirk) and were retested later in independent practicals instead of assumed correct.

**Takeaway:** a network isn't done when it's configured — it's done when you can prove it works.

[Technical details](README.md)

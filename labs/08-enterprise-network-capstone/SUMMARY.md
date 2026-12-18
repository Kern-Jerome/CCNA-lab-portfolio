# Lab 08 — Connecting two offices

I used Cisco Packet Tracer to connect two offices to a shared network. I tested whether a computer in Office A could reach the server in Office B and use it to look up a name.

[Technical write-up](README.md) · [Assessment screenshots](README.md#assessment) · [Packet Tracer activity](./CCNA_Mega_Lab__Jeremy_s_IT_Lab__PART_9_COMPLETE.pka)

## Topology at a glance

![R1 connects two core switches to both offices. Each office has two distribution switches and three access switches. Office A hosts the wireless controller and Office B hosts the server.](topology.svg)

[Open the full-size diagram](topology.svg)

The access switches connect users and devices. The distribution switches provide a shared gateway for each network. The two core switches carry traffic between offices, and R1 connects the core to two simulated internet links.

## What I checked

- **Routing.** R1 learned two equal-cost paths to the server network, one through each core switch.
- **Gateway redundancy.** Both distribution switches in Office B agreed on which one was active and which was standing by for the server network.
- **Server access.** PC1 received four replies in four attempts on a repeat ping to SRV1. The server also answered a DNS lookup.
- **Access control.** I found the access list on both Office A distribution switches, but neither VLAN 10 interface showed it applied inbound. Those two checks remain open.

## What I learned

During the security checks, PC1 reached the server on a repeat test but received no replies from PC3. I checked the access list and the interface separately. I could show that the rule existed, but I couldn’t confirm that the switch was enforcing it or that it caused the failed ping.

This was a guided, untimed exercise from Jeremy’s IT Lab. I used references and made corrections during the activity. The [technical write-up](README.md#verification) includes the device output and distinguishes the captured score from my later result.

This is a self-directed training simulation, not a production network.

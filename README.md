# CCNA Networking Lab Portfolio

**Cisco Packet Tracer · Cisco IOS · Eight labs**

Kern Jerome · LinkedIn: [linkedin.com/in/kern-jerome-7ab222234](https://www.linkedin.com/in/kern-jerome-7ab222234)

Studying for the CCNA (target December 2026).

I configure simulated networks, introduce faults and test what changes. Each lab pairs a diagram with commands, test results and troubleshooting notes.

## Featured projects

| Project | What I investigated | Evidence |
| --- | --- | --- |
| [05 · Routing and OSPF](labs/05-static-routing-and-ospf/README.md) | Two routers were neighbors, but a remote LAN route was missing. I compared link-state advertisements, reset the WAN interface and verified both routing tables. | [OSPF diagnosis and 4/4 ping replies](labs/05-static-routing-and-ospf/README.md#difficult-failure-full-neighbor-but-no-ospf-lan-route) |
| [07 · Switch security and SSH](labs/07-switch-security-and-ssh/README.md) | I triggered a port-security violation, identified the unauthorized MAC address and recovered the port with the security policy intact. | [One violation and 4/4 replies after recovery](labs/07-switch-security-and-ssh/README.md#stage-6--intentional-port-security-violation-and-recovery) |
| [08 · Enterprise capstone](labs/08-enterprise-network-capstone/SUMMARY.md) | I verified two equal-cost routes and checked which switch served as the active gateway in a guided two-office lab. | [Topology](labs/08-enterprise-network-capstone/topology.svg) · [Device output](labs/08-enterprise-network-capstone/README.md#verification) · [Assessment](labs/08-enterprise-network-capstone/README.md#assessment) |

## All eight labs

Start with a diagram for a quick overview. Each technical write-up includes the Packet Tracer file, the checks I ran and the limits of those tests.

| Lab | Network task | Explore |
| --- | --- | --- |
| **01 · Inter-VLAN routing** | Route traffic between Sales and HR using 802.1Q subinterfaces. | [Diagram](labs/01-router-on-a-stick-inter-vlan-routing/SUMMARY.md) · [Write-up](labs/01-router-on-a-stick-inter-vlan-routing/README.md) |
| **02 · Spanning Tree** | Select a root bridge and observe blocked and forwarding ports during a link change. | [Diagram](labs/02-stp-root-bridge-and-loop-prevention/SUMMARY.md) · [Write-up](labs/02-stp-root-bridge-and-loop-prevention/README.md) |
| **03 · Extended ACLs** | Block one host’s ping to a specific destination, test permitted traffic and roll back the change. | [Diagram](labs/03-extended-acls/SUMMARY.md) · [Write-up](labs/03-extended-acls/README.md) |
| **04 · LACP EtherChannel** | Verify the bundle stays up with one member disabled. | [Diagram](labs/04-etherchannel/SUMMARY.md) · [Write-up](labs/04-etherchannel/README.md) |
| **05 · Static routing and OSPF** | Test IPv4 and IPv6 routes and investigate a missing OSPF route. | [Diagram](labs/05-static-routing-and-ospf/SUMMARY.md) · [Write-up](labs/05-static-routing-and-ospf/README.md) |
| **06 · DHCP relay and PAT** | Obtain a remote DHCP lease and check two clients sharing one outside address. | [Diagram](labs/06-dhcp-relay-and-nat-pat/SUMMARY.md) · [Write-up](labs/06-dhcp-relay-and-nat-pat/README.md) |
| **07 · Switch security and SSH** | Test port security, DHCP snooping, Dynamic ARP Inspection and SSH access. | [Diagram](labs/07-switch-security-and-ssh/SUMMARY.md) · [Write-up](labs/07-switch-security-and-ssh/README.md) |
| **08 · Enterprise capstone** | Connect two offices through a redundant core in Jeremy’s IT Lab Mega Lab. | [Diagram](labs/08-enterprise-network-capstone/SUMMARY.md) · [Write-up](labs/08-enterprise-network-capstone/README.md) |

## How to read the results

These are training simulations. Ping counts describe the specific tests shown. Switch and routing tables show device state at the time of each check. In Lab 08, I separate the saved assessment screenshots from my later score and identify the two unresolved ACL items.

Labs 01–07 include `.pkt` projects. Lab 08 includes a guided `.pka` activity. Open either type in Cisco Packet Tracer.

### A few useful terms

- **Router:** Connects different networks.
- **Switch:** Connects devices within a local network.
- **VLAN:** A way to make separate logical networks on switches.
- **Ping:** A quick test of whether one device can reach another.


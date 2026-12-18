# Lab 08 — Enterprise network capstone

**Cisco Packet Tracer · Jeremy’s IT Lab Mega Lab · December 3, 2026**

I configured a two-office network in a guided, untimed activity. I used references and made corrections as I worked. The checks below follow traffic from the edge router to the server network and show where an access control test remained unresolved.

[Plain-language summary](SUMMARY.md) · [Packet Tracer activity (.pka)](./CCNA_Mega_Lab__Jeremy_s_IT_Lab__PART_9_COMPLETE.pka) · [Verification](#verification) · [Assessment screenshots](#assessment)

## Topology

![Two simulated WAN links reach R1. CSW1 and CSW2 connect to both distribution switches in each office. Each access switch has two uplinks. WLC1 is in Office A and SRV1 is in Office B.](topology.svg)

[Open the full-size diagram](topology.svg)

I used VLANs, 802.1Q trunks, VTP, spanning tree and EtherChannel at the campus switches. Each office has a pair of multilayer switches for inter-VLAN routing and HSRPv2 gateways. The core switches share a routed EtherChannel. R1 connects to both core switches and to two simulated WAN links.

I also configured static and floating routes, IPv6, DHCP relay and NAT/PAT. At the access layer I worked with port security, DHCP snooping, Dynamic ARP Inspection and SSH. On WLC1 I mapped a wireless LAN to a VLAN. I checked device state after each section and saved the results below.

## Verification

These are selected lines from my lab sessions. I trimmed unrelated rows and aligned the columns for readability. Each check describes the network at that stage of the activity.

### OSPF paths to the server network

I checked the neighbor table and then the route to the Office B server subnet. Two **FULL** neighbors showed that R1 had formed adjacencies. Two next hops with the same cost showed that R1 had installed both paths to `10.5.0.0/24`.

**R1 · `show ip ospf neighbor`**

```text
10.0.0.78    0   FULL/  -    00:00:35    10.0.0.38    GigabitEthernet0/1
10.0.0.77    0   FULL/  -    00:00:32    10.0.0.34    GigabitEthernet0/0
```

**R1 · `show ip route ospf`**

```text
O       10.5.0.0 [110/3] via 10.0.0.34, 00:05:31, GigabitEthernet0/0
                 [110/3] via 10.0.0.38, 00:05:31, GigabitEthernet0/1
```

The route entries show equal-cost multipath (ECMP). The routing table alone cannot show how much traffic used each path.

### HSRPv2 on VLAN 30

The first brief check on DSW-B1 showed `Speak` and an unknown standby router. I checked both switches again with `show standby`. They agreed on virtual gateway `10.5.0.1`, with DSW-B2 active and DSW-B1 on standby.

**DSW-B1 · selected lines**

```text
Vlan30 - Group 4 (version 2)
  State is Standby
  Virtual IP address is 10.5.0.1
  Active router is 10.5.0.3
  Standby router is local
  Priority 100 (default 100)
```

**DSW-B2 · selected lines**

```text
Vlan30 - Group 4 (version 2)
  State is Active
  Virtual IP address is 10.5.0.1
  Active router is local
  Standby router is 10.5.0.2
  Priority 105 (configured 105)
```

This check established the gateway roles. I did not measure gateway failover time.

### IP services

| Check | What I observed |
| --- | --- |
| Server reachability | PC1 received 3/4 replies from SRV1 on the first service test and 4/4 on the repeat. |
| DNS | SRV1 answered the lookup for `jeremysitlab.com` with `66.235.200.145` in the simulation. |
| NAT/PAT | R1 showed ICMP translations for client `10.1.0.11` and a static mapping for SRV1. |
| NTP | CSW1 initially reported stratum 16 and no reference clock. A later check showed CSW1 synchronized to R1. R1 was using its local reference clock. |
| Syslog | [SRV1’s log](evidence/srv1-syslog.webp) shows ten entries, including one from R1 at `10.0.0.33`. The message text is truncated in the capture. |
| SNMP | I recorded a GET response of `R1` for `sysName` in the GUI. That check covers polling only. |

**PC1 · repeat ping and DNS lookup**

```text
C:\>ping 10.5.0.4

Pinging 10.5.0.4 with 32 bytes of data:

Reply from 10.5.0.4: bytes=32 time<1ms TTL=125
Reply from 10.5.0.4: bytes=32 time<1ms TTL=125
Reply from 10.5.0.4: bytes=32 time<1ms TTL=125
Reply from 10.5.0.4: bytes=32 time<1ms TTL=125

Ping statistics for 10.5.0.4:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

C:\>nslookup jeremysitlab.com

Server: [10.5.0.4]
Address:  10.5.0.4

Non-authoritative answer:
Name:   jeremysitlab.com
Address:   66.235.200.145
```

**R1 · `show ip nat translations`**

```text
Pro  Inside global     Inside local       Outside local      Outside global
icmp 203.0.113.113:1   10.5.0.4:1         172.253.62.100:1   172.253.62.100:1
icmp 203.0.113.201:17  10.1.0.11:17       66.235.200.145:17  66.235.200.145:17
---  203.0.113.113     10.5.0.4           ---                ---
```

**Time synchronization · selected `show ntp status` results**

| Device | Check | Clock state | Stratum | Reference |
| --- | --- | --- | ---: | --- |
| CSW1 | Initial | Unsynchronized | 16 | None |
| R1 | Follow-up | Synchronized | 5 | `127.127.1.1` |
| CSW1 | Follow-up | Synchronized | 6 | `10.0.0.33` |

The follow-up shows that CSW1 followed R1’s local clock. External time synchronization remains unverified.

### Open ACL checks

I defined `OfficeA_to_OfficeB` to allow ICMP from `10.1.0.0/24` to `10.3.0.0/24` and deny other IP traffic between those subnets. Both distribution switches listed the rules. On DSW-A1 I entered the inbound command under VLAN 10 and saved the configuration. I then checked the live interface state on both switches.

**DSW-A1 · configuration attempt and save**

```text
DSW-A1(config)#interface vlan 10
DSW-A1(config-if)#ip access-group OfficeA_to_OfficeB in
DSW-A1(config-if)#end

DSW-A1#cop run sta
Destination filename [startup-config]?
Building configuration...
[OK]
```

**DSW-A1 · ACL definition and VLAN 10**

```text
DSW-A1#show ip access-lists OfficeA_to_OfficeB
Extended IP access list OfficeA_to_OfficeB
    permit icmp 10.1.0.0 0.0.0.255 10.3.0.0 0.0.0.255
    deny ip 10.1.0.0 0.0.0.255 10.3.0.0 0.0.0.255
    permit ip any any (66 match(es))

DSW-A1#show ip interface vlan 10
Vlan10 is up, line protocol is up
  Internet address is 10.1.0.2/24
  Outgoing access list is not set
  Inbound  access list is not set
```

**DSW-A2 · ACL definition and VLAN 10**

```text
DSW-A2#show ip access-lists OfficeA_to_OfficeB
Extended IP access list OfficeA_to_OfficeB
    permit icmp 10.1.0.0 0.0.0.255 10.3.0.0 0.0.0.255
    deny ip 10.1.0.0 0.0.0.255 10.3.0.0 0.0.0.255
    permit ip any any (68 match(es))

DSW-A2#show ip interface vlan 10
Vlan10 is up, line protocol is up
  Internet address is 10.1.0.3/24
  Outgoing access list is not set
  Inbound  access list is not set
```

Both VLAN interfaces were up. Both reported **no inbound access list**. The counters on the final permit rule alone cannot establish that VLAN 10 was enforcing this policy.

In this later security test, PC1 received **0/4 replies twice** from PC3 (`10.3.0.11`). PC1 also received **2/4, then 4/4** from SRV1. When PC1 tried to reach the simulated external host, `10.1.0.2` returned a host-unreachable message. The cause of the failed tests remains open.

**Next check.** I would verify routing in both directions and the inbound binding on each VLAN 10 interface. Then I would compare a ping with a TCP connection to a known listening service on the same host and check which rule counters change.

## Assessment

The two screenshots capture the same **1,750/1,753** checkpoint. At that point Packet Tracer flagged the two ACL entries and the wireless controller’s dynamic-interface DHCP server setting.

[![Packet Tracer assessment showing 1,750 of 1,753 points and the two incorrect OfficeA_to_OfficeB entries on DSW-A1 and DSW-A2.](evidence/assessment-acl.png)](evidence/assessment-acl.png)

[Open the ACL assessment](evidence/assessment-acl.png) · [Open the WLC1 DHCP assessment](evidence/assessment-wireless.png)

After correcting the WLC1 DHCP server setting, I recorded **1,751/1,753**. That later score is self-reported. The two ACL items remain unresolved.

## What I took away

I now check a routing neighbor against an installed route, a gateway against its peer and an ACL definition against its interface. Each pair answers a different troubleshooting question.

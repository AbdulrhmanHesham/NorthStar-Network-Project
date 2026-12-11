# NorthStar Logistics: Multi-Site Network Project

A Cisco Packet Tracer project that connects a headquarters and two branch offices over a serial WAN, with redundancy at HQ and layered security across the network.

![Topology](docs/screenshots/Topology.png)

## Overview

NorthStar Logistics has a headquarters (HQ), Branch A (Sales) and Branch B (Warehouse). HQ uses a dual-core, dual-edge design for high availability. Each branch connects to HQ over a serial link. A simulated ISP provides internet access through NAT.

## Technologies

| Technology | Implementation |
|---|---|
| VLANs | Staff, Finance, Servers, VoIP and Management at HQ. Staff, Guest and Management at the branches. Native VLAN 999 and blackhole VLAN 666. |
| EtherChannel | LACP bundles between the core switches and from each access switch to its core switch. |
| Spanning tree | Rapid PVST+, with root priorities matched to the HSRP active switch and a higher path cost on the backup uplinks. |
| HSRP | Version 2 on every HQ VLAN, with split active roles for load balancing. A separate HSRP group on the outside segment. |
| OSPF | Single area (Area 0) on all routers and the core switches. HQ-R1 originates the default route. |
| DHCP | Central server with relay for HQ and Branch A. Local pool on BB-R1 for Branch B. |
| NAT | PAT on both HQ edge routers. |
| SSH | Telnet disabled, local accounts with different privilege levels, VTY access limited to management subnets. |
| ACLs | Finance protection, guest internet-only access, and an anti-spoofing ACL on the ISP-facing interface. |
| Switch security | Port security (sticky MAC), PortFast, BPDU guard, and unused ports shut down in a blackhole VLAN. |

## Topology summary

- **HQ core:** HQ-SW1 and HQ-SW2 (Layer 3 switches) joined by an EtherChannel, with routed /30 links to both edge routers.
- **HQ access:** HQ-AS1 and HQ-AS2, each with an EtherChannel to one core switch and a backup trunk to the other.
- **HQ edge:** HQ-R1 and HQ-R2 on a shared outside segment (209.165.200.224/27), HSRP virtual IP 209.165.200.226.
- **WAN:** HQ-R1 to BA-R1 (Branch A) and HQ-R2 to BB-R1 (Branch B), both serial.
- **Branches:** one router and one switch each, using router-on-a-stick.
- **ISP:** one router and one switch, with loopback 8.8.8.8 as a test target.

## Addressing

| Site | VLAN | Name | Subnet | Gateway |
|---|---|---|---|---|
| HQ | 10 | Staff | 10.1.10.0/24 | 10.1.10.1 (HSRP) |
| HQ | 20 | Finance | 10.1.20.0/24 | 10.1.20.1 (HSRP) |
| HQ | 30 | Servers | 10.1.30.0/24 | 10.1.30.1 (HSRP) |
| HQ | 40 | VoIP | 10.1.40.0/24 | 10.1.40.1 (HSRP) |
| HQ | 99 | Management | 10.1.99.0/24 | 10.1.99.1 (HSRP) |
| Branch A | 10 / 20 / 99 | Staff / Guest / Management | 10.2.10.0, 10.2.20.0, 10.2.99.0 (/24) | 10.2.x.1 on BA-R1 |
| Branch B | 10 / 20 / 99 | Staff / Guest / Management | 10.3.10.0, 10.3.20.0, 10.3.99.0 (/24) | 10.3.x.1 on BB-R1 |

Link subnets: HQ core to edge 10.1.255.0/30, .4/30, .8/30, .12/30; WAN 10.2.255.0/30 (Branch A) and 10.3.255.0/30 (Branch B); outside segment 209.165.200.224/27.

Router IDs (loopbacks): HQ-R1 1.1.1.1, HQ-R2 2.2.2.2, HQ-SW1 3.3.3.3, HQ-SW2 4.4.4.4, BA-R1 5.5.5.5, BB-R1 6.6.6.6, ISP 8.8.8.8.

The full addressing and connection tables are in the PDF report.

## Design decisions

- **HSRP on the core switches.** The VLAN gateways live on the Layer 3 switches, so HSRP runs there. HQ-SW1 is active for VLANs 10, 30, 99 and HQ-SW2 for VLANs 20, 40.
- **One default-route source.** HQ-R1 is the only router that advertises the default route into OSPF. This avoids asymmetric return traffic with NAT. HQ-R2 is a manual backup.
- **PAT on each router's own address.** It works whichever router carries the traffic.
- **ACLs near the source.** Unwanted traffic is dropped early, and inbound ACLs need no extra rules for return traffic except DHCP.
- **Two DHCP methods.** Relay for HQ and Branch A, local pool for Branch B, which keeps working during a WAN outage.

## Testing

Four failure scenarios were tested, each with before, during and after evidence:

| Test | Failure | Result |
|---|---|---|
| 1 | HQ-SW1 gateway shut down | HQ-SW2 became active for all VLANs, with one ping lost |
| 2 | Core EtherChannel (Po1) links down | Traffic continued over alternate paths |
| 3 | HQ-R1 internet link down | Default route lost, restored through manual failover to HQ-R2 |
| 4 | Serial link to Branch B down | OSPF neighbor lost, local DHCP and gateway still worked |

Other checks: SSH allowed from the management network and refused elsewhere, guests blocked from internal hosts, spoofed private source blocked by the anti-spoofing ACL, port security on access ports, and a rogue switch shut down by BPDU guard.

## Known Packet Tracer limitations

- No IP SLA, interface tracking, or `metric` / `metric-type` on `default-information originate`, so internet-exit failover is manual.
- No `modulus` option on `crypto key generate rsa`.
- Stale STP and EtherChannel state can appear after many changes or after reopening the file. Rebuild the bundle cleanly, bounce the port, or reload the device.
- The per-interface STP cost is only applied in per-VLAN form (`spanning-tree vlan <list> cost 100`).
- DHCP snooping and Dynamic ARP Inspection were tried and removed because they were unreliable in the simulator.

## Repository contents

```
.
├── README.md
├── NorthStar_Network_Project.pdf    Full report with tables, test log and troubleshooting record
├── northstar.pkt                    Packet Tracer project file
├── configs/                         Device running configs (optional)
└── docs/screenshots/                Topology and test screenshots
```

## How to use

1. Open the `.pkt` file in Cisco Packet Tracer (version 8.x or later recommended).
2. Wait a minute or two for spanning tree and OSPF to converge.
3. If the backup links (Fa0/24 on HQ-AS1 and HQ-AS2) show as forwarding, bounce them with `shutdown` and `no shutdown`.
4. Verify with `show ip ospf neighbor`, `show standby brief` and `show etherchannel summary`.
5. SSH to the devices from the Management PC (10.1.99.50), using the `admin` or `helpdesk` account.

## Credentials

This is a lab project. Change the account passwords before reusing any of these configurations outside a lab.

## Author

Add your name, course and institution here.

# ![CCNA Enterprise Network Lab · Cisco Packet Tracer](docs/images/readme-banner.png)

A Cisco Packet Tracer final project that models a multi-site enterprise network. Two branches use VLANs and router-on-a-stick, Router0 exchanges routes with four WAN peers over OSPF, and a separate LAN uses HSRP for gateway redundancy. The lab includes a simulated external server for testing access policies and PAT.

**Author** · Ahmed Monir Almassi

**Lab inventory** · 5 routers · 9 switches · 18 wired PCs · 1 server · 41 links

[Open the lab](#open-the-lab) · [View the topology](#network-design) · [Engineering notebook](docs/engineering-notebook.pdf) · [Validation checklist](docs/validation.md)

## Open the lab

1. Download the repository and open [enterprise-network.pkt](packet-tracer/enterprise-network.pkt) in Cisco Packet Tracer. The implementation guide identifies Packet Tracer **9.0.1** as its reference version.
2. Use **File → Save As** to create a working copy before making configuration or failover changes.
3. Start with the [validation checklist](docs/validation.md). Check the baseline first, then run one failover test at a time and restore the changed interface between tests.
4. For a rebuild, follow the [device-by-device IOS commands](configs/implementation-commands.txt) in module order. Supply your own lab credentials for the angle-bracket placeholders before applying any affected block.

The `.pkt` is the supplied simulator project and may retain lab-only device or service credentials. Keep it in an isolated Packet Tracer environment.

## Network design

![Packet Tracer topology showing the two branch LANs, Router0, the HSRP LAN, and Server0](docs/images/packet-tracer-topology.png)

*Packet Tracer topology from Figure 01 of the engineering notebook.*

| Area | Design |
| --- | --- |
| Branch LANs | IT (VLAN 10), HR (VLAN 20), and Sales (VLAN 30) at each site, with 802.1Q trunks, router-on-a-stick, and local DHCP pools. |
| Switching | Three LACP EtherChannels per branch. Rapid PVST+ manages redundant Layer 2 paths. End-device ports use sticky MAC port security and BPDU Guard. |
| WAN routing | Router0 connects to Router1–Router4 over four serial `/30` networks. OSPF process `10` runs in area `0`. |
| Gateway redundancy | Router1 and Router2 use HSRPv2 group `1` with virtual gateway `192.168.1.254` and non-overlapping DHCP scopes. |
| Server and access policies | Router0 performs PAT toward Server0 (`209.165.200.100`). Inbound extended ACLs on branch VLAN subinterfaces filter selected HTTP, HTTPS, FTP, and ICMP traffic to that host. |
| Management | SSHv2 with local VTY authentication is demonstrated on Router4. |

See [architecture and addressing](docs/architecture.md) for the subnet plan, serial interfaces, port-channel assignments, and ACL matrix.

## Demonstrated results

- Router0 formed four `FULL` OSPF adjacencies and learned two equal-cost paths to the shared HSRP LAN.
- PC2 reached Server0 and logged into FTP. PC1 loaded the HTTP page, while its FTP and ICMP tests were denied. Router4 recorded ACL matches and Router0 showed active PAT translations.
- Switch4 kept `Po1` operational when one member went down. Router2 took over the HSRP active role after Router1's LAN interface shut down, and Router1 recovered the role after restoration.

These results come from the supplied notebook screenshots. The [validation checklist](docs/validation.md) records the tested devices, limits of the evidence, and cases still open, including HTTPS and right-branch ACL tests.

## Project files

| File | Contents |
| --- | --- |
| [Packet Tracer lab](packet-tracer/enterprise-network.pkt) | Topology, devices, and saved simulator state. |
| [Engineering notebook](docs/engineering-notebook.pdf) | 32 pages of design, IOS examples, troubleshooting, and screenshot evidence. The published copy masks a visible lab password in Figure 18-A. |
| [Implementation commands](configs/implementation-commands.txt) | Ordered IOS blocks, physical inventory, and test procedures, with credential placeholders. |
| [Architecture and addressing](docs/architecture.md) | Device roles, IP plan, switching, and traffic policy. |
| [Validation checklist](docs/validation.md) | Observations, verification commands, and open test cases. |

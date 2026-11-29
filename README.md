# ![CCNA Enterprise Network Lab · Cisco Packet Tracer](docs/images/readme-banner.png)

A Cisco Packet Tracer final project that models a multi-site enterprise network. Two branches use VLANs and router-on-a-stick, Router0 exchanges routes with four WAN peers over OSPF, and a separate LAN uses HSRP for gateway redundancy. The lab includes a simulated external server for testing access policies and PAT.

**Author** · Ahmed Monir Almassi

![Lab inventory with 5 routers, 9 switches, 18 wired PCs, 1 server, and 41 links](docs/images/lab-inventory.svg)

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="#open-the-lab"><strong>Open the lab ↗</strong></a><br>
      Load the <code>.pkt</code> and make a working copy.
    </td>
    <td width="50%" valign="top">
      <a href="#network-design"><strong>Explore the topology ↗</strong></a><br>
      Find the branches, WAN hub, and shared gateway.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/engineering-notebook.pdf"><strong>Read the engineering notebook ↗</strong></a><br>
      Review the design, IOS examples, and screenshots.
    </td>
    <td width="50%" valign="top">
      <a href="docs/validation.md"><strong>Run the validation checklist ↗</strong></a><br>
      Repeat baseline checks and failover tests.
    </td>
  </tr>
</table>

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

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>OSPF routing</strong><br>
      Router0 formed four <code>FULL</code> adjacencies and learned two equal-cost paths to the shared HSRP LAN.
    </td>
    <td width="50%" valign="top">
      <strong>Server access and PAT</strong><br>
      PC2 reached Server0 and logged into FTP. PC1 loaded HTTP while its FTP and ICMP attempts were denied. Router4 logged ACL matches and Router0 showed active PAT translations.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>LACP link resilience</strong><br>
      Switch4 kept <code>Po1</code> up after one member went down.
    </td>
    <td width="50%" valign="top">
      <strong>HSRP gateway failover</strong><br>
      Router2 became Active after Router1's LAN link went down. Router1 reclaimed the role when the link came back up.
    </td>
  </tr>
</table>

These results come from the supplied notebook screenshots. The [validation checklist](docs/validation.md) records the tested devices, limits of the evidence, and cases still open, including HTTPS and right-branch ACL tests.

## Project files

| File | Contents |
| --- | --- |
| [Packet Tracer lab](packet-tracer/enterprise-network.pkt) | Topology, devices, and saved simulator state. |
| [Engineering notebook](docs/engineering-notebook.pdf) | 32 pages of design, IOS examples, troubleshooting, and screenshot evidence. The published copy masks a visible lab password in Figure 18-A. |
| [Implementation commands](configs/implementation-commands.txt) | Ordered IOS blocks, physical inventory, and test procedures, with credential placeholders. |
| [Architecture and addressing](docs/architecture.md) | Device roles, IP plan, switching, and traffic policy. |
| [Validation checklist](docs/validation.md) | Observations, verification commands, and open test cases. |

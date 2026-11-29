# Lab validation

The [engineering notebook](engineering-notebook.pdf) records observations from the supplied Packet Tracer screenshots. The evidence covers the devices and tests below. The repository preparation did not include a fresh simulator run.

## Evidence summary

| Feature | Observation | Notebook evidence |
| --- | --- | --- |
| Topology and VLANs | The logical topology displays the connected lab. Switch2 shows its VLAN assignments and Switch5 shows branch trunks. | Figures 01–03 |
| LACP, STP, and access ports | Switch4 shows LACP bundles in use. Switch6 shows its Rapid PVST+ root path. Switch2 shows sticky MAC entries and zero violations at capture time. | Figures 04–06 |
| Interface state | Router0's four serial interfaces and server-facing interface were up/up. Router4's three VLAN subinterfaces were up/up. | Figures 07–08 |
| DHCP and HSRP | Router4 showed six DHCP bindings. Router1 was Active and Router2 was Standby in HSRP group `1`. | Figures 09–10 |
| OSPF and server IP | Router0 had four `FULL` neighbors and two equal-cost routes to `192.168.1.0/24`. Server0 showed its planned static address and gateway. | Figures 11–12 |
| Server reachability | PC2 reached its gateway with four replies, reached Server0 with three of four initial replies, and successfully authenticated to FTP. PC1 loaded HTTP and its FTP and ICMP attempts failed. | Figures 13–15 |
| ACL and PAT | Router4 recorded ACL `100` matches. Router0 showed active TCP PAT mappings using `209.165.200.1`. | Figures 16–17 |
| SSH | PC2 established an SSHv2 session to Router4 at `192.168.10.1`. | Figures 18-A and 18-B |
| LACP member failure | With Switch4 `Fa0/1` down, `Fa0/2` remained bundled, `Po1` stayed up, and PC2 received four replies from its gateway during the documented test. Both members were bundled after restoration. | Figures 19-A to 19-C |
| HSRP gateway failure | Router2 took the Active role after Router1's LAN interface failed. Router1 regained Active and its OSPF adjacency after restoration. The PC12 ping capture has no confirmed timing relative to the HSRP transition. | Figures 20-A to 20-D |

## Baseline checks

| Where | Commands or actions | What to look for |
| --- | --- | --- |
| Switch2 or Switch6 | `show vlan brief`, `show port-security interface fa0/20` | Correct access VLANs and one sticky MAC where learned. |
| Switch4 or Switch5 | `show interfaces trunk`, `show etherchannel summary`, `show spanning-tree vlan 10` | VLANs `10,20,30` on trunks, expected bundling, and the intended root or port roles. |
| Router0 | `show ip interface brief`, `show ip ospf neighbor`, `show ip route ospf` | Four serial links up/up, four `FULL` neighbors, and learned branch routes. |
| Router4 and Router3 | `show ip dhcp binding`, `show access-lists` | Leases in the correct branch pools and ACL counters that correspond to test traffic. |
| Router1 and Router2 | `show standby brief`, `show ip ospf neighbor` | Router1 Active and Router2 Standby for virtual IP `192.168.1.254` at baseline. |
| PC2 and Router0 | Load or connect to an allowed service on Server0, then run `show ip nat translations` on Router0 while the session is active. | A translation from the client address to `209.165.200.1`. |

For the known left-branch behavior, use PC2 (VLAN 10) for gateway ping and FTP and PC1 (VLAN 20) for HTTP, FTP, and ICMP. When checking a denial, confirm the same service responds from a permitted client and observe the relevant ACL counter. All addresses and tests are for devices inside Packet Tracer.

To repeat the documented failovers, shut down Switch4 `Fa0/1` and verify `Po1` and PC2's gateway reachability. Restore `Fa0/1`, then test HSRP separately by shutting down Router1 `Gi0/0/0`, observing Router2's role, and restoring Router1. Record the before, failure, and recovery states. Collect client traffic during the transition if you need to measure disruption.

## Open test cases

| Case | How to verify |
| --- | --- |
| Inter-VLAN and inter-site reachability | Get current client IPs, then ping PC1 and PC8 from PC2. |
| Right-branch and VLAN 30 policy | Test the protocols in the [server policy matrix](architecture.md#server-access-policy) from each relevant VLAN. Record passes, denials, and ACL counters. |
| HTTPS | Browse to `https://209.165.200.100` from a permitted VLAN and separately verify a denied VLAN. |
| Complete port-channel failure | In a working copy, take `Po1` down, verify the alternate STP path and client connectivity, then restore the channel. |
| OSPF WAN failover | In a working copy, take down Router1 `S0/2/0`, check Router1's alternate OSPF route via Router2 and client reachability, then restore the link. |
| Persistence across the lab | Save each changed device configuration and the `.pkt`, then reopen the working copy and verify the changes. |

The notebook's DHCP exclusions and the captured exclusion counter differ. Check Router4's running configuration before interpreting the counter. The first PC2-to-Server0 ping lost one packet, and its cause remains undetermined.

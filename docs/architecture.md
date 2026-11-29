# Architecture and addressing

Router0 is the WAN hub and the PAT boundary. Router4 and Router3 serve the left and right branch LANs. Router1 and Router2 share an Ethernet LAN through Switch0 and Switch1 while each maintains a serial link to Router0. Switch8 connects Server0 to Router0's server-facing interface.

```mermaid
flowchart LR
    Left[Left branch switches] --- R4[Router4]
    R4 ---|Serial| R0[Router0 · OSPF and PAT]
    R0 ---|Serial| R3[Router3]
    R3 --- Right[Right branch switches]
    R0 ---|Serial| R1[Router1]
    R0 ---|Serial| R2[Router2]
    R1 --- Shared[Shared HSRP LAN · 192.168.1.254]
    R2 --- Shared
    R0 --- SW8[Switch8] --- Server[Server0 · 209.165.200.100]
```

## LAN addressing

| Segment | VLAN | IPv4 subnet | Default gateway | Router |
| --- | --- | --- | --- | --- |
| Left IT | 10 | `192.168.10.0/24` | `192.168.10.1` | Router4 |
| Left HR | 20 | `192.168.20.0/24` | `192.168.20.1` | Router4 |
| Left Sales | 30 | `192.168.30.0/24` | `192.168.30.1` | Router4 |
| Right IT | 10 | `172.16.10.0/24` | `172.16.10.1` | Router3 |
| Right HR | 20 | `172.16.20.0/24` | `172.16.20.1` | Router3 |
| Right Sales | 30 | `172.16.30.0/24` | `172.16.30.1` | Router3 |
| HSRP LAN | 1 | `192.168.1.0/24` | `192.168.1.254` (virtual) | Router1 and Router2 |
| Server LAN | 1 | `209.165.200.0/24` | `209.165.200.1` | Router0 |

Router1 uses `192.168.1.1`, priority `110`, and a DHCP pool of `192.168.1.20`–`192.168.1.119`. Router2 uses `192.168.1.3`, priority `100`, and a DHCP pool of `192.168.1.120`–`192.168.1.219`. Both routers are in HSRPv2 group `1`, advertise the same virtual gateway to DHCP clients, and use preemption. Router1's LAN-interface failure was tested. HSRP WAN-interface tracking is outside the documented design.

Server0 uses the static address `209.165.200.100/24`. The public-looking IPv4 addresses belong to the simulation topology. The lab has no live ISP link. The topology also shows `10.10.10.0/24`, `20.20.20.0/24`, and three unconnected laptops. The implemented subnet and device tests exclude these items.

## WAN and OSPF

| Serial subnet | Router0 interface and address | Peer interface and address | DCE |
| --- | --- | --- | --- |
| `1.1.1.0/30` | `S0/1/0` · `1.1.1.1` | Router4 `S0/1/0` · `1.1.1.2` | Router4 |
| `2.2.2.0/30` | `S0/1/1` · `2.2.2.1` | Router3 `S0/1/1` · `2.2.2.2` | Router0 |
| `3.3.3.0/30` | `S0/2/0` · `3.3.3.1` | Router1 `S0/2/0` · `3.3.3.2` | Router0 |
| `4.4.4.0/30` | `S0/2/1` · `4.4.4.1` | Router2 `S0/2/1` · `4.4.4.2` | Router0 |

The implementation plan assigns `clock rate 2000000` to the DCE ends. OSPF process `10`, area `0`, forms neighbors over the four serial links and over the shared Router1–Router2 LAN. Branch client VLANs and the server segment use passive OSPF interfaces.

## Branch switching

| Channel | Members at both ends | Left branch | Right branch |
| --- | --- | --- | --- |
| `Po1` | `Fa0/1–2` | Switch4 ↔ Switch2 | Switch5 ↔ Switch6 |
| `Po2` | `Fa0/3–4` | Switch4 ↔ Switch3 | Switch5 ↔ Switch7 |
| `Po3` | `Fa0/5–6` | Switch2 ↔ Switch3 | Switch6 ↔ Switch7 |

The branch port channels carry VLANs `10,20,30`. The router-facing trunk on each distribution switch uses `Gi0/1`. Switch4 and Switch5 are the Rapid PVST+ roots at priority `4096`. Switch2 and Switch6 have backup priority `8192`. The [engineering notebook](engineering-notebook.pdf) lists every physical link on page 32.

## Server access policy

The matrix describes intended ACL behavior toward Server0. ACL `100` is applied inbound on Router4's VLAN subinterfaces and ACL `101` on Router3's. Router0's separate ACL `1` selects inside sources for PAT, which overloads the server-facing address `209.165.200.1`.

| Source | HTTP (80) | HTTPS (443) | FTP (20/21) | ICMP |
| --- | --- | --- | --- | --- |
| VLAN 10 (IT) | Deny | Deny | Permit | Permit |
| VLAN 20 (HR) | Permit | Permit | Deny | Deny |
| VLAN 30 (Sales) | Deny | Deny | Deny | Permit |
| Shared HSRP LAN | Permit | Permit | Permit | Permit |

Branch ACLs end with `permit ip any any` for traffic outside the listed denials. The [validation checklist](validation.md) identifies which traffic cases appeared in the notebook evidence.

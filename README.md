# EIGRP Dynamic Routing, Network Redundancy and Failover

## Project overview
This Cisco Packet Tracer home lab demonstrates the implementation and verification of Enhanced Interior Gateway Routing Protocol (EIGRP) in a redundant three-router IPv4 network. The lab tests end-to-end connectivity, dynamic route selection, link failure recovery and restoration of the preferred path.

## Network topology

```mermaid
graph TD
 R1 ---|10.0.12.0/30| R2
 R1 ---|10.0.13.0/30| R3
 R2 ---|10.0.23.0/30| R3
 R2 ---|192.168.20.0/24| PC0
 R3 ---|192.168.30.0/24| PC1
```

## IPv4 addressing

| Device | Interface | IP address | Prefix |
|---|---|---|---|
| R1 | G0/0 | 10.0.12.1 | /30 |
| R1 | G0/1 | 10.0.13.1 | /30 |
| R2 | G0/0 | 10.0.23.1 | /30 |
| R2 | G0/1 | 10.0.12.2 | /30 |
| R2 | G0/2 | 192.168.20.1 | /24 |
| R3 | G0/0 | 10.0.13.2 | /30 |
| R3 | G0/1 | 10.0.23.2 | /30 |
| R3 | G0/2 | 192.168.30.1 | /24 |
| PC0 | Fa0 | 192.168.20.10 | /24 |
| PC1 | Fa0 | 192.168.30.10 | /24 |

Default gateways: PC0 — 192.168.20.1; PC1 — 192.168.30.1.

## EIGRP implementation
- Configured EIGRP autonomous system (AS) 100 on all three routers.
- Enabled EIGRP on the relevant IPv4 networks.
- Configured LAN-facing G0/2 interfaces on R2 and R3 as passive interfaces to prevent unnecessary EIGRP neighbor formation while retaining LAN advertisements.
- Verified that automatic summarization was disabled and each router established two neighbor relationships under normal conditions.
- Verified internal EIGRP administrative distance of 90 and default metric weights using bandwidth and delay.

## Verification commands

```text
show ip interface brief
show ip protocols
show ip eigrp neighbors
show ip route
```

Host connectivity was tested using `ping` and `tracert` in both directions.

## Routing and failover results

| Test | Observed result |
|---|---|
| Normal connectivity | PC0 reached PC1 with 4/4 successful ping replies. |
| Preferred route | R2 learned 192.168.30.0/24 via 10.0.23.2 with AD/metric [90/5376]. |
| Reverse route | R3 learned 192.168.20.0/24 via 10.0.23.1 with AD/metric [90/5376]. |
| Equal-cost routing | R1 installed two equal-metric routes to 10.0.23.0/30, each with metric 3072. |
| Link failure | The direct R2–R3 link was taken down. Traffic was rerouted through R1; three of four ping requests succeeded during the recorded test. |
| Restoration | The direct R2–R3 link returned, the preferred route was restored with metric 5376, and PC0 received 4/4 ping replies. |

### Path comparison

| State | Traffic path | Traceroute entries |
|---|---|---|
| Normal | PC0 → R2 → R3 → PC1 | 3 |
| Link failure | PC0 → R2 → R1 → R3 → PC1 | 4 |
| Restored | PC0 → R2 → R3 → PC1 | 3 |

EIGRP selects the best path based on its composite metric rather than hop count alone. In this topology, the direct route is preferred under normal conditions. The alternate path provides redundancy when the direct link fails. The observed packet loss during testing shows that failover was not demonstrated to be lossless; convergence time was not measured.

## Project evidence
The [Screenshots](./Screenshots/) directory contains 16 screenshots documenting the topology, router protocol settings, neighbor tables, routing tables, connectivity tests, link failure, failover and restoration.

The Cisco Packet Tracer project file is included in the main project directory and can be opened using Cisco Packet Tracer to reproduce the lab.

## Technical skills demonstrated
- IPv4 addressing and subnetting
- Cisco IOS command-line configuration and verification
- EIGRP dynamic routing and neighbor relationships
- Passive interface configuration
- Routing table and metric interpretation
- Equal-cost routing verification
- Network redundancy and failover testing
- ICMP connectivity testing and traceroute analysis
- Technical documentation and troubleshooting

## Tools
Cisco Packet Tracer | Cisco IOS CLI | IPv4 | EIGRP

## Conclusion
This simulated lab demonstrates how dynamic routing can maintain network reachability through an alternate path following a link failure and restore the preferred path when connectivity returns.

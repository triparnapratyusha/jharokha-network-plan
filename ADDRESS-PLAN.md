# Task 2: VPC Network and Subnet Plan

## Cloud aggregate and VPCs

| Network | Region | CIDR |
|---|---|---|
| prod | in-west-1 | `10.40.0.0/16` |
| dr | in-south-1 | `10.41.0.0/16` |
| staging | in-west-1 | `10.42.0.0/17` |
| shared | in-west-1 | `10.42.128.0/20` |

Cloud aggregate: `10.40.0.0/14` (10.40.0.0–10.43.255.255). It contains all four VPCs and does not overlap any existing, reserved, retired or planned network.

## Tier blocks and subnet address plan

| VPC | Tier | Tier block | Subnet | Zone | Subnet CIDR | Usable IPs | Needed IPs | Peak hosts |
|---|---|---|---|---|---:|---:|---:|---:|
| prod | public | `10.40.0.0/24` | prod-public-a | a | `10.40.0.0/26` | 59 | 52 | 40 |
| prod | public | `10.40.0.0/24` | prod-public-b | b | `10.40.0.64/26` | 59 | 52 | 40 |
| prod | public | `10.40.0.0/24` | prod-public-c | c | `10.40.0.128/26` | 59 | 52 | 40 |
| prod | app | `10.40.16.0/20` | prod-app-a | a | `10.40.16.0/22` | 1019 | 533 | 410 |
| prod | app | `10.40.16.0/20` | prod-app-b | b | `10.40.20.0/22` | 1019 | 533 | 410 |
| prod | app | `10.40.16.0/20` | prod-app-c | c | `10.40.24.0/22` | 1019 | 533 | 410 |
| prod | data | `10.40.32.0/25` | prod-data-a | a | `10.40.32.0/27` | 27 | 24 | 18 |
| prod | data | `10.40.32.0/25` | prod-data-b | b | `10.40.32.32/27` | 27 | 24 | 18 |
| prod | data | `10.40.32.0/25` | prod-data-c | c | `10.40.32.64/27` | 27 | 24 | 18 |
| dr | public | `10.41.0.0/26` | dr-public-a | a | `10.41.0.0/27` | 27 | 26 | 20 |
| dr | public | `10.41.0.0/26` | dr-public-b | b | `10.41.0.32/27` | 27 | 26 | 20 |
| dr | app | `10.41.4.0/22` | dr-app-a | a | `10.41.4.0/23` | 507 | 253 | 194 |
| dr | app | `10.41.4.0/22` | dr-app-b | b | `10.41.6.0/23` | 507 | 253 | 194 |
| dr | data | `10.41.8.0/26` | dr-data-a | a | `10.41.8.0/27` | 27 | 24 | 18 |
| dr | data | `10.41.8.0/26` | dr-data-b | b | `10.41.8.32/27` | 27 | 24 | 18 |
| staging | public | `10.42.0.0/27` | staging-public-a | a | `10.42.0.0/28` | 11 | 11 | 8 |
| staging | public | `10.42.0.0/27` | staging-public-b | b | `10.42.0.16/28` | 11 | 11 | 8 |
| staging | app | `10.42.4.0/24` | staging-app-a | a | `10.42.4.0/25` | 123 | 78 | 60 |
| staging | app | `10.42.4.0/24` | staging-app-b | b | `10.42.4.128/25` | 123 | 78 | 60 |
| staging | data | `10.42.8.0/27` | staging-data-a | a | `10.42.8.0/28` | 11 | 8 | 6 |
| staging | data | `10.42.8.0/27` | staging-data-b | b | `10.42.8.16/28` | 11 | 8 | 6 |
| shared | public | `10.42.128.0/27` | shared-public-a | a | `10.42.128.0/28` | 11 | 6 | 4 |
| shared | public | `10.42.128.0/27` | shared-public-b | b | `10.42.128.16/28` | 11 | 6 | 4 |
| shared | vpn | `10.42.132.0/26` | shared-vpn-a | a | `10.42.132.0/27` | 27 | 12 | 9 |
| shared | vpn | `10.42.132.0/26` | shared-vpn-b | b | `10.42.132.32/27` | 27 | 12 | 9 |
| shared | tools | `10.42.136.0/23` | shared-tools-a | a | `10.42.136.0/24` | 251 | 156 | 120 |
| shared | tools | `10.42.136.0/23` | shared-tools-b | b | `10.42.137.0/24` | 251 | 156 | 120 |

### Sizing method

For every subnet, required usable capacity is `ceil(peak hosts × 1.3)`. The cloud provider reserves five addresses, so usable capacity is `2^(32 − prefix) − 5`. The selected prefix is the smallest allowed block that meets the requirement.

### Free production space

The production VPC is `10.40.0.0/16`. The three tier blocks currently occupy `10.40.0.0/24`, `10.40.16.0/20` and `10.40.32.0/25`. Each production tier block has one unused subnet slot for a fourth zone: one /26 in public (64 total, 59 usable), one /22 in app (1,024 total, 1,019 usable), and one /27 in data (32 total, 27 usable). That is 1,120 unallocated addresses in the tier blocks, with 1,105 provider-usable addresses across those three future subnet slots.

## Routing and security explanation

The public subnets use an Internet Gateway (`igw`) because they host internet-facing load balancers and NAT gateways. Private application subnets use NAT gateways for outbound internet access; production and DR use the NAT gateway in the same availability zone so a zone failure does not make another zone dependent on the failed zone. Data subnets have no default route, so they cannot initiate internet-bound traffic. The Transit Gateway (`tgw`) carries only the explicitly listed office, VPN, shared-tools and monitoring routes. Production payments traffic uses the dedicated payments private connection (`pcx-payments`), not the general Transit Gateway or internet. Production and DR data tiers replicate through `peer-prod-dr`; the peering routes cover only the remote data-tier block.

## Growth

The growth projection applies 40% compound annual growth to the initial required usable-address demand (`ceil(peak × 1.3)`). The `staging-public-a` and `staging-public-b` subnets each start at 11 needed usable addresses in an 11-address /28, so they are already at capacity at Year 0 and exceed it in Year 1. They are therefore the first subnets to run out of room.

| Subnet | Usable capacity | Year 0 demand | Year 1 demand | Year 2 demand | Year 3 demand |
|---|---:|---:|---:|---:|---:|
| staging-public-a | 11 | 11 | 16 | 22 | 31 |
| staging-public-b | 11 | 11 | 16 | 22 | 31 |

A third region can be placed at `10.43.0.0/16` inside the existing `10.40.0.0/14` aggregate. It does not overlap the current production (`10.40.0.0/16`), DR (`10.41.0.0/16`), staging (`10.42.0.0/17`) or shared (`10.42.128.0/20`) VPCs, so no existing address needs to move.

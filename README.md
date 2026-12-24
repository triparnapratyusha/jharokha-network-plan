# Task 2: VPC Network and Subnet Plan

**Company:** Jharokha Tickets Pvt Ltd (fictional)  
**Field:** Cloud Computing  
**Design:** Four VPCs, two regions, 27 subnets, explicit route tables.

## Deliverables

- `network-plan.json` — complete VPC, tier-block, subnet and route-table plan.
- `existing-networks-normalised.csv` — all 16 existing network records in CIDR form.
- `ADDRESS-PLAN.md` — subnet sizing, address allocation, routing explanation and growth plan.
- `network-diagram.svg` — two-region network diagram.
- `tools/` and the original task inputs/templates — retained for reproducibility.

## Checker

Run this exact command from the repository root:

```bash
python tools/check_plan.py network-plan.json existing-networks-normalised.csv
```

Full checker output:

```text
PASS  N1   existing networks normalised: 16/16 rows match
PASS  A1   cloud_aggregate 10.40.0.0/14 is a free private /14
PASS  A2   VPC names, regions and sizes are as required
PASS  A3   VPCs sit inside the aggregate without overlaps
PASS  S1   all 27 required subnets present
PASS  S2   subnets sit inside their VPC and tier block
PASS  S3   no two subnets overlap
PASS  S4   every subnet is big enough and not oversized
PASS  R1   every subnet has exactly one route table
PASS  R2   route targets exist in their VPC
PASS  R3   route destinations are valid
PASS  F01  prod-public-* -> internet : igw
PASS  F02  prod-app-* -> internet : nat-same-zone
PASS  F03  prod-data-* -> internet : no-route
PASS  F04  prod-app-* -> EX01 : tgw
PASS  F05  prod-app-* -> EX04 : tgw
PASS  F06  prod-app-* -> EX05 : pcx-payments
PASS  F07  staging-app-* -> EX05 : no-private-path
PASS  F08  prod-data-* -> tier:dr/data : peer-prod-dr
PASS  F09  dr-data-* -> tier:prod/data : peer-prod-dr
PASS  F10  prod-app-* -> tier:dr/data : no-private-path
PASS  F11  prod-data-* -> tier:dr/app : no-private-path
PASS  F12  staging-app-* -> vpc:prod : no-private-path
PASS  F13  staging-app-* -> vpc:dr : no-private-path
PASS  F14  shared-tools-* -> vpc:prod : tgw
PASS  F15  shared-tools-* -> vpc:dr : tgw
PASS  F16  shared-tools-* -> vpc:staging : tgw
PASS  F17  prod-app-* -> tier:shared/tools : tgw
PASS  F18  staging-app-* -> tier:shared/tools : tgw
PASS  F19  dr-public-* -> internet : igw
PASS  F20  dr-app-* -> internet : nat-same-zone
PASS  F21  dr-app-* -> EX01 : tgw
PASS  F22  staging-app-* -> internet : nat-any
PASS  F23  staging-data-* -> internet : no-route
PASS  F24  prod-data-* -> EX02 : tgw
PASS  F25  shared-vpn-* -> EX03 : tgw
PASS  F26  shared-tools-* -> internet : nat-any
PASS  F27  shared-public-* -> internet : igw
RESULT: 38 checks, 38 PASS, 0 FAIL
```

## Answers to the five questions

### 1. Why can `10.0.0.0/14` not be the cloud aggregate?

`10.0.0.0/14` spans `10.0.0.0` through `10.3.255.255`. It overlaps `EX01` (Indore head office LAN, `10.0.0.0/16`) and `EX12` (the duplicate old spreadsheet record for the same `10.0.0.0/16` LAN). `EX10` (`10.0.128.0/17`, guest Wi-Fi) is also inside that office LAN range, so it is covered by the overlap. The aggregate would overlap three records: EX01 (Indore head office LAN), EX10 (Indore guest Wi-Fi, nested inside the office LAN) and EX12 (the duplicate old spreadsheet record for the same office LAN).

### 2. How were EX07, EX11 and EX15 converted?

- **EX07:** `10.64.17.9/12` is an interface address written with host bits. Applying the `/12` mask gives the network `10.64.0.0/12`. It remains in use for planning because the firewall continues routing it until 31 March 2027, despite being marked retired.
- **EX11:** The inclusive range `10.50.0.0–10.50.5.255` is represented exactly by `10.50.0.0/22` (through `10.50.3.255`) plus `10.50.4.0/23` (through `10.50.5.255`).
- **EX15:** The wildcard mask `0.0.3.255` is the inverse of subnet mask `255.255.252.0`, which is `/22`. Therefore the network is `10.20.0.0/22`.

### 3. Why is a /24 not enough for dr-app?

`ceil(194 × 1.3) = ceil(252.2) = 253` usable addresses are required. A `/24` contains 256 total addresses, but the provider reserves five, leaving only 251 usable addresses. A `/24` is short by two addresses. A `/23` contains 512 total and 507 usable addresses, so it is sufficient.

### 4. What if prod-app-b used nat-a instead of nat-b?

If zone a fails, the NAT gateway in zone a may become unavailable. Production app subnet b would then depend on a failed zone for outbound SMS and email API access, even though zone b is healthy. Using `nat-b` keeps the egress path in the same zone and avoids that cross-zone failure dependency.

### 5. Why does prod data route only the DR data tier block to peer-prod-dr?

The peering exists only for database replication and fail-back between the production and DR data tiers. Advertising the whole DR VPC would also give production data subnets a route to DR public and app tiers, violating least-privilege separation. The route is therefore limited to `10.41.8.0/26`, the DR data tier block.

## Important design notes

- `10.40.0.0/14` is the selected free private aggregate.
- Production and DR application subnets use same-zone NAT gateways.
- Staging has no route to production, DR or the payments partner.
- Data subnets have no default route to the internet.
- Production payments use `pcx-payments` only.
- The third region is reserved at `10.43.0.0/16`, inside the aggregate and outside all four current VPCs.

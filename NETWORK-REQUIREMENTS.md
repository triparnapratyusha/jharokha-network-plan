# Network requirements for the cloud move

**From:** Cloud lead, Jharokha Tickets Pvt Ltd (fictional)
**To:** Junior cloud engineer (you)
**Status:** Approved by the tech team on 20 November 2026

We are moving the whole ticketing platform into a proper public cloud setup: the servers in the Indore server room, and the ticket app that runs today in the quick 2025 test account. Before anyone creates a single server, we need an address plan. Once a network is built and servers are using it, changing its addresses means rebuilding almost everything, so we get it right on paper first.

You do not need a cloud account for this work. Everything here is a design on paper, checked by `tools/check_plan.py`.

---

## 1. Words we use

| Word | Meaning in this document |
| --- | --- |
| **Region** | A cloud location. We use two: `in-west-1` (Mumbai) and `in-south-1` (Hyderabad). |
| **Zone** | A separate data centre inside a region, called `a`, `b` or `c`. If one zone fails, the others keep running. |
| **VPC** | A private network in one region (a "virtual private cloud", called a virtual network by some providers). It has one CIDR block. |
| **Subnet** | A slice of a VPC's CIDR block. It lives in exactly one zone and belongs to one tier. |
| **Tier** | A group of subnets with the same job: `public`, `app`, `data`, and in the shared VPC also `vpn` and `tools`. |
| **Tier block** | One CIDR block inside a VPC that holds all subnets of one tier. It lets one route or firewall rule cover a whole tier. |
| **Route table** | A list of `destination → target` rules attached to one or more subnets. The most specific matching destination wins. |
| **Aggregate** | One CIDR block that contains all our VPCs. The office firewall gets this one route for "the cloud". |

## 2. The four VPCs

| VPC name | Region | Size | Zones | Tiers |
| --- | --- | --- | --- | --- |
| `prod` | `in-west-1` | exactly a /16 | a, b, c | public, app, data |
| `dr` (disaster recovery) | `in-south-1` | exactly a /16 | a, b | public, app, data |
| `staging` | `in-west-1` | a /17 or a /18 | a, b | public, app, data |
| `shared` | `in-west-1` | a /20, /21 or /22 | a, b | public, vpn, tools |

`capacity.csv` lists every environment, tier and zone, with the **peak number of addresses one subnet must hold**.

## 3. Address rules

- **A1.** Use only private address space (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12` or `192.168.0.0/16`.
- **A2.** All four VPCs must fit inside **one /14** block, the `cloud_aggregate`. The office firewall can hold only one route for the cloud.
- **A3.** The aggregate, and so every VPC, must not overlap **any** network in `existing-networks.csv`. That includes networks marked `retired`, `reserved` or `planned`. Read the notes column.
- **A4.** `existing-networks.csv` was put together from old spreadsheets, router configs and vendor forms. The `address_block` column uses several notations. Before you plan anything, write every row in clean CIDR form in `existing-networks-normalised.csv` (see section 7). Some rows need more than one CIDR block. Keep every row, even duplicates.

## 4. Subnet rules

- **S1.** Create exactly one subnet for each environment, tier and zone in `capacity.csv`, named `<env>-<tier>-<zone>`, for example `prod-app-b`. That is 27 subnets.
- **S2.** Every subnet sits inside its VPC and inside its tier block. Tier blocks do not overlap. Every CIDR must be a proper network address (no host bits set: `10.4.0.5/24` is not allowed).
- **S3.** No two subnets overlap.
- **S4. Sizing.** Our cloud provider keeps **5 addresses in every subnet** for itself (the first four and the last one), so a subnet of size /n has `2^(32−n) − 5` usable addresses. Every subnet must have at least `ceil(peak × 1.3)` usable addresses, where `peak` comes from `capacity.csv` and 1.3 is our growth allowance. The smallest subnet allowed is a /28. To avoid waste, a subnet may be **at most one size larger** than the smallest size that fits (for example, if a /24 is the smallest that fits, a /23 is allowed but a /22 is not).

## 5. Routing rules

Every subnet uses exactly one route table. A route table can be shared by several subnets of the **same VPC**.

Each VPC automatically has a **local route** for its own CIDR block. You do not write it, and you must not add routes to ranges inside your own VPC.

Targets you may use:

| Target | What it is | Where it exists |
| --- | --- | --- |
| `igw` | Internet gateway | Any VPC that has a public tier |
| `nat-a`, `nat-b`, `nat-c` | A NAT gateway in the **public** subnet of that zone. Lets private subnets reach the internet without being reachable from it. | Only in zones where the VPC has a public subnet |
| `tgw` | Transit hub. Connects the VPCs to each other and to the office VPN, the box-office VPN and the staff VPN. It forwards whatever it is given. | Every VPC |
| `peer-prod-dr` | Direct peering between prod and DR, used for database replication | prod and dr only |
| `pcx-payments` | Private link to the payments partner | prod only |

Because `tgw` forwards whatever it is given, **separation is done in your subnet route tables**. If a route table sends a range to `tgw`, that subnet can reach it.

What each tier needs:

- **Public subnets** reach the internet through `igw`.
- **App subnets** reach the internet through a NAT gateway. In prod and DR, each zone uses the NAT gateway **in its own zone**. Staging and shared may share one NAT gateway to save money.
- **Data subnets** never get a default route (`0.0.0.0/0`). They have no internet path at all.
- **Prod and DR data tiers** replicate to each other over `peer-prod-dr`. Nothing else uses the peering, and the peering must not give a path to any other tier.
- **Staging** must never reach prod, DR or the payments partner.
- **Payments** from prod go only over `pcx-payments`.

`required-flows.csv` turns these rules into 27 tests. Read it carefully: it is the full list of what your route tables must do.

## 6. How the flows are tested

For each row of `required-flows.csv`, the checker takes **every subnet** matching `from_subnets` and looks up a test address with longest-prefix match in that subnet's route table:

- `internet` is tested with `198.51.100.77`.
- `EXnn` is tested with an address inside your normalised CIDR(s) for that row.
- `vpc:<env>` and `tier:<env>/<tier>` are tested with an address in **every** matching subnet of your plan.

The `expect` column means:

| expect | Passes when the lookup gives |
| --- | --- |
| `igw`, `tgw`, `peer-prod-dr`, `pcx-payments` | exactly that target |
| `nat-same-zone` | the NAT gateway in the source subnet's own zone |
| `nat-any` | any NAT gateway |
| `no-route` | no matching route at all |
| `no-private-path` | no route, `igw` or a NAT gateway (none of which can carry traffic to a private network) |

## 7. File formats

### existing-networks-normalised.csv

```
id,cidrs
EX01,10.0.0.0/16
EX99,10.1.0.0/22 10.1.4.0/23
```

One row per `id` from `existing-networks.csv` (16 rows). If one row needs several CIDR blocks, put them in one cell separated by spaces. (`EX99` above is only an example of the shape.)

### network-plan.json

Start from `network-plan.template.json`. The shape:

```json
{
  "cloud_aggregate": "x.x.x.x/14",
  "vpcs": [
    {
      "name": "prod", "region": "in-west-1", "cidr": "x.x.x.x/16",
      "tier_blocks": { "public": "…", "app": "…", "data": "…" },
      "subnets": [
        { "name": "prod-public-a", "tier": "public", "zone": "a", "cidr": "…" }
      ]
    }
  ],
  "route_tables": [
    {
      "name": "rt-prod-app-a", "vpc": "prod", "subnets": ["prod-app-a"],
      "routes": [ { "destination": "0.0.0.0/0", "target": "nat-a" } ]
    }
  ]
}
```

Name route tables however you like, but keep the names unique.

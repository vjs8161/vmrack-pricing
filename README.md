# VMRack pricing: what $5.66/month buys, why the same 2C4G costs $19.99 on L3, and what renewal actually costs

VMRack's cheapest VPS is **$5.66/month**: 2 vCPU, 4 GB RAM, 60 GB NVMe, Los Angeles (LAX-DC1), Global BGP tier. The most expensive VPS on the list is **$309/month**, bare metal runs **$860–$999/month**, and every VPS plan in the third-party price record renews at the same rate as the first term.

The part most price lists skip is that the L1 / L2 / L3 prefix in a plan name is a bandwidth class, and it can triple the price of identical hardware. This page covers the full plan table, the exact route definitions behind each class, the price gaps between them, how the pay-as-you-go services (transcoder, CDN, object storage) round their bills, and the two things to confirm before paying: what a cancellation actually returns, and whether the plan you picked is in stock.

> **Most readers:** `L1.VPS.2C4G.Base` at **$5.66/mo** (2 vCPU / 4 GB / 60 GB NVMe). It is a dollar cheaper than the DC2 2 GB plan at $6.66 and has twice the RAM.
> **Need four cores cheaply:** `L1.VPS.4C4G.Plus` at **$9.66/mo** (4 / 4 / 80 GB).
> **Return traffic has to reach mainland China:** the Premium (L3) tier, from **$9.99/mo**. The $5.66 box is not that product.
>
> 👉 [Check the $5.66 plan's current price and stock](https://www.vmrack.net?ref_code=5whBVvrNuhh)

## The full VMRack VPS list

Prices are the monthly equivalents VMRack publishes. A plan page shows the billing term and what is due up front, so the number below is not automatically what your card gets charged on day one. All plans listed renew at the same rate.

### L1 — Global BGP (Cogent / Arelion return)

| Plan | DC | vCPU · RAM · NVMe | USD/mo | Order |
| --- | --- | --- | --- | --- |
| L1.VPS.2C4G.Base | DC1 | 2 · 4 GB · 60 GB | **5.66** | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.DC2.2C2G.Base | DC2 | 2 · 2 GB · 20 GB | 6.66 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.4C4G.Plus | DC1 | 4 · 4 GB · 80 GB | 9.66 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.DC2.2C2G.Plus | DC2 | 2 · 2 GB · 30 GB | 12.66 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.4C8G.Plus | DC1 | 4 · 8 GB · 100 GB | 16.66 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.VPS.DC2.2C4G.Pro | DC2 | 2 · 4 GB · 40 GB | 25.66 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |

### L2 — Platinum (163 / 10099 / CMI, return via 10099)

| Plan | DC | vCPU · RAM · NVMe | USD/mo | Order |
| --- | --- | --- | --- | --- |
| L2.VPS.DC2.2C2G.Base | DC2 | 2 · 2 GB · 30 GB | 7.88 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.2C4G.Base | DC1 | 2 · 4 GB · 60 GB | 8.88 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.4C4G.Plus | DC1 | 4 · 4 GB · 80 GB | 12.88 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.DC2.2C2G.Plus | DC2 | 2 · 2 GB · 30 GB | 12.88 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.4C8G.Plus | DC1 | 4 · 8 GB · 100 GB | 20.88 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.VPS.DC2.2C4G.Pro | DC2 | 2 · 4 GB · 40 GB | 25.88 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |

### L3 — Premium (CN2 / 9929 / CMIN2 return)

| Plan | DC | vCPU · RAM · NVMe | USD/mo | Order |
| --- | --- | --- | --- | --- |
| L3.VPS.DC2.2C2G.Base | DC2 | 2 · 2 GB · 20 GB | 9.99 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.2C2G.Base | DC1 | 2 · 2 GB · 40 GB | 13.99 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.2C4G.Base | DC1 | 2 · 4 GB · 60 GB | 19.99 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.DC2.2C2G.Plus | DC2 | 2 · 2 GB · 30 GB | 23.99 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.DC2.2C4G.Pro | DC2 | 2 · 4 GB · 40 GB | 36.99 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.VPS.4C4G.Plus | DC1 | 4 · 4 GB · 80 GB | 49.99 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |

### BVPS — fixed-bandwidth line, $36 to $309

The BVPS plans carry the same three classes but sit on fixed-bandwidth ports rather than traffic packages. Port speeds in the third-party compilation run 100 Mbps at $36, 200 Mbps at $69 and 500 Mbps at $159 on the L1 line; that compilation states the rates were not confirmed with VMRack, so treat them as indicative.

| Plan | DC | vCPU · RAM · NVMe | USD/mo | Order |
| --- | --- | --- | --- | --- |
| L1.BVPS.DC1.2C2G.Base | DC1 | 2 · 2 GB · 20 GB | 36.00 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.BVPS.DC2.2C2G.Base | DC2 | 2 · 2 GB · 20 GB | 36.00 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.BVPS.DC1.2C2G.Base | DC1 | 2 · 2 GB · 20 GB | 66.00 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.BVPS.DC2.2C2G.Base | DC2 | 2 · 2 GB · 20 GB | 66.00 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.BVPS.DC1.2C4G.Plus | DC1 | 2 · 4 GB · 40 GB | 69.00 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.BVPS.DC2.2C4G.Plus | DC2 | 2 · 4 GB · 40 GB | 69.00 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.BVPS.DC1.2C4G.Plus | DC1 | 2 · 4 GB · 40 GB | 129.00 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.BVPS.DC2.2C4G.Plus | DC2 | 2 · 4 GB · 40 GB | 129.00 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.BVPS.DC1.4C4G.Pro | DC1 | 4 · 4 GB · 50 GB | 159.00 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L1.BVPS.DC2.4C4G.Pro | DC2 | 4 · 4 GB · 50 GB | 159.00 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.BVPS.DC1.2C2G.Base | DC1 | 2 · 2 GB · 20 GB | 286.00 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L3.BVPS.DC2.2C2G.Base | DC2 | 2 · 2 GB · 20 GB | 286.00 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.BVPS.DC1.4C4G.Pro | DC1 | 4 · 4 GB · 50 GB | 309.00 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |
| L2.BVPS.DC2.4C4G.Pro | DC2 | 4 · 4 GB · 50 GB | 309.00 | [ Order](https://www.vmrack.net?ref_code=5whBVvrNuhh) |

Two things worth noting in that table. Where the same specification appears in both DC1 and DC2, the price is identical in every pair, so the building is not a price lever. And the 8-core L1 plans that a separate tracker records (`L1.VPS.8C8G.Pro` around **$28.66/mo**, `L1.VPS.8C16G.Pro` at **$36.66/mo** with 40 TB of transfer and a 10 Gbps port) are not in the 32-plan list above; the $36.66 one was recorded as sold out on 6 December. The pricing configurator re-prices as you change CPU, memory, disk and traffic, so the plan count on any given day depends on what the page is offering.

## What L1, L2 and L3 actually change

VMRack's pricing page defines the three bandwidth types by return route, in its own wording:

| Class | SKU prefix | Return routes as published |
| --- | --- | --- |
| Premium | L3 | CN2/9929/CMIN2 – Return Routes |
| Platinum | L2 | 163/10099/CMI – Return via 10099 |
| Global BGP | L1 | Cogent/Arelion – Return Routes |

Only the Premium class carries the three-carrier China-optimised return path that the site's headline copy advertises. Global BGP is international transit, which is what you want for a US-facing site, an API backend or a CDN origin, and it is the cheapest of the three.

The price of that difference, on identical hardware:

| Same spec | L1 Global BGP | L2 Platinum | L3 Premium |
| --- | --- | --- | --- |
| 2 vCPU / 4 GB / 60 GB (DC1) | **$5.66** | $8.88 | $19.99 |
| 2 vCPU / 2 GB / 20–30 GB (DC2) | $6.66 (20 GB) | $7.88 (30 GB) | $9.99 (20 GB) |
| 2 vCPU / 2 GB / 30 GB (DC2) | $12.66 | $12.88 | $23.99 |

At 2 GB the L1-to-L2 step is $1.22, roughly the price of a coffee, and you also get 10 GB more disk. At 4 GB the L1-to-L3 step is **3.5×**, for the same cores, memory and disk. If your users are outside mainland China, that premium buys you nothing you can measure. If they are inside it, the $5.66 plan is not a slower version of the $19.99 one; it is a different route.

👉 [Compare the three bandwidth classes on the pricing page](https://www.vmrack.net/pricing?ref_code=5whBVvrNuhh)

## "Renews at same" and the monthly-equivalent catch

Every plan in the record shows the renewal rate as the same figure as the initial rate. That is unusual enough in this market to be worth stating plainly: the $5.66 does not become $9.99 in month thirteen.

The catch is a different one. VMRack publishes prices as monthly equivalents, and the plan page is where the billing term and the amount due at checkout live. A $36.66 plan can be monthly-only while another plan on the same page offers an annual term; the 8-core L1 plan was recorded with annual billing unavailable. Check the term selector on the plan you want before assuming a monthly charge.

Traffic works the same way on the entry plans. Third-party plan records for the $5.66 box list 4 TB of monthly transfer on a 5 Gbps port, with throttling rather than overage billing when the package runs out, and a paid data top-up that restores full speed. That 5 Gbps figure comes from a compilation that states it was not confirmed with the provider, so verify it on the plan page if port speed is the deciding factor.

## Bare metal, if a VPS is the wrong shape

Six configurations are listed, all 100 Mbps upgradeable to 1 Gbps, all with NVMe.

| Model | CPU | RAM | Storage | USD/mo | Status |
| --- | --- | --- | --- | --- | --- |
| bms.s1g.xlarge | 1 × Xeon Gold 6140, 18C/36T | 64 GB | 1.6 TB | 860.00 | Listed; a second source shows sold out |
| bms.s1g.2xlarge | 2 × Xeon Gold 6140, 36C/72T | 64 GB | 1.6 TB | 879.00 | Sold out |
| bms.i1g.2xlarge | 1 × Gold 6133, 20C/40T | 64 GB | 3.2 TB | 919.00 | Low stock |
| bms.s1c.4xlarge | 2 × Xeon Gold 6150, 36C/72T | 256 GB | 3.2 TB | 969.00 | Low stock |
| bms.i1c.4xlarge | 2 × Gold 6140, 36C/72T | 128 GB | 6.4 TB | 979.00 | Low stock |
| bms.i1c.8xlarge | 2 × Gold 6148, 40C/80T | 128 GB | 6.4 TB | 999.00 | Listed |

The spread from the cheapest to the most expensive is $139/month for a jump from 18 cores and 64 GB to 40 cores and 128 GB with four times the storage. Stock labels are a snapshot, and the two sources disagree on the $860 unit, so read the live page.

👉 [See which bare metal configurations are in stock](https://www.vmrack.net/pricing?ref_code=5whBVvrNuhh)

## The pay-as-you-go side: where the rounding bites

Beyond servers, the pricing page lists a transcoder, a CDN and object storage. These are billed by usage, and the billing document spells out rules that change what a small job actually costs.

**Transcoder.** Pay-as-you-go, settled hourly, no upfront fee. Every account gets **200 minutes of transcoding and 1,000 screenshots free each month**, refreshed on the 1st and not carried over. Beyond that, Los Angeles rates run from $0.0005/min for SD H.264 to $0.1600/min for 4K AV1, with screenshots at $0.01 per thousand.

The rounding rules are the part to plan around. Any job under one minute bills as one minute, and any screenshot count under 1,000 bills as 1,000. A 30-second clip is a one-minute charge. Bills are calculated to four decimals but only deducted to two, with the remainder swept up on the 1st of the following month and waived if the total is still under $0.01. Account credit below **$20.00** triggers an alert you can re-threshold; once credit goes negative the console locks, running tasks finish, and queued tasks stop until you top up.

Two inconsistencies are worth knowing before you estimate a bill. The example in the billing document uses $0.0005/min for HD H.264 and $0.0110 per thousand screenshots, while the rate table lists HD H.264 at $0.0020/min and screenshots at $0.0100. Anyone costing a job from the worked example will be off by a factor of four on the video line. The pricing page and the billing document also differ by $0.00025 on one FHD H.265 cell. Use the console's displayed rate.

**CDN.** 30 GB of free traffic every month, then **$0.005/GB** on overage only.

**Object storage (Los Angeles).** Standard and infrequent-access tiers are both **$0.0004/GB/day**, about $1.20 a month per 100 GB, with downloads at $0.0051/GB. Published durability is twelve nines and availability 99.995%.

## Which plan fits which job

- **Personal site, small API, a proxy box for one person:** `L1.VPS.2C4G.Base` at $5.66. Twice the RAM of the $6.66 DC2 plan for a dollar less.
- **A handful of containers or a small database:** `L1.VPS.4C4G.Plus` at $9.66, or `L1.VPS.4C8G.Plus` at $16.66 if memory is the constraint.
- **Serving users in mainland China and the route is the reason you are here:** `L3.VPS.DC2.2C2G.Base` at $9.99 is the cheapest entry into Premium; step to `L3.VPS.2C4G.Base` at $19.99 only if 2 GB is genuinely tight.
- **Predictable throughput more than burst:** BVPS from $36, keeping in mind the port speed you get at each price step.
- **L2 Platinum:** the honest read is that it sits between two clearer products. It is $1.22 over L1 at the 2 GB size, so it is cheap to try, but if China return routing is the requirement, the published route definitions point at L3.

## Before you pay

**Cancellations return account credit, not cash.** Third-party readings of VMRack's terms, updated 9 June 2026, describe payments and prepaid credit as non-refundable in cash. The remedy is credit: a full credit on a new order within 3 days if you used no more than 10 GB of transfer, and a partial credit up to day 7 based on remaining time or remaining transfer, with gateway fees deducted and a cap of three per product series. That is where the "3-day" and "7-day" figures floating around come from; they describe one credit policy with two windows, not two different guarantees. Renewals and network-quality complaints are excluded. Read the terms page yourself before ordering.

**Stock and availability are live data.** Several bare metal units are marked sold out or low stock, and the 8-core L1 plan was recorded as sold out in December. Nothing in a price table tells you what is orderable today.

**Support is ticket-only.** The published channels are tickets, listed as 24/7; the site's marketing mentions other channels but does not publish a phone number or chat widget.

If you already know which class you need, the decision is one line: L1 below $10 unless China return routing is the requirement, L3 when it is, BVPS when the port matters more than the cores.

👉 [Start from the VMRack pricing page and confirm the plan, term and stock](https://www.vmrack.net/pricing?ref_code=5whBVvrNuhh)

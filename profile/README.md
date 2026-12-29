ColoCrossing's Black Friday sale went live on LowEndTalk on November 25 with two headline numbers: a 32GB RAM dedicated server at **$20/month** and cloud VPS plans from **$17.99/year**. The dedicated servers are gone. ColoCrossing's own Black Friday page now lists both E3 tiers as Sold Out, and VPS stock was advertised as limited from the start. If you're searching in late December, the useful question is what you can still actually buy. The short answer: the standard VPS lineup is still orderable, and a current promo code takes 58% off annual plans, bringing a 1GB VPS to $19.91 for the year.

Here's what this article covers: the full Black Friday 2026 pricing with the discount math, what happened to the stock, the currently available plans and code, which tier fits which job, and the contract details worth knowing before you pay for a year up front.

<img width="2879" height="1180" alt="image" src="https://github.com/user-attachments/assets/ead9dbda-4a80-4a11-b623-8f929883c08f" />

> **Quick verdict:** For a cheap VPS today, the 4GB plan at $70.31 for the first year (with the current code) is the sensible pick; the 1GB at $19.91/year works for a static landing page or a test box. The $20 dedicated server is sold out, and standard dedicated machines reportedly start around $34.95/month. 👉 [Check ColoCrossing's current VPS plans, stock, and prices](https://cloud.colocrossing.com/aff.php?aff=1304)

## What Black Friday 2026 actually offered

No coupon code was needed for the Black Friday pricing itself. The VPS tiers were annual prepay, the dedicated servers monthly, both hosted on ColoCrossing's own network.

**Black Friday cloud VPS (annual prepay):**

| RAM | vCPU | SSD | Bandwidth | Price | Works out to |
| --- | --- | --- | --- | --- | --- |
| 1 GB | 1 | 20 GB | 20 TB @ 1 Gbps | $17.99/yr | ~$1.50/mo |
| 2 GB | 2 | 40 GB | 20 TB @ 1 Gbps | $29.99/yr | ~$2.50/mo |
| 4 GB | 3 | 60 GB | 20 TB @ 1 Gbps | $49.99/yr | ~$4.17/mo |
| 8 GB | 4 | 80 GB | 20 TB @ 1 Gbps | $96.99/yr | ~$8.08/mo |

Against ColoCrossing's normal monthly list prices ($3.95, $6.95, $13.95, $24.95 respectively), the annual Black Friday pricing worked out to roughly 62–70% off.

**Black Friday dedicated servers (Buffalo, NY, monthly):**

| CPU | RAM | Storage | Bandwidth | Price | Status |
| --- | --- | --- | --- | --- | --- |
| Intel Xeon E3-1240v2 | 32 GB DDR3 | 1 TB SSD | 40 TB @ 1 Gbps | $20.00/mo | Sold Out |
| Intel Xeon E3-1240v3 | 32 GB DDR3 | 1 TB SSD | 40 TB @ 1 Gbps | $25.00/mo | Sold Out |

Both include 1 IPv4 and full root access. Note the hardware generation: the E3-1240v2 is Ivy Bridge from 2012, the v3 Haswell from 2013, both with DDR3. You were buying lots of RAM and bandwidth cheap, not modern single-core speed. ColoCrossing's November newsletter, published two days after the sale opened, already quoted dedicated "from $25/mo," which suggests the $20 v2 tier went first.

## What you can still buy right now

The Black Friday VPS order pages may or may not still have stock; the sale was "while supplies last" and at least one commenter in the offer thread reported a checkout failing while the post was still live. The checkout page, not the promo page, decides what's real.

What's clearly available as of late December is the standard lineup, currently discounted by a recurring code **CNY5824** (posted December 25, described as 58% off). "Recurring" here means the code keeps applying on renewal rather than expiring after the first term, which matters if you plan to keep the box longer than a year. Five locations are selectable on these plans: New York, Los Angeles, Chicago, Dublin, and Toronto. Every plan gets 20 TB of bandwidth on a 1 Gbps port.

| Plan | vCPU / RAM / SSD | Monthly | First year with CNY5824 | Order |
| --- | --- | --- | --- | --- |
| Starter | 1 / 1 GB / 25 GB | $3.95 | $19.91 | [Order the Starter plan](https://cloud.colocrossing.com/aff.php?aff=1304) |
| Standard | 2 / 2 GB / 50 GB | $6.95 | $35.03 | [Order the Standard plan](https://cloud.colocrossing.com/aff.php?aff=1304) |
| Premium | 3 / 4 GB / 100 GB | $13.95 | $70.31 | [Order the Premium plan](https://cloud.colocrossing.com/aff.php?aff=1304) |
| Professional | 4 / 8 GB / 165 GB | $24.95 | $125.75 | [Order the Professional plan](https://cloud.colocrossing.com/aff.php?aff=1304) |
| Enterprise | 6 / 12 GB / 200 GB | $39.00 | $196.56 | [Order the Enterprise plan](https://cloud.colocrossing.com/aff.php?aff=1304) |
| Enterprise+ | 8 / 16 GB / 330 GB | $45.00 | not listed in the promo | [Order the Enterprise+ plan](https://cloud.colocrossing.com/aff.php?aff=1304) |

The code pricing above is the 58% figure applied to annual billing; confirm the exact total at checkout before paying, since promo codes can expire without notice. 👉 [Open the discounted annual plans and check the live total](https://cloud.colocrossing.com/aff.php?aff=1304)

Notice something: the current 1GB code price ($19.91/year) is actually about $2 more than the Black Friday price ($17.99). Black Friday was genuinely better on the low end. If your project can wait eleven months, next year's sale will likely land in late November again.

## Which plan fits which job

- **1 GB ($19.91 first year):** a static landing page, a redirect, a small monitor, or a throwaway test box. It will serve a lightweight page all day. Don't plan to run a tracker plus a MySQL database with growing click data on it.
- **2 GB ($35.03):** the floor for a self-hosted tracker with light traffic. Workable for one campaign or a lab. Once the database grows and you add landing pages on the same box, it gets tight.
- **4 GB ($70.31):** the tier that makes the most sense for a self-hosted tracker plus one or two static landing pages. Three vCPUs, 100 GB SSD, and 4 GB RAM is a comfortable shape for that job at $5.86/month equivalent. 👉 [Start with the 4GB Premium plan](https://cloud.colocrossing.com/aff.php?aff=1304)
- **8 GB ($125.75) and up:** multiple landing pages, a tracker with a long click history, or heavier self-hosted services. If you're still testing your first campaign, it's more than you need.
- **Dedicated servers:** only if you genuinely need 32 GB of RAM and can accept 2012-era hardware. The Black Friday units are gone.

Bandwidth is rarely the constraint on these plans. Twenty terabytes is far more than a tracker and a handful of landing pages will consume. CPU, disk, and latency to your traffic's geography are what actually bite, which is why you should pick the VPS location near your visitors rather than near you.

## The fine print before you pay

These points come from ColoCrossing's own contract language and independent reviews of it, and they change the calculus more than any discount does.

- **The "100% network uptime SLA" is backed by credits, and narrowly.** The current master services agreement promises 100% uninterrupted transit to colocation customers, with one day of prorated fees credited per hour of downtime, capped at 50% of that month's fee, and scheduled maintenance excluded. Older terms on the site state that no guarantees of service are made. Which document covers your VPS depends on what's shown at checkout.
- **No published refund window.** Independent reviews checked in November and December 2026 found no money-back guarantee for VPS plans. Annual prepay is a real commitment, so treat it that way.
- **Backups are a paid extra.** Nothing in these plans promises RAID or automatic backups, and the dedicated listings don't mention it either. Keep off-machine copies of anything you care about from day one.
- **IPv6 was offline on a tested ColoCrossing box** in a public benchmark, and IPv6 questions in the Black Friday thread went unanswered. If IPv6 matters to you, ask support before ordering.
- **Port 25 is blocked by default**, so outbound email needs a support ticket.
- **Linux plus Windows trial images** are offered on VPS plans, which is unusual at this price point if you need Windows for something short-term.

## Is Black Friday actually the cheapest time to buy ColoCrossing?

Not always, and the historical record proves it. ColoCrossing's 2023 Black Friday sold a 1GB KVM VPS at **$10/year** and a 4GB at $24/year, plus a 16GB E3-1240 dedicated server at $19/month. This year's 1GB tier cost $17.99/year, nearly double the 2023 price, though it came with 2 vCPU-class bandwidth terms and more locations to choose from. The lesson: if you're hunting the absolute floor price on ColoCrossing, compare the current promo code against whatever the next Black Friday thread offers rather than assuming the November sale is automatically the best deal of the year.

## Questions people ask

**Do I need a coupon code for the Black Friday prices?** The Black Friday 2026 pricing required no code; the discount was baked into the order pages. The current December promo does use a code (CNY5824).

**Where are the servers located?** The Black Friday dedicated servers were Buffalo, NY only. Standard VPS plans span Buffalo/New York, Los Angeles, Chicago, Dallas, Toronto, and Dublin across ColoCrossing's pages; confirm the selectable list at checkout because it varies by plan.

**Is the $20 dedicated server coming back?** Nobody outside ColoCrossing knows. The pattern from 2023 and 2026 suggests similar cheap E3 machines reappear each November in limited quantity, so watch the late-November offer thread in 2027 if you can wait.

## Before you click order

A final decision rule, based on everything checked above: static landing page or test box → 1GB at $19.91/year. Self-hosted tracker with real traffic → 4GB at $70.31/year, which is the best balance of RAM, disk, and CPU in the current lineup. Need 32GB of RAM on a budget → wait for the next Black Friday, or look at the standard dedicated range around $34.95/month, and compare against RackNerd or Database Mart before committing.

And confirm three things at checkout: the data center location, the final price after the code (including renewal), and the terms document covering your order. If any of those look wrong, stop before prepaying a year. 👉 [Check ColoCrossing's current stock and prices](https://cloud.colocrossing.com/aff.php?aff=1304)

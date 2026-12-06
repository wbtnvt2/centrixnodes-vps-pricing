# CentrixNodes VPS Review: Is the $2.04 Plan Legit, Does the 20% Discount Survive Renewal, and Which Tier Do You Actually Need? (Full Price Table and Third-Party Test Data)

CentrixNodes lists Buffalo, New York VPS instances from **$2.04 a month**, which is a $2.55 list price with the code `LOWENDTALKVPS` applied. That discount repeats on renewal rather than expiring after the first invoice. Two things complicate the pitch. The $1.06 instance that circulated in early December runs on Hostwinds hardware near Wichita, Kansas, not in Buffalo. And the review record splits: 4.5 out of 5 across 107 reviews, alongside a detailed September account of the VPS product that reads like it came from a different company.

This CentrixNodes VPS review sticks to numbers that can be checked: what each tier lists at, how the recurring code behaves on the second and third invoice, what an independent IP test found on the cheap tier, and the clauses on the terms page that the sales page doesn't mention.

> **Short version:** the 1 vCPU / 1 GB / 10 GB box at $2.04 is a real order, and 10 GB of disk is the catch. Anyone storing more than a container image or two should look at the 2 GB tier at $4.25 list. Windows licences cost extra, there's no EU location, and ports are 1Gbps by default.

👉 [See the current VPS plan list and the 20% recurring code](https://billing.centrixnodes.net/aff.php?aff=153)

## Full plan table, with the price basis spelled out

| Plan | vCPU / RAM / SSD | Price | Billing | Order |
| --- | --- | --- | --- | --- |
| Entry (below Nano) | 1 / 1 GB / 10 GB | $2.55/mo list, **$2.04/mo with code** | Monthly or yearly | [ Order](https://billing.centrixnodes.net/aff.php?aff=153) |
| Nano | 1 / 2 GB / 25 GB | $4.25/mo list | Monthly or yearly | [ Order](https://billing.centrixnodes.net/aff.php?aff=153) |
| Starter | 1 / 4 GB / 40 GB | $7.20/mo list | Monthly or yearly | [ Order](https://billing.centrixnodes.net/aff.php?aff=153) |
| Developer | 2 / 8 GB / 65 GB | $13.95/mo list | Monthly or yearly | [ Order](https://billing.centrixnodes.net/aff.php?aff=153) |
| 4-core / 12 GB | 4 / 12 GB / 90 GB | $21.70/mo list | Monthly or yearly | [ Order](https://billing.centrixnodes.net/aff.php?aff=153) |
| 4-core / 16 GB | 4 / 16 GB / 120 GB | $27.60/mo list | Monthly or yearly | [ Order](https://billing.centrixnodes.net/aff.php?aff=153) |
| 6-core / 32 GB | 6 / 32 GB / 200 GB | $52.00/mo list | Monthly or yearly | [ Order](https://billing.centrixnodes.net/aff.php?aff=153) |
| 10-core / 64 GB | 10 / 64 GB / 500 GB | $105.00/mo list | Monthly or yearly | [ Order](https://billing.centrixnodes.net/aff.php?aff=153) |

All eight run on Intel Xeon E5-2690 v4 with DDR4 and SSD storage. A separate Ryzen 7950X line with DDR5 and NVMe covers buyers who want higher clocks, and dedicated servers start at **$93.50/mo** with their own 15% code.

The price column needs a note, because the promotion page headlines $2.04 and then prints the rest of its table at standard monthly rates, stating above the table that those rows are pre-code prices. That matches what the provider itself posted in late November, where the same 2 GB tier appeared at $4.25 with $2.13 shown as a 50% promotional price. So $2.55 is the list price of the entry tier, $2.04 is what it becomes with the code, and every other row above is a list price that the same 20% comes off at checkout. I've left them at list rather than doing the arithmetic for you, because seasonal codes have moved these numbers by 50% in a single week.

Yearly billing is simply twelve times the monthly list rate (the 2 GB tier shows $51.00/year against $4.25 monthly), so there's no annual discount baked in beyond whatever code you apply.

## How the 20% recurring code behaves after month one

`LOWENDTALKVPS` takes 20% off the whole VPS catalog, and the reduction is applied to the recurring charge, so invoice two and invoice ten match invoice one. This is the part most budget hosts get wrong; a first-month hook that doubles on renewal is the standard trick in this price bracket.

Two limits sit on top of that. The discount applies to the standard catalog, and the $2.04 entry price only holds while the current sale runs, so the same box can return to $2.55 for new orders once the promotion ends. Existing renewals with the code attached continue at the discounted rate.

Dedicated hardware uses a separate code, `LOWENDTALKDEDI`, worth 15%. Plenty of people find the VPS code and never notice the dedicated one exists.

There's also a seasonal stack: a late-November pre-Black Friday promotion ran 50% off Intel VPS on monthly and yearly terms, and bundled a free 10Gbps upgrade when you bought two or more servers. Seasonal codes rotate. Ask support which code is live at the moment you order, and don't assume a 50% code recurs the way the 20% one is advertised to.

👉 [Open the order page and confirm which discount stack is live](https://billing.centrixnodes.net/aff.php?aff=153)

## The $1.06 machine: what an independent test actually found

A December 1 test of a $1.06/month CentrixNodes instance concluded it was running on **Hostwinds LLC (AS54290)** infrastructure in the central US, around Wichita, Kansas, on America/Chicago time, with a native US IP. That is not the Buffalo facility the VPS lineup is sold on, and it's the single most misread detail in circulation about this provider's cheap tier. Budget inventory sourced from another operator is common at this price; just don't buy expecting New York latency.

The IP itself came out cleaner than the price suggests:

- IP2Location rated it low risk, ipapi extremely low, AbuseIPDB and DB-IP low. Scamalytics put it at **medium, 21**.
- No database flagged proxy, Tor or VPN use. The only consistent flag was "data center," which is what a VPS is.

Streaming and AI service results were mixed in a predictable way:

| Service | Result |
| --- | --- |
| TikTok | Unlocked |
| YouTube | Unlocked |
| Amazon Prime Video | Unlocked |
| ChatGPT | Unlocked |
| Netflix | Originals only |
| Disney+ | Blocked |
| Reddit | Blocked |

Email held up better than most cheap IPs. Port 25 outbound was open, and the address could reach Gmail, Outlook, Yahoo, Apple, QQ, Mail.ru, AOL, GMX, 163, Sohu and Sina. Blacklist scanning across roughly 846 databases returned 423 clean, 417 normal, **6 flagged and 0 blacklisted**. Six flags is not a clean sheet, but zero actual listings means personal mail should land.

The reviewer's own summary was that for a secondary VPS, a development box or light personal use there's little to complain about at the price, with the obvious exception of anyone hoping to stream Disney+. Whether the $1.06 tier is still in stock as you read this is a different question; the test is from December 1 and stock at that price moves.

👉 [Deploy the cheapest tier and run an IP check before you commit to renewal](https://billing.centrixnodes.net/aff.php?aff=153)

## What 107 reviews say, and where they disagree

WebVouch aggregates CentrixNodes at **4.5 out of 5 from 107 reviews**, combining its own six (5.0) with 101 on Trustpilot (4.5). The profile isn't claimed by the business, the newest review is dated 26 November 2026, the newest 1 or 2 star review 8 September 2026, and reviewers cluster in the US, Canada and the UK.

Praise is consistent across both sites: ticket replies in minutes, low prices, uptime that holds, DDoS filtering one customer says improved after a recent upgrade, and responsive sales conversations on colocation and dedicated hardware. Staff get named, including Jayden H. on a game server fix and CEO Tanek on escalations. A colocation customer with a quarter rack says Tanek waived charges that would normally cost extra and saved him over $100 a month; another started with a single colocation order and now rents a quarter cabinet.

The 7 September VPS review is the counterweight, and it's specific: performance that went sluggish for stretches, provisioning slower than expected, DDoS protection that didn't hold up under real traffic, slow support replies, and a control panel less polished than competitors'. That customer moved elsewhere and reported noticeably better stability and network quality, and says plainly they can't recommend the VPS product. Treat it as one customer's experience of one node rather than a verdict on the catalog, but it concerns the same product line this article covers, and its complaints line up with the burstable-resource clause in the terms.

A 5 March complaint covers different ground: a public argument in the company's Discord that escalated into restricted access and a dispute about how the ticket queue was handled. It's a one-sided account of community management rather than a hosting failure, and it matters mainly if you intend to use that Discord as your support channel.

Trustpilot's own disclosure adds something the star average hides. The company replied to **100% of negative reviews**, but typically takes **over a month** to do it, and the platform notes the company hasn't invited customers recently, so the sample may not be representative. Fast ticket replies and month-late public review replies can both be true; they're different queues.

👉 [Compare the current plan lineup against what the September review describes](https://billing.centrixnodes.net/aff.php?aff=153)

## The fine print that changes the maths

**Windows is not in the price.** Windows Server templates are provided free, the licence is not. Add it to whichever tier you choose, and skip the 1 GB entry box entirely if Windows is the plan.

**"Unmetered" has a boundary.** The VPS line is sold as unmetered bandwidth with DDoS filtering on every port. The terms page describes monthly bandwidth allocations, overage billed at **$2.00 per TB with a 1 TB minimum purchase**, and automatic suspension until an overage is resolved. A web app or a game server won't touch that. Backups, media storage or a relay will.

**CPU is burstable.** The terms say VPS resources are burstable and subject to node capacity. Long compile jobs and busy game servers compete with neighbours. If you need guaranteed cores, buy a dedicated box or look elsewhere.

**The refund window is 24 hours.** New accounts get a 24-hour money-back guarantee on the first service, prorated by unused time. Past that window refunds stop, though the company says it may allow a transfer to another service instead. A full refund applies if support verifies the service is unrepairable or infrastructure downtime passes 24 hours. One day is a short window to judge a server, so run your checks the day it comes online.

**Suspended data is deleted after 7 days**, and off-site backups aren't included.

**Ports are 1Gbps by default.** The October plan listing describes the New York facility as standard 1Gbps and says directly that there's no EU jurisdiction. 10Gbps exists as an upgrade, and the late-November promotion bundled it free on two or more servers. Confirm the upgrade price if your architecture assumes more than a gigabit.

**Facility ownership is a claim worth checking.** The company describes Buffalo as a provider-owned facility it builds and operates itself. A July LowEndTalk post from the same period describes the location as ColoCrossing's Buffalo building. Both statements exist in public; if physical control of the rack matters, ask support.

**No credit-backed SLA turned up.** The terms list performance targets, including ≤30ms latency between North American and European nodes, ≤0.1% packet loss and failed hardware replaced within 24 hours. Those are targets, not service credits.

## Who should skip CentrixNodes

- You need 10Gbps as a default rather than an upgrade.
- You need EU jurisdiction or an EU IP.
- Your budget has to include a Windows licence in the sticker price.
- You're running storage, backup or seedbox-style traffic through a metered allocation.
- You want contractual uptime with credits attached.
- You need managed support for applications rather than infrastructure.

## Which tier to actually buy

The entry tier's 10 GB disk is the constraint, not the 1 GB of RAM. A single small service, a dev box, a bot, a VPN endpoint or a monitoring node fits comfortably. Anything writing logs or pulling container images will fill it.

A small Minecraft or game server, a hosting panel, or a handful of Docker containers needs the **2 vCPU / 8 GB / 65 GB tier at $13.95 list**. That's the first plan with enough disk and enough cores for a panel plus a game instance.

Multiple services with a database, CI runners or a handful of client sites fit the **4 vCPU / 16 GB / 120 GB tier at $27.60 list**. Beyond that, the 6-core and 10-core rows make sense for resellers and agencies stacking many low-traffic sites on one box.

If Windows is the point of the purchase, budget from the 4 GB tier upward and add the licence to the total before comparing anything.

## Before you pay

Confirm three things at checkout: which code applies and whether it recurs, that the node you're buying is Buffalo if latency to the US East matters, and what your bandwidth profile looks like against the fair-use terms. Then run an IP reputation and streaming check on the first day, while the 24-hour refund window is still open.

👉 [Start with the $2.04 entry tier or size up to the 2 GB plan, and apply the recurring code at checkout](https://billing.centrixnodes.net/aff.php?aff=153)

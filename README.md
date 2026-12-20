# ByteVirt review Reddit roundup: what do owners actually say, which plan fits, and what do the terms hide? (Plans, prices, test IPs)

Two numbers explain the interest. The entry US box is **$6 per half-year**, about $1/month when you spread it out, and the entry Los Angeles CN2 GIA plan is **$5.50/month**. At that price the first question is never about core count. It's whether the box and your data will still be there in six months.

The Reddit chatter is warm but thin. The two lines that get quoted everywhere are "zero complaints, got great specs for a good price" and "I can vouch for them being reliable," both attributed to r/selfhosted threads. Those threads reach me through review write-ups that excerpt them, not from my own reading of Reddit, so treat them as community mood rather than a survey. A long LowEndTalk thread lands in the same place: genuinely cheap, routing roughly matches what you pay, tickets answered within about a day, with complaints about the post-overage throttle, some plans being non-refundable, and jitter on the Lite line at peak hours.

You'll also see ByteVirt described as "the budget DMIT" and as reselling capacity inside DMIT's data centers. ByteVirt's own product pages don't say that. Keep it as a review claim, not a spec you can plan around.

> **Quick pick.** Tinkering box, no China audience: US-512 at **$6 per half-year**. Real site with mixed traffic: US-2048 at **$2.50/month**. China Telecom visitors matter: LA CN2 GIA 512 at **$5.50/month**. Tokyo or Singapore for Asian latency: the 512MB boxes at **$16.88/year**. 👉 [Check the $6/half-year US-512 plan](https://bytevirt.com/aff.php?aff=2324)

## Every plan, with the prices that hold up

Everything below is KVM with Fair Share CPU on AMD EPYC 7702P, three free snapshots and one backup, plus one IPv4 and a /64 IPv6 (Turkey and Taiwan get /80). Prices come from third-party plan listings rather than the store checkout, and reviews occasionally disagree on specs as well as prices. Where two sources contradict each other I left the price out instead of picking a side. The checkout page is the only number that matters.

### United States, standard BGP (Los Angeles / Salt Lake City)

| Plan | vCPU / RAM / Disk | Traffic / Port | Price | Billing | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-US | 1 / 512MB / 5GB SSD | 1.5TB @ 500Mbps | $6.00 | Semi-annual | [Order US-512](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-US | 1 / 1GB / 10GB SSD | 2.5TB @ 500Mbps | $6.00 | Quarterly | [Order US-1024](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-US | 2 / 2GB / 20GB SSD | 5TB @ 500Mbps | $2.50/mo | Monthly | [Order US-2048](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-US | 2 / 4GB / 40GB SSD | 15TB @ 800Mbps | $4.00/mo | Monthly | [Order US-4096](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-KVM-US | 4 / 8GB / 80GB SSD | 15TB @ 800Mbps | $8.00/mo | Monthly | [Order US-8192](https://bytevirt.com/aff.php?aff=2324) |

### Los Angeles CN2 GIA

| Plan | vCPU / RAM / Disk | Traffic / Port | Price | Billing | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-CN2 GIA-LA | 1 / 512MB / 15GB SSD | 500GB @ 100Mbps | $5.50/mo ($66/yr) | Monthly | [Order CN2 GIA 512](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-CN2 GIA-LA | 1 / 1GB / 20GB SSD | 1TB @ 300Mbps | Disputed: $8.00 vs $12.00 | Monthly | [Order CN2 GIA 1024](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-CN2 GIA-LA | 2 / 2GB / 40GB SSD | 2TB @ 500Mbps | $16.50/mo | Monthly | [Order CN2 GIA 2048](https://bytevirt.com/aff.php?aff=2324) |

The 1GB tier is where two reviews split, and they split worse higher up: the 3GB, 4GB, 4-core/8GB and 8-core/16GB plans differ by as much as a factor of two between sources. I'm not going to hand you a guess. If you need one of those tiers, open the product page and read the number there.

The line itself is IPv4 triple-network CN2 GIA on the return path, with IPv6 on 9929 and CMI2.

### Tokyo: standard NVMe line and China-optimized line

| Plan | vCPU / RAM / Disk | Traffic / Port | Price | Billing | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-JP | 1 / 512MB / NVMe | 500GB @ 500Mbps | $16.88/yr | Annual | [Order JP-512](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-JP | 1 / 1GB / NVMe | 750GB @ 500Mbps | $22.00/yr | Annual | [Order JP-1024](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-JP | 2 / 2GB / NVMe | 1TB @ 500Mbps | $8.00/quarter | Quarterly | [Order JP-2048](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2560-KVM-JP | 2 / 3GB / NVMe | 1.5TB @ 500Mbps | $3.50/mo | Monthly | [Order JP-2560](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-JP | 2 / 4GB / NVMe | 2TB @ 500Mbps | $6.00/mo | Monthly | [Order JP-4096](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-KVM-JP | 4 / 8GB / NVMe | 2.5TB @ 800Mbps | $12.00/mo | Monthly | [Order JP-8192](https://bytevirt.com/aff.php?aff=2324) |
| Plan (China-optimized) | vCPU / RAM / Disk | Traffic / Port | Price | Billing | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-CN2 GIA-JP | 1 / 512MB / 20GB SSD | 250GB @ 50Mbps | $16.88/mo | Monthly | [Order JP optimized 512](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-CN2 GIA-JP | 1 / 1GB / 40GB SSD | 500GB @ 100Mbps | $22.00/mo | Monthly | [Order JP optimized 1024](https://bytevirt.com/aff.php?aff=2324) |

Two things worth knowing. The Tokyo storage size for the 512MB plan shows up as 8GB in one listing and 15GB NVMe on the product page, so read the specs tab. And the two reviews I worked from name the Japanese optimized line differently, one as CN2 GIA and one as IIJ-based China optimization, which may mean two separate products. Check which one you're actually buying before you pay.

### Hong Kong and Singapore

| Plan | vCPU / RAM / Disk | Traffic / Port | Price | Billing | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-1024-KVM-HK | 1 / 1GB / 10GB NVMe | 750GB @ 500Mbps | $22.00/yr | Annual | [Order HK-1024](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-HK | 2 / 2GB / 20GB SSD | 1.5TB @ 500Mbps | $3.50/mo | Monthly | [Order HK-2048](https://bytevirt.com/aff.php?aff=2324) |
| VPS-512-KVM-SG | 1 / 512MB / 8GB NVMe | 500GB @ 500Mbps | $16.88/yr | Annual | [Order SG-512](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-SG | 1 / 1GB / 10GB | 750GB @ 500Mbps | $22.00/yr | Annual | [Order SG-1024](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-SG | 2 / 2GB / 20GB | 1TB @ 500Mbps | $8.00/quarter | Quarterly | [Order SG-2048](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-SG | 2 / 4GB / 40GB | 2TB @ 500Mbps | $5.00/mo | Monthly | [Order SG-4096](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-KVM-SG | 4 / 8GB / 60GB | 2.5TB @ 800Mbps | $12.00/mo | Monthly | [Order SG-8192](https://bytevirt.com/aff.php?aff=2324) |

The Hong Kong Lite line goes much bigger than the two rows above. The product page lists an 8-core / 16GB / 120GB configuration with 660TB at 2Gbps and a 16-core / 32GB / 240GB with 990TB at 3Gbps, neither with a public price in the listings I could read.

### Turkey, Taiwan Hinet, and the shared-IP NAT box

| Plan | vCPU / RAM / Disk | Traffic / Port | Price | Billing | Order |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-TR (Istanbul) | 1 / 512MB / 6GB SSD | 750GB @ 500Mbps | $14.00/yr | Annual | [Order TR-512](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-TR (Istanbul) | 1 / 1GB / 12GB SSD | 1.5TB @ 500Mbps | $20.00/yr | Annual | [Order TR-1024](https://bytevirt.com/aff.php?aff=2324) |
| 1C1G30G Hinet (Taipei) | 1 / 1GB / 30GB SSD | 20TB @ 300Mbps | $30.00/mo | Monthly | [Order TW Hinet 1C1G](https://bytevirt.com/aff.php?aff=2324) |
| 2C2G40G Hinet (Taipei) | 2 / 2GB / 40GB SSD | 100TB @ 500Mbps | $50.00/mo | Monthly | [Order TW Hinet 2C2G](https://bytevirt.com/aff.php?aff=2324) |
| NAT-KVM | 1 / 512MB / 6GB SSD | 20 NAT ports, no dedicated IPv4 | $8.80/yr | Annual | [Order NAT-KVM](https://bytevirt.com/aff.php?aff=2324) |

The Turkey line also sells 2-core and 4-core tiers, and the Taiwan line sells 2C4G30G and 4C4G80G tiers, all without prices in the listings I saw. The HK-ISP and JP-ISP dual-ISP residential products start around $5.50/month.

## What the network does, and two IPs you should ping yourself

The $6 Salt Lake City box measures around 235ms locally with about 4% loss. China Telecom lands near 197ms over 163 backbone, Unicom near 209ms over AS4837 and is the steadiest of the three, Mobile near 211ms on CMI with a detour through Hong Kong, Tokyo and Los Angeles. Download throughput came in around 11.7MB/s in third-party tests.

Return routes run Shanghai to San Jose to Los Angeles to Salt Lake City for Telecom, Beijing to San Jose to Texas for Unicom, and Guangzhou through Hong Kong and Tokyo for Mobile.

The Los Angeles CN2 GIA line averages about 157ms from major Chinese cities, closer to 130ms from Shanghai and Hangzhou. One caveat the marketing pages skip: Unicom outbound doesn't always ride CN2 GIA. Only the return path is guaranteed.

Before you buy anything, ping the test IPs from wherever your users actually are:

- Los Angeles CN2 GIA: `154.17.30.96`
- Tokyo: `154.12.190.32`

If those numbers are worse than what you already have, the CN2 GIA premium is money you don't need to spend.

## The limits that decide whether this works for you

**Overage.** On the US, Tokyo, Hong Kong, Turkey and Taiwan lines the product pages state that port speed drops to **1Mbps** once you exceed the monthly allowance. No suspension, no extra charge, just a very slow pipe until the cycle resets. One review of the Tokyo China-optimized line reports something stricter there: service suspended outright on overage. The Tokyo product page I read lists the standard 1Mbps throttle instead, so confirm which rule applies to the exact plan you're buying before you put anything important on it. 👉 [Compare the plan pages before you commit](https://bytevirt.com/aff.php?aff=2324)

**Refunds.** This is where the official help center is more useful than any review. A refund requires all of: the request within **7 days of account registration**, and it being a new customer's first service. Requests made more than 24 hours after registration carry a **$1 processing fee**. There is no refund on Bitcoin payments, on anything other than a first service, on renewal invoices, on services suspended for AUP breaches, on upgraded services, on a dedicated IPv4 that got blocked after purchase, or on orders where a gift VPS was claimed. Traffic used also kills it: **5% of the plan allowance or 20GB, whichever comes first**, and the refund is gone. A chargeback through PayPal or your card issuer gets all your services terminated per the terms.

Some product pages add their own "non-refundable" line, and the page wins over the general policy. Taiwan Hinet and certain high-traffic Tokyo plans are flagged that way. If you want a low-risk first order, buy the cheapest plan as your first service and decide inside the first week while traffic is still near zero. 👉 [Start with the $6/half-year US-512](https://bytevirt.com/aff.php?aff=2324)

**Two smaller fees.** Restoring a cancelled or terminated VPS costs **$5**. Some account changes requested more than 24 hours after registration cost **$1**.

**Taiwan Hinet is dynamic.** The residential IP comes from Chunghwa Telecom's home broadband pool and changes on reboot. If anything you run needs a stable address, this product is the wrong tool regardless of price.

**Linux only.** Debian, Ubuntu, CentOS, AlmaLinux and similar. No Windows, so no remote desktop.

**Fair Share CPU.** You get a guaranteed slice of an EPYC 7702P core, not a dedicated one. Web serving, proxies and small backends are fine. Sustained compilation or transcoding will hit the ceiling, and cheap plans also post low fio disk numbers.

**Alipay.** Two reviews say yes, one says no. Check the payment step at checkout rather than trusting any of them, including this article.

## What "$1/month" actually costs

The $1 figure is arithmetic, not a billing option. **$6 per half-year is $12 per year**, paid as $6 up front, and it only looks like $1/month once you divide it.

That matters for two reasons. Longer prepay means more exposure if you don't like the box, and the headline number hides the real comparison. The LA CN2 GIA 512 is $5.50/month or $66/year, which is the same money with no annual discount at all. The Tokyo 512MB box is $16.88/year, roughly $1.41/month, and it's listed on annual billing.

If the widely circulated 20% code works, $6 becomes $4.80 per half-year and $5.50 becomes $4.40/month. Nothing to sneer at, but a discount on a plan you'll abandon in week two is still a loss. Buy a short cycle first, then commit.

## Which plan for which job

- **Learning Linux, Docker, a throwaway lab:** US-512, $6 per half-year. Nothing cheaper here makes sense.
- **A blog or small site with a global audience:** US-2048 at $2.50/month. Two cores and 2GB is the floor at which a database plus a web server stops fighting itself.
- **Visitors in mainland China, especially Telecom:** LA CN2 GIA 512 at $5.50/month, or the 2GB plan at $16.50/month if the site does real work.
- **Low latency across Asia:** Tokyo 512MB at $16.88/year or Singapore at the same price. Singapore suits Southeast Asian traffic better; Tokyo suits Japan and Korea.
- **You need a residential-looking IP:** HK-ISP or JP-ISP from around $5.50/month, or Taiwan Hinet at $30/month for the Chunghwa pool.
- **You need a fixed IP, Windows, or heavy sustained CPU:** none of these plans. Take the Hinet product off your list entirely, and look at a provider that sells dedicated cores.

A purely Western audience doesn't need CN2 GIA, and paying the premium for it is the most common way people overspend here. The brand is also young, dating to around 2023 by the reviews' account, so if you need a decade of operating history before you trust a host, that's a real reason to look elsewhere.

## The one promo code worth typing

`4XCFWA2AC3` shows up in three separate listings as 20% off new orders, which is the strongest cross-source signal in this whole lineup. It has not been verified at a live checkout. Paste it into the promotional code box, hit **Validate Code**, and accept whatever it says. Some sale-priced plans may be excluded, and every other code floating around appears in only one place, so I'm not repeating them here.

## Before you pay

Three things to confirm on the page you're actually ordering from: whether Alipay appears at checkout if you need it, whether that specific plan is marked refundable, and which overage rule applies to its line. Those answers decide more about your experience than the CPU model does.

For most readers the sensible first order is the US-512 at $6 per half-year, or the LA CN2 GIA 512 at $5.50/month if China latency is the whole reason you're here. Ping `154.17.30.96` first. If the number looks good from your city, 👉 [pick the plan that matches your users' location](https://bytevirt.com/aff.php?aff=2324) and start short.

# windsor.ai g2 reviews: 4.4/5 from 98 ratings, which complaints actually matter, and what the $19 plan really costs

Windsor.ai holds **4.4 out of 5 on G2 from 98 reviews** as of December 2026. The reviewers who like it keep naming the same things: setup takes minutes, the ad and analytics connectors work, and automated syncs replace a weekly manual export. The low scores come from a different place, mostly billing and connector reliability. Paid plans start at **$19/month billed annually**, which means roughly $228 charged once, not $19 taken from your card each month.

Below is what those 98 reviews add up to, which of the five complaint categories will actually affect your work, the limits that don't show up in the G2 summary, and the plan each type of buyer ends up on.

> **Verdict:** start on the free plan and connect the one source you care about (1 user, 1 data source, 1 account, last 30 days of data). If the connector holds, Basic at $19/month billed annually covers 3 sources and 75 accounts. If an annual charge is a dealbreaker, the monthly rate is $23 on Basic.
> 👉 [Check the current Windsor.ai plans and prices](https://windsor.ai/pricing/?fpr=li-353182)

## Windsor.ai pricing: six plans, counted by sources and accounts

Two numbers decide your bill. A **source** is a platform (Google Ads, Shopify, HubSpot). An **account** is one login inside it (one ad account, one GA4 property). Facebook Ads, Facebook Pages and Instagram count as three separate sources, and each Google Sheets tab counts as an account. If either number goes over a plan's cap, you move up a tier.

| Plan | Sources and accounts | Annual billing | Monthly billing | Sign up |
| --- | --- | --- | --- | --- |
| Free | 1 source, 1 account, last 30 days of data, 5 destination tasks | $0 | $0 | [Start on the free plan](https://windsor.ai/pricing/?fpr=li-353182) |
| Basic | 3 sources, 75 accounts, 5 daily destination tasks, daily sync | $19/mo | $23/mo | [Check Basic](https://windsor.ai/pricing/?fpr=li-353182) |
| Standard | 7 sources, 75 accounts, unlimited destination tasks, hourly sync | $99/mo | $118/mo | [Check Standard](https://windsor.ai/pricing/?fpr=li-353182) |
| Plus | 10 sources, 200 accounts | $249/mo | $299/mo | [Check Plus](https://windsor.ai/pricing/?fpr=li-353182) |
| Professional | 14 sources, 500 accounts, automatic account adding, 15-minute syncs | $499/mo | $598/mo | [Check Professional](https://windsor.ai/pricing/?fpr=li-353182) |
| Enterprise | Custom connector development, SSO, white-labeling, dedicated account manager, invoice billing | Quote | Quote | [Request Enterprise pricing](https://windsor.ai/pricing/?fpr=li-353182) |

Every connector and every destination is available on every plan; the tiers only change how many platforms and accounts you can attach, how many destination tasks you can run, and how often data refreshes. Paid plans include unlimited users, which sounds generous until you look at how permissions work (more on that below).

The most expensive step in the lineup is Basic to Standard. A fourth platform takes you from $19 to $99 a month, because Basic stops at three sources. The 76th account does the same thing in reverse: Basic and Standard both stop at 75, so a shop running three platforms across 80 ad accounts pays for Plus at $249.

## What the 4.4/5 on G2 is built on

G2's summary of the reviews groups the praise into five buckets by how often each comes up: quick setup (15 mentions), an intuitive interface (12), easy connections to ad platforms and analytics tools (10), less manual reporting work (10), and responsive support (10). The reviews behind those numbers are specific enough to check.

**Setup speed.** Alexandre D., a small-business reviewer, gave 5/5 on December 4, 2026, after pulling Google Ads, Google Business Profile and GA4 into a ChatGPT workflow: "I also found Windsor.ai very easy to set up."

**Connecting ad accounts.** Giju Thomas M. (4.0, November 30, 2026) wrote that "it was very easy to connect my Google and Facebook ad accounts" and that multiple connections make it easier to handle several client accounts.

**The MCP route into Claude and ChatGPT.** Edwin E., an operations manager at a marketing agency, described months stuck in Meta's app approval process before getting there: "5 minutes setting up Windsor.AI, 2 minutes setting up Claude/ChatGPT." A verified reviewer on August 5, 2026 said the Claude connection saves their team about ten hours a week and removed the need for a part-time analyst.

**Support.** Michael S. (mid-market, 4.0) writes that "the support is great" and that feature requests get implemented promptly. One user reports a real problem being escalated to Windsor.ai's developers in a single day; another says a connector issue was fixed in 15 minutes. Those are individual accounts, not a service-level guarantee.

**Price against the alternatives.** An enterprise reviewer titled their 4.5/5 review "Cheaper Than Funnel & Supermetrics, comes with more connections and a handy MCP Server."

## The G2 complaints that will actually change your day

G2's summary lists five weaknesses. Two of them are cosmetic for most buyers, and three will cost you time or money if they land on you. Here is what each one means in practice.

### 1. The $19 headline is an annual charge

This is the one that produced the 0/5 reviews, and it is the single most useful thing to understand before you enter a card number. Uros M. (mid-market, **0.0/5**, June 19, 2026): "They promote a $19 a month plan and charge you yearly without you noticing." A second verified user, also 0.0/5: "no notification of upcoming renewal, no cancellation or options even on day of invoice processing of renewal for annual plan."

The mechanics explain the anger. $19 is the annual-billing rate, so the first invoice is about $228. The monthly rate on Basic is $23, about $276 over a year, and it exists. If you want the flexibility, take it. Windsor.ai's terms also state that all sales are final and refunds are not issued, including for prepaid monthly fees, which makes the choice between annual and monthly the only real protection you have.

**When annual is fine:** you have already tested the connector on the free plan, you know the source count will not change mid-year, and you will remember the renewal date. Put it in your calendar the day you buy.

👉 [Compare the annual and monthly rates on the pricing page](https://windsor.ai/pricing/?fpr=li-353182)

### 2. Connectors occasionally need re-authentication

Five reviews mention authentication failures and specific integrations breaking. Anni P., a CEO at a small business, gave 4.0/5 on December 1, 2026 and wrote: "Most of the time, we have some problems with the connectors to Data Studio and when sending PDF reports." A 4.5/5 reviewer notes that "the platform connections / authentications occasionally fail without reason," including destination tasks pointed at BigQuery.

**When this is acceptable:** your reporting is not customer-facing at 9 a.m. every morning, and someone on the team can re-authorize an account when it drops. If you run live dashboards for clients, budget for a person who watches sync status.

### 3. Refresh speed and visibility are tiered

Six reviews mention slow syncs and poor visibility into when data last refreshed. The plans explain part of it: Basic runs daily scheduled syncs with a five-task daily cap, Standard adds hourly syncs, and 15-minute refreshes only arrive on Professional at $499/month. Reviewers also describe caching rather than live API calls, which makes Windsor a poor fit for live alerting.

**When this is acceptable:** daily numbers for yesterday's spend and revenue. If you optimize campaigns intraday, you want hourly or better.

### 4. Social data comes in, but does not go out

Jan Sytze H. (4.5/5, November 28, 2026) wanted to leave messages and publish posts through Windsor.ai and found the social side mostly inbound. Read that as a data-collection tool for social platforms, not a publishing tool.

**When this is acceptable:** almost always. You are buying a pipeline into a warehouse or an AI assistant, and posting is a job for a social scheduler.

### 5. Configuring a destination has a learning curve

Five reviews mention a learning curve, hard-to-find guidance and complex configuration. A 5/5 reviewer puts it fairly: "Some configurations can take time to fully understand, especially when setting up custom data pipelines or advanced transformations." An enterprise reviewer adds that there "is a bit of a learning curve when you first configure a destination, but that goes for every tool." Michael S. found adding a new column to an existing Power BI connection "not very intuitive."

**When this is acceptable:** you have set up a warehouse table before. If nobody on your team has, plan for an afternoon on the first destination task, not five minutes.

## Limits you won't find in the G2 summary

**The free plan stops at 30 days.** One user, one source, one account, and only the last 30 days of data. Backfilling older history is a paid feature. Paid plans can load up to 10 years of history, subject to each platform's API, and each backfill counts as one scheduled sync on Basic.

**Unlimited users, no per-account permissions.** Every paid plan allows unlimited users, and everyone in the workspace can see every account connected to it. There is no setting that limits one analyst to one client's ad accounts. An agency that needs that separation has to run a second team on its own subscription. This is the practical version of the G2 complaint about datasets restricting broader team use, and it cuts both ways: cheap seats, coarse control.

**No no-code transformation layer.** Windsor.ai offers formula-based custom fields and a Blended Data connector for cross-source metrics, such as Meta Ads spend against Shopify revenue. It has no equivalent of Adverity's no-code transformations or Data Mapping for standardizing metric definitions, and it does not convert currencies; each account keeps its own. Anything heavier belongs in SQL or dbt after the load, and there are Windsor.ai dbt packages for Meta Ads and Salesforce on BigQuery.

**No folders for destination tasks.** Tasks are managed by naming and searching. Agencies running 40 client tables should agree on a naming convention on day one.

**No reading CSV files straight from email.** You save the attachment first, then load it with the File connector.

**AI write actions exist, with guardrails.** Claude and ChatGPT can create, pause and adjust budgets on Meta, Google, TikTok and LinkedIn ads through the MCP server, and Windsor.ai's setup asks the model to confirm intent before each change. New campaigns created on Meta and Google Ads default to paused.

👉 [Open the pricing page to match your source and account count to a plan](https://windsor.ai/pricing/?fpr=li-353182)

## Who should buy Windsor.ai, and who should not

**Buy it if** you are a growth or user-acquisition team pushing ad, analytics and CRM data into BigQuery, Snowflake or a BI tool, and you would rather not maintain dbt sources and API credentials yourself. The same buyer gets a second benefit from the MCP server: the data lands in Claude or ChatGPT without a separate integration project. Small agencies with many accounts under one brand fit well, because 75 accounts on a $19 plan is unusual in this category.

**Skip it if** you need per-client or per-brand permission isolation, a governed metric layer with no-code transformations, or 15-minute refreshes on a small budget. Adverity handles the first two with workspace isolation, custom data quality rules, Data Mapping and no-code transformations. It prices by quote across three annual tiers, allows 25 to 100 million rows a month, and has no free plan or self-serve signup. Vendr's reported contracts run from $13,090 a year at the low end to a $53,650 median and $168,420 at the top. That is a different purchase, for a different buyer.

One comparison worth knowing: Windsor.ai and Adverity both sit at 4.4 stars on G2, but Adverity's score comes from 331 reviews against Windsor.ai's 98, and Windsor.ai's per-dimension scores rest on 33 to 65 responses each. A handful of new reviews can move those numbers.

## FAQ

**Is the 4.4/5 on G2 reliable?**
It is a real score from 98 reviews across two G2 profiles and five categories, and the star distribution is consistent with the written reviews: mostly 4s and 5s, with a small cluster of 0s about annual billing. The sample is small enough that the score moves easily, so read the recent critical reviews rather than the average.

**Is $19 a month or a year?**
$19/month is the annual-billing rate on Basic, charged as roughly $228 once a year. Paying monthly costs $23, or about $276 a year.

**Is there a free plan?**
Yes, a permanent free plan with no card required: 1 user, 1 data source, 1 account, last 30 days of history, 5 destination tasks. The pricing page also lists a 30-day trial with a wider set of limits before the account drops to the free tier.

**Can it connect to Claude and ChatGPT?**
Yes, through Windsor.ai's MCP server, added by URL. Read actions pull data in; write actions can change campaigns and budgets, with confirmation requested before each change.

**How many ad accounts can I connect?**
75 on Basic and Standard, 200 on Plus, 500 on Professional. Watch the counting rules: Facebook Pages and Instagram each use a source on top of Facebook Ads, and each Google Sheets tab counts as an account.

## How to choose, and two things to check before you pay

Run the rule against your own numbers. Three platforms and under 75 accounts: Basic at $19/month annually. A fourth platform: Standard at $99, the steepest jump in the lineup. More than 75 accounts on three platforms: Plus at $249, because the account cap triggers before the source cap. Need 15-minute data: Professional at $499. Need SSO, invoice billing or a connector that doesn't exist yet: Enterprise, by quote. Need client-level isolation or a governed transformation layer: Adverity, at a much higher entry price.

Two things to confirm on the checkout screen. First, whether the card is being charged for twelve months at once or month to month, and whether any renewal notice will reach the right inbox. Second, whether your source and account count still fits after you add the Instagram account and the second Sheets tab you forgot about.

👉 [Start on the free plan, test your own connector, then upgrade to Basic](https://windsor.ai/pricing/?fpr=li-353182)

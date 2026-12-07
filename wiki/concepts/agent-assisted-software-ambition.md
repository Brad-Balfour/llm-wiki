---
type: concept
title: 'Agent-Assisted Software Ambition and Verification'
# prettier-ignore
aliases: ["We should be more ambitious with the software we build"]
# prettier-ignore
tags: ["ai-agents","software-engineering","testing","verification"]
wiki_slug: agent-assisted-software-ambition
created: 2026-11-04
updated: 2026-12-06
confidence: medium
# prettier-ignore
provenance: [{"source_item_id":"20261026-tldr:general-006","url":"https://danluu.com/ambitious/"},{"source_item_id":"20261203-tldr-014","url":"https://x.com/addyosmani/status/2128026328871952420"}]
---

# Agent-Assisted Software Ambition and Verification

[Dan Luu](https://danluu.com/ambitious/) argues that coding agents change the cost of projects enough to reconsider work previously dismissed as impractical. A personal tool can meet a "works for me" bar without meeting the much higher bar for a maintained product. The claimed speedups in his post are personal observations, not controlled benchmarks.

## Build more, but make correctness observable

Luu points to Michael Malis's pgrust work: testing the rewrite uncovered real PostgreSQL bugs, providing value even if the rewrite itself never succeeds. He also describes tailored tools for his own development bottlenecks, including a regex engine and a ripgrep fork. Reduced implementation effort can make narrow, bespoke tools worthwhile, while the cost of independent verification and maintenance remains.

His board-game example illustrates the verification gap: when a model claimed to implement a technique incorrectly, he needed enough domain understanding to identify and correct the error. He argues that the gap between what models can implement and verify can grow as the problems undertaken become more ambitious. In the appendix, Yossi Kreinin cautions that poorly understood black boxes, unclear success criteria, overfitted optimizations, and maintenance costs can make greater ambition counterproductive. Luu discusses self-checking approaches and property-based testing as possible responses, not proof that every project is easily verified.

The commute discussion asked whether a project can be valuable even if it does not ship and how engineers can test increasingly large generated systems. Its emphasis on independent checks, property-based tests, and explicit correctness evidence is an application of the article, not a guarantee that formal methods suit every project. See [Human Understanding in Agentic Coding](human-understanding-in-agentic-coding.md).

## Addy Osmani on choosing what to build when implementation gets cheaper

Osmani uses the change from steam-powered line shafts to individual electric
motors to illustrate why adopting a faster tool can leave the old constraints
intact. Small assignments reveal only a narrow range of agent capabilities.
Greater output also increases the volume of weak work, much as cheaper printing
increased the need for editors and other ways to assess credibility.

The 2×, 5×, 10× and 100× ladder asks which projects become worthwhile at
successively lower costs and which constraints take over. The numbers are
thought experiments. Divide an estimate by 30 and identify genuinely fixed
constraints, habits inherited from slower implementation, and verification that
would need to exist to justify the shorter schedule.

Osmani gives four product applications.

1. Revisit the already agreed backlog and make the acceptance and release checks
   keep pace with completed work.
2. Explore disputed designs with several working prototypes, dogfood them, and
   narrow through usability tests, cohorts or fake-door tests and finally an A/B
   test where the available traffic supports it.
3. Build small experiments around unfamiliar demand such as an API, mobile app
   or integration. Set a usage threshold, a decision date and limited exposure
   up front. Maintenance includes support, documentation and security, so cheap
   prototypes need an explicit decision before becoming enduring commitments.
4. Prototype what a new entrant would build. Internal tools and customer
   workarounds can reveal product opportunities. The Intel example illustrates
   a change of business direction. Distribution, trust, sales and support
   still constrain a new product.

The essay identifies three constraints on validated output: verifying the work,
deciding whether it deserves to ship, and ending weak bets on time. Track
reverts, time from evidence to decision, and the share of missed-threshold
experiments actually stopped by their deadline. Rising reverts suggest the
checks need work before throughput rises again. Keep failed attempts in
`IMPOSSIBLE.md` with the original task, prompt, context and failed check. Retry
as models and checks improve. Start with one ambitious existing task, specify
what success looks like, and keep the experiment within the token budget.

The commute discussion asked how to expand discovery without committing to
long-term maintenance and whether an aggressively shortened estimate reveals a
real limit. The original article was recovered during intake. Its illustrations
and image-based tables include the [ambition ladder](https://pbs.twimg.com/media/HYgU7EvaIAAYfgh.png),
[constraints on scaling](https://pbs.twimg.com/media/HYgVTVxa8AAW9nq.png), and
[measures for earning the next increase](https://pbs.twimg.com/media/HYgVZINagAAUlFb.png).
[Your Ambition is your Agent's Bottleneck](https://x.com/addyosmani/status/2128026328871952420)

<!-- source-item-id: 20261203-tldr-014 -->

## Sources

<!-- source-item-id: 20261026-tldr:general-006 -->

- Dan Luu, [We should be more ambitious with the software we build](https://danluu.com/ambitious/).

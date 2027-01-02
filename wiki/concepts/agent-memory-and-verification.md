---
type: concept
title: 'Agent Memory and Verification'
aliases: []
tags: ['ai-agents', 'developer-tools']
wiki_slug: agent-memory-and-verification
created: 2026-11-17
updated: 2027-01-01
confidence: medium
# prettier-ignore
provenance: [{"source_item_id":"20261109-tldr-ai:ai-004","url":"https://www.anthropic.com/research/components-of-agent-memory"},{"source_item_id":"20261229-tldr-ai-006","url":"https://supermemory.ai/learner-1/"}]
---

# Agent Memory and Verification

[Anthropic's engineering report](https://www.anthropic.com/research/components-of-agent-memory)
describes selectively retaining task experience and revisiting source
material in a later consolidation pass it calls dreaming. A Pokémon
comparison at roughly 10,000 steps found 413 memory files and one badge for
Sonnet 3.7, and ten files and four badges for Fable 5. These were individual
runs with different models. An offline pass also corrected a mistaken
landmark note that had misdirected the agent.

On a repeated database task, Opus 5 improved its mean reward from 0.564
to 0.828 with persistent memory. It tested hypotheses after mistakes and saved
rules with evidence. In Anthropic’s 25-question evaluation over a 350,000-file
company corpus, a developed wiki plus search scored 61% versus 53% for search
alone. Building the wiki took 128 agent sessions. In a separate contract
evaluation, concurrent writes to one shared table retained 41 of 57 graded
facts. After assigning each source document to one writer and preserving
contract wording, all 57 survived. The change combined ownership and faithful
capture, so it does not isolate either intervention.

## Discussion with Mastra as a comparison

[Mastra Observational Memory](https://mastra.ai/docs/memory/observational-memory)
uses an Observer to turn older messages into dated observations and a
Reflector to condense accumulated observations. Recent messages stay in
context and older history can be represented compactly. Mastra also exposes
working memory and semantic recall. [Knowledge](https://mastra.ai/blog/introducing-knowledge)
adds shared, scoped pages that agents can search, read and update. Mastra's
[LongMemEval results](https://mastra.ai/blog/observational-memory) and
Anthropic's game and document evaluations measure different tasks.

The commute proposed using observations for session continuity and an explicit
verification step to promote selected lessons to a shared knowledge base.
Keep original transcripts and tool results available as evidence. Before
promoting a lesson, check it against the sources, test important hypotheses,
record provenance and uncertainty, and assign write ownership or merge changes
safely. Keep a small index in context and retrieve supporting pages as needed.
A reflection pass can compress observations. A verification pass checks
whether the claim deserves reuse. Track answer quality, token cost and
stale-fact repair when evaluating the combined design.

<!-- source-item-id: 20261109-tldr-ai:ai-004 -->

## Who maintains the memory?

The December 29 TLDR AI summary raised a cost question. If an agent can
improve its memory by revisiting old notes, how much of that work needs
the model that handles the original task? Prasanna AP and Dhravya Shah's
[December 22 introduction to Learner-1](https://supermemory.ai/learner-1/)
describes a specialist model for this work. The original reference had
failed to find the authors. The announcement names both, and
[Supermemory's company page](https://supermemory.ai/about/) identifies
Shah as founder of the San Francisco company.

### Adding Learner-1 to an existing agent

The agent keeps its harness, task model and tools. It sends material such
as a conversation to Supermemory through the memory API. Learner-1 writes
the memory, combining related notes, correcting earlier facts and retiring
stale information. The agent can search the resulting records for context
on a later turn. For example, a new address can update an existing profile
so a later request for directions uses the current address.

Supermemory calls this consolidation dreaming. In its cloud deployment,
the share of writes that updated existing memories rose from 6% to 24%
after the model change. That measures how often the system revised a
record. To test whether those revisions helped, the company kept the
answering model fixed and asked 262 questions about ten people over
fourteen months of correspondence. With 50 search results, Supermemory
reported 94.3% accuracy at $0.028 per task, including memory writes.
With ten results it reported 88.5% at $0.014. The comparison with notes
written by GPT-6.3 Astra reached 98.5% at $0.099. The tradeoff depends
on how much recall the task needs.

### Which integrations are available?

The discussion asked specifically about Mastra and Claude Managed Agents.
Supermemory lists Mastra, the Vercel AI SDK, the OpenAI SDK, LangChain,
LangGraph and CrewAI. It also offers plugins for Claude Code, Codex,
Cursor and OpenCode, plus a remote MCP server. The Claude Code plugin
covers a different product from Claude Managed Agents. The discussion
identified no dedicated Managed Agents integration. A remote MCP connection
was a possibility to verify, including how the agent would authenticate
and when it would write memories.

### What does it cost to run?

[Supermemory's pricing](https://supermemory.ai/pricing/) lists monthly
credits as of January 1, 2027. Free includes $5, Pro costs $19 for $20
in credits, Max costs $100 for $130 and Scale costs $399 for $600.
The memory model is included. Plain text ingestion costs $5 per million
Supermemory tokens and retrieval costs $5 per million searches. Both
draw from the same balance. For example, 500,000 plain text tokens and
500,000 searches would use the entire free allowance.

The free local binary supports up to 10,000 stored documents. The memory
engine is proprietary, even though the plugins and SDKs have open
licenses. Scale and Enterprise also offer private deployments. The
announcement confirms Learner-1 in Supermemory Cloud. Which model the
local binary uses was left open in the discussion.
<!-- source-item-id: 20261229-tldr-ai-006 -->

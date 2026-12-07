---
type: concept
title: 'Eval-Driven Development for Agents'
aliases: []
tags: ['ai-agents', 'developer-tools']
wiki_slug: eval-driven-development-for-agents
created: 2026-11-19
updated: 2026-12-06
confidence: medium
# prettier-ignore
provenance: [{"source_item_id":"20261112-tldr-dev:dev-002","url":"https://www.langchain.com/blog/what-is-eval-driven-development"},{"source_item_id":"1a2318bcddbe96e3:002","url":"https://airbnb.tech/ai-ml/from-weeks-to-a-day-how-we-made-llm-evaluation-fast-enough-to-iterate-on/"}]
---

# Eval-Driven Development for Agents

Divya Santhanam outlines an evaluation loop for building agents. Start with
one observable behavior and specify when it should happen, which actions
are prohibited, and which existing behaviors must keep working. Build a
dataset from representative cases and known failures, then compare
experiments on the same examples.

A passing case can hide a regression elsewhere. Run evaluations in CI to
catch regressions and collect production failures as new examples. The
commute discussion verified Santhanam's byline and LangChain as publisher
before requesting the save.

## Reuse the evaluation baseline between iterations

Airbnb reports cutting evaluation iteration from weeks to about a day. The TLDR
summary describes caching generated references and judge scores so engineering
changes can be compared against a stable baseline. The team uses small LoRA
adapters for targeted changes and still runs representative inputs through the
full pipeline to catch interactions between components. The two levels of
checking let the team iterate locally while retaining evidence about system
behavior. [Airbnb Engineering's evaluation write-up](https://airbnb.tech/ai-ml/from-weeks-to-a-day-how-we-made-llm-evaluation-fast-enough-to-iterate-on/)

<!-- source-item-id: 1a2318bcddbe96e3:002 -->

## Sources and related entries

- [Divya Santhanam, What Is Eval-Driven Development?](https://www.langchain.com/blog/what-is-eval-driven-development)
- [Agentic Engineering Maturity](agentic-engineering-maturity.md)

<!-- source-item-id: 20261112-tldr-dev:dev-002 -->

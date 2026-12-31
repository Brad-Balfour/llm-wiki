---
type: tool
title: 'Standard Agents'
aliases: ['Standard Agents Builder', 'Standard Agent Specification']
tags: ['ai-agents', 'agent-harnesses', 'durable-execution', 'observability']
wiki_slug: standard-agents
created: 2026-12-31
updated: 2026-12-31
confidence: high
# prettier-ignore
provenance: [{"source_item_id":"url_1985870383914840","url":"https://standardagents.ai/"},{"source_item_id":"url_2a77307abc779006","url":"https://standardagentspec.org/"},{"source_item_id":"url_6a0b87d0a9a05cbc","url":"https://standardagents.ai/docs/introduction/architecture"}]
---

# Standard Agents

[Standard Agents](https://standardagents.ai/) provides a local development
environment and production hosting for agents built to the open Standard Agent
Specification. Builder shows how prompts, models, tools, and subagents connect.
Its inspector lets a developer replay a failed request, see which tool timed
out, and check token usage and cost for each model request.
<!-- source-item-id: url_1985870383914840 -->

## What travels with an agent?

Justin Schroeder introduced the [Standard Agent Specification](https://standardagentspec.org/)
at AI Engineer 2026. The aim is to let developers package an agent and run it
on any compatible runtime. The definition names the model and provider, sets
the prompt and available tools, and specifies limits such as the number of
turns. A parent agent can call a specialist like a tool. The specialist works
in its own context, so it can use a model and tools suited to its task.
<!-- source-item-id: url_2a77307abc779006 -->

## How delegation works in Builder

In the [architecture example](https://standardagents.ai/docs/introduction/architecture),
a repository assistant delegates a GitHub issue to a triage agent. The triage
agent reads the issue, applies labels, and returns a report. Builder links the
child thread to the parent while keeping their messages and files separate.
Each thread runs in a Cloudflare Durable Object with its own SQLite database
for conversation history, execution state, and logs.
<!-- source-item-id: url_6a0b87d0a9a05cbc -->

## Related

- [Long-Running Agent Harnesses](../concepts/long-running-agent-harnesses.md)
- [Ramp Laminar](ramp-laminar.md)

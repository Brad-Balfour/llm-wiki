---
type: tool
title: 'Reverse API Engineer'
aliases: ['reverse-api-engineer']
tags: ['developer-tools', 'ai-agents', 'apis']
wiki_slug: reverse-api-engineer
created: 2026-12-27
updated: 2026-12-27
confidence: medium
# prettier-ignore
provenance: [{"source_item_id":"1a2a2d99174b2c76:14","url":"https://github.com/kalil0321/reverse-api-engineer"}]
---

# Reverse API Engineer

<!-- source-item-id: 1a2a2d99174b2c76:14 -->

Brad asked how [Reverse API Engineer](https://github.com/kalil0321/reverse-api-engineer)
turns a website interaction into a reusable client. The project describes
a browser session driven by a person or an agent. A model uses the HTTP
traffic from that session to generate client code in a language such as
Python or TypeScript. The resulting client can make ordinary HTTP requests
without rendering the page for each call.

## What the client covers

An observed search can supply examples of request parameters and response
fields. A single search gives little evidence about other operations,
pagination or error handling. The discussion raised the maintenance cost of
depending on an undocumented interface. A service change can invalidate the
generated types, and an expired session can change the result. Test the
client against the intended workflow before relying on it.

## Where the agent fits

The repository documents a coding skill for Claude Code, Codex, Cursor and
OpenCode. Its agent mode can use browser MCP tools or a browser CLI during
capture. The discussion also considered wrapping the generated client as
a separate agent tool. The documented output is client code with usage
examples.

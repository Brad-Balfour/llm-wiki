---
type: tool
title: 'tldraw MCP'
aliases: ['tldraw MCP server']
tags: ['developer-tools', 'mcp', 'collaboration', 'canvas']
wiki_slug: tldraw-mcp
created: 2026-12-13
updated: 2026-12-13
confidence: high
# prettier-ignore
provenance: [{"source_item_id":"1a2650cea4a9cab1-item-03","url":"https://tldraw.dev/blog/building-the-tldraw-mcp-changed-how-we-think-about-the-browser"}]
---

# tldraw MCP

Brad asked what tldraw is during the December 12 commute. It is a browser-based
infinite canvas and a React/TypeScript SDK for building canvas applications.
The MCP server gives agents a way to inspect and edit a canvas that people can
also work on. For example, an agent can update a diagram in the same file that
a person is reviewing.

The TLDR Dev reference describes why the MCP server uses the user's existing
browser tab. The editor relies on browser APIs for text measurement, rich-text
rendering, and image export. A cloud browser handled reads and screenshots,
but latency accumulated across a series of edits. Using the tab where the
file was already open reduced that delay. tldraw also changed its sync logic
so the agent's edits could reach the canvas while the tab was in the background.

## Source Notes

[How we built the tldraw MCP server around the browser](https://tldraw.dev/blog/building-the-tldraw-mcp-changed-how-we-think-about-the-browser),
saved from the December 11 TLDR Dev edition during the December 12 commute.

<!-- source-item-id: 1a2650cea4a9cab1-item-03 -->

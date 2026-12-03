---
type: tool
title: 'MindRoom Chat'
aliases: []
tags: ['ai-agents', 'developer-tools']
wiki_slug: mindroom-chat
created: 2026-12-02
updated: 2026-12-02
confidence: medium
# prettier-ignore
provenance: [{"source_item_id":"1a20df778ff58aa7:005","url":"https://www.nijho.lt/post/orchestrating-orchestrators/"}]
---

# MindRoom Chat

Bas Nijholt uses a shared room with a persistent thread per coding task.
Compact cards show the task title, recent agent activity, worktree or PR,
and reply state. Needs You, Working, Later and Done group the cards by
what the operator needs to do next. The PR and worktree views come from
plugins. In the author's own use, about 15 concurrent sessions are typical
and 40 is a peak. [Orchestrating orchestrators](https://www.nijho.lt/post/orchestrating-orchestrators/)

<!-- source-item-id: 1a20df778ff58aa7:005 -->

The commute discussion asked how context switching works and whether the
tool is open source. Individual agent conversations retain their own
context while the compact view helps the human find and resume a task.
Parent agents can run their own subagents. The author describes the chat
client as Apache-2.0 and links to a hosted service.

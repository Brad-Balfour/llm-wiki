---
type: tool
title: 'Atlas Codebase Map'
aliases: ['papapitufo/atlas']
tags: ['developer-tools', 'claude-code', 'architecture', 'visualization']
wiki_slug: atlas-codebase-map
created: 2026-12-13
updated: 2026-12-13
confidence: high
# prettier-ignore
provenance: [{"source_item_id":"1a26505e9312bc76-item-06","url":"https://www.robimoller.com/blog/article/2026/12/visualizing-code-helps-a-lot"}]
---

# Atlas Codebase Map

Atlas is a Claude Code plugin that produces an interactive browser page for
exploring a repository's architecture and recent changes. The December 11
commute discussion asked where the boxes appear and what a developer can do
with them. The page opens with a box for the application. Double-click a box
to expand it in place, from broad areas such as the frontend or database down
to groups and files. A layout engine positions the boxes, and Atlas remembers
manual placement. Arrows show connections between the open groups.

Claude writes a model that names components and assigns files to them. The
builder adds evidence from imports, database schemas, outside services, and Git
history. A developer reviewing a change can select commits on the timeline,
see which components were affected, then drill down to the relevant files and
diffs. The Claude Code hooks also record code-changing turns, including edits
in the working tree, and refresh the local page. Refresh the published copy by
running Atlas again.

In the article, Robi Möller uses Atlas to explore the Pi coding harness. The
map shows the CLI and desktop wrappers and puts changes spanning several
commits in the context of the components they touch. He returned to Claude
Code when the map provided too little detail to locate the main agent loop.

The discussion also asked how component questions work and what the artifact
contains. In the published Claude artifact, a component question can use code
bundled with the map. Atlas documents local generation with `/atlas local`
and a `--no-source` builder option for omitting that bundled code.

## Source Notes

[Visualizing code helps a lot](https://www.robimoller.com/blog/article/2026/12/visualizing-code-helps-a-lot),
saved from the December 11 TLDR General commute. The
[Atlas project README](https://github.com/papapitufo/atlas) documents the
browser layout, change timeline, hooks, and publishing options.

<!-- source-item-id: 1a26505e9312bc76-item-06 -->

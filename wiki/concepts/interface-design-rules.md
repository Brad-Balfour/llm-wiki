---
type: concept
title: 'Interface Design Rules'
# prettier-ignore
aliases: ["Safer visual design rules"]
# prettier-ignore
tags: ["design","interfaces","accessibility","visual-hierarchy"]
wiki_slug: interface-design-rules
created: 2026-07-21
updated: 2026-12-27
confidence: medium
# prettier-ignore
provenance: [{"source_item_id":"url_6a9411cbc658c2c3","url":"https://anthonyhobday.com/sideprojects/saferules/"},{"source_item_id":"1a25073cb7646cfc:6","url":"https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb"},{"source_item_id":"1a2988ddef0f9cc4:07","url":"https://github.com/PostHog/tastelab"},{"source_item_id":"1a2a2d99174b2c76:15","url":"https://github.com/Jakubantalik/transitions.dev"}]
---

# Interface Design Rules

Interface heuristics can improve a design's baseline legibility and consistency
when they are used as prompts for judgment rather than substitutes for user
testing. They are especially useful for preventing common visual-hierarchy and
interaction mistakes early in implementation.

## Key Ideas

- Clear hierarchy, contrast, spacing, and predictable interaction affordances
  make an interface easier to scan and use.
- Rules are most useful when they explain the failure mode they are avoiding,
  so a designer can recognize when an exception is justified.
- Accessibility and real task completion remain stronger evidence than a
  checklist alone.

## Reviewing generated interfaces

In [LLM UI Smells & How to Avoid Them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb),
GitHub user birep asks whether each visual choice helps someone understand
the interface, notice a state change or take the next action. The December 7
discussion asked for all eight patterns and their practical fixes.

1. **Decorative monospace labels.** Remove technical-looking labels that repeat
   a heading. Reserve monospace for values such as serial numbers or terminal output.
2. **Implementation details in user copy.** Use the language of the task.
   Mention the stack, storage mechanism or internal state only when it affects a decision.
3. **Misleading status indicators.** Display a badge for a real state the user
   should notice. Animate it only while work is actually in progress.
4. **Default violet gradients.** Choose contrast and an accent that fit the
   product. Use color to establish priority.
5. **Overbuilt and nested cards.** Use spacing, dividers and type to group
   related information. Give the primary workspace room.
6. **Decorative emojis and icons.** Use a consistent icon set and keep icons
   that make controls easier to identify.
7. **Promotional filler.** Use plain labels that describe the action. Remove
   slogans and instructions already conveyed by the control.
8. **A second formula for good taste.** Cream backgrounds, editorial serif
   type and terracotta accents can become another template. Start with what
   the product needs to communicate.

The gist offers explanations involving training examples and evaluator
preferences. These are the author's hypotheses. The discussion also proposed
using the eight checks in a frontend review skill. A reviewer could identify
the element, state the user need it serves and suggest a simpler treatment
where the design adds little.

<!-- source-item-id: 1a25073cb7646cfc:6 -->

## Test a design direction before writing production code

<!-- source-item-id: 1a2988ddef0f9cc4:07 -->

[PostHog’s TasteLab](https://github.com/PostHog/tastelab) gives coding agents
a free local MCP server for gathering design feedback. An agent can present
several HTML layouts, copy variants or questions in a browser. The reviewer
rates the options, edits text or draws on a sketch. The agent receives
structured feedback and can revise the next batch or implement the selection.
Claude Code, Codex and Cursor can use this loop.

Brad asked how this compares with Claude Design. The commute discussion
framed Claude Design as a separate environment for broader prototyping and
handoff to Claude Code. TasteLab fits a short decision into the active coding
session. PostHog’s README describes the workflow without making that comparison.

## Choose motion by the change it explains

<!-- source-item-id: 1a2a2d99174b2c76:15 -->

The [transitions.dev repository](https://github.com/Jakubantalik/transitions.dev)
packages reusable CSS and React recipes as coding-agent skills. Shared timing
settings and reduced-motion support help keep interactions consistent.
The [catalogue](https://transitions.dev/transitions/) listed 66 transitions
on December 27, including 51 free and 15 Pro. Brad asked how to group them
by purpose. The discussion identified seven uses.

- **Navigation** shows where a tab, page, sidebar or carousel moves.
- **Overlays** connect a dialog, drawer, tooltip or notification to its trigger.
- **Forms** show a toggle, checkbox, slider or validation state changing.
- **Loading and AI** signal progress with skeletons, thinking indicators or streamed text.
- **Data changes** track counters, sorting, reordering and inserted or removed rows.
- **Small feedback** confirms a button press, hover or successful action.
- **Richer effects** include drag physics, confetti, image tilt and dissolves.

For a sortable list, the agent can reuse a row movement recipe so the
reader can follow an item to its new position. The same list needs a
different cue when a new row appears.

## Source Notes

### [Visual design rules you can safely follow every time](https://anthonyhobday.com/sideprojects/saferules/)

<!-- source-item-id: url_6a9411cbc658c2c3 -->

Saved from TLDR Dev, 2026-07-21.

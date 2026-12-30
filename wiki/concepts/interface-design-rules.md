---
type: concept
title: 'Interface Design Rules'
# prettier-ignore
aliases: ["Safer visual design rules"]
# prettier-ignore
tags: ["design","interfaces","accessibility","visual-hierarchy"]
wiki_slug: interface-design-rules
created: 2026-07-21
updated: 2026-12-29
confidence: medium
# prettier-ignore
provenance: [{"source_item_id":"url_6a9411cbc658c2c3","url":"https://anthonyhobday.com/sideprojects/saferules/"},{"source_item_id":"1a25073cb7646cfc:6","url":"https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb"},{"source_item_id":"1a2988ddef0f9cc4:07","url":"https://github.com/PostHog/tastelab"},{"source_item_id":"1a2a2d99174b2c76:15","url":"https://github.com/Jakubantalik/transitions.dev"},{"source_item_id":"20261228-tldr-005","url":"https://blog.mgechev.com/2026/12/23/cognitive-adaptive-ui-system1-system2/"}]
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

## Adapt the next screen to how someone is deciding

<!-- source-item-id: 20261228-tldr-005 -->

In [Cognitive-Adaptive UIs](https://blog.mgechev.com/2026/12/23/cognitive-adaptive-ui-system1-system2/),
Minko Gechev describes a browser prototype for decisions that span several
screens. The December 28 discussion asked whether it detects a shift from
browsing to focused reading. Consider two people reading the same product
page closely. One is imagining how the product would look at home. The other
is checking whether its specifications justify the price. Both are paying
attention. The second reader could benefit from a side-by-side comparison.

Gechev draws on Daniel Kahneman's two modes of thought. **System 1** forms
quick impressions through intuition and association. It keeps operating even
when **System 2** takes on deliberate comparison, skepticism and error checking.
**Balanced** is the prototype's intermediate estimate. The classifier estimates
which presentation might help next. Its signals cannot establish what someone
is thinking.

### What the browser observes

Brad asked which signals and metrics support the estimate. The discussion
identified these inputs and interpretations.

| Input                                      | Possible interpretation                                                                                                                                           |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pointer trajectories and movement patterns | Trace how someone moves between controls or pieces of information.                                                                                                |
| Scroll cadence and progress                | Steady reading can sustain an analytical estimate.                                                                                                                |
| Pauses and hesitation                      | A pause may mean careful reading or difficulty. Check the surrounding activity.                                                                                   |
| Text selection and highlighting            | Marking a passage can raise the estimate for deliberate review.                                                                                                   |
| Navigation loops and repeated A/B visits   | Returning to two options can suggest comparison.                                                                                                                  |
| Time spent in semantic regions             | Dwell on fine print, specifications or price breakdowns gives a pause context.                                                                                    |
| Optional facial landmarks                  | With explicit consent, MediaPipe measures changes from a three-second resting baseline, such as a furrowed brow or narrowed eyes. Raw video stays in the browser. |

**Is confusion a sign of analytical thinking?** The prototype scores friction
separately using hesitation, rapid back-and-forth scrolling and repeated edits.
Someone struggling with a form may need simpler wording. Adding more detail
could make the problem worse.

### How the estimate changes

Gechev reports that four layers of browser-side processing take under a
millisecond. An activity-conditioned hidden Markov model tracks probabilities
for the three states. Each update uses the previous distribution and the
activity-dependent transition probabilities, then weights the result by the
observed evidence and normalizes it. After at least 20 seconds of genuine
inactivity the estimate drifts toward Balanced.

A missing input, such as a mouse trajectory on a phone or a disabled camera,
contributes log-likelihood ratios of `[0, 0, 0]` and zero confidence weight.
The DOM labels describe the content itself. A price breakdown retains the same
label in every layout, so expanding it cannot by itself reinforce the choice
to expand it. Separate thresholds for switching into and out of a mode reduce
oscillation. People can override the view manually.

### What changes at navigation

Comparing unfamiliar numbers is easier when the same measures line up across
options. Showing denominators and base rates helps readers spot missing context.
Keeping the layout stable protects the spatial cues readers hold in working
memory. Every view keeps total prices, return terms and essential caveats visible.

- **Audio shopping** moves from a photo gallery to aligned specifications,
  isolation and distortion scales, price filters and three-year ownership costs.
- **Travel booking** breaks out fares, taxes and mandatory fees, then shows
  group totals, transit time and cancellation deadlines.
- **Science reporting** adds evidence grades, sample sizes, confidence intervals,
  searchable caveats and digital object identifiers (DOIs).

The TypeScript prototype keeps sensing and classification on the device.
Gemini Flash Live receives only compact inferred state and predicted route
metadata. Crossing a threshold triggers background generation for the likely
next screen. A cached directive or deterministic local fallback avoids a
reported 200–400 ms generation delay. Fixed layout slots keep the current
page steady until navigation.

The design fits high-consideration tasks in commerce, finance, travel and
documentation. A single-purpose tool often benefits from a fixed layout
people can operate from memory. Gechev hand-tuned the priors and proposes
opt-in calibration using aggregated feature windows, route transitions and
manual overrides. Deterministic offline replay could help fit likelihood
weights and switching thresholds. The prototype leaves their accuracy open.

## Source Notes

### [Visual design rules you can safely follow every time](https://anthonyhobday.com/sideprojects/saferules/)

<!-- source-item-id: url_6a9411cbc658c2c3 -->

Saved from TLDR Dev, 2026-07-21.

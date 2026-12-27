---
type: concept
title: 'Human Understanding in Agentic Coding'
# prettier-ignore
aliases: ["Understanding is the new bottleneck","Code explainers","Literate diffs","Micro-worlds for code understanding"]
# prettier-ignore
tags: ["ai-agents","software-engineering","code-comprehension","code-review","developer-workflow","human-oversight","collaboration"]
wiki_slug: human-understanding-in-agentic-coding
created: 2026-08-16
updated: 2026-12-27
confidence: medium
# prettier-ignore
provenance: [{"source_item_id":"1a00013ac9bf7ecf-03","url":"https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck?utm_source=tldrdev"},{"source_item_id":"1a066fbd74e24644-05","url":"https://martinfowler.com/rachels-ramblings/code-review.html?utm_source=tldrdev"},{"source_item_id":"20260929-tldr:general-005","url":"https://addyo.substack.com/p/the-code-nobody-reads"},{"source_item_id":"1a289102f67fe31d:6","url":"https://josephsmarr.com/2026/12/17/my-new-job-is-figuring-out-my-new-job/"},{"source_item_id":"1a2a2d7d50caa86f:12","url":"https://jonathannen.com/typed-languages-for-ai-coding/"}]
---

# Human Understanding in Agentic Coding

When agents can produce code faster than people can absorb it, human
understanding becomes a constraint on creative participation, not only a final
correctness check. The response is to build better comprehension artifacts and
interactive learning environments around generated systems.

## Key Ideas

- Understanding lets a person propose the next meaningful change, not merely
  approve or reject the current one.
- A raw diff is only one representation of a change; structured explainers can
  teach prerequisites, intent, intuition, and code in a more useful order.
- Quizzes act as a speed regulator by testing whether understanding kept pace
  with generation.
- Small interactive micro-worlds can let a person manipulate a system and
  build intuition faster than passive explanation alone.
- Teams also need shared spaces and vocabulary so understanding survives
  beyond one developer-agent pair.

## Understanding to Participate

Geoffrey Litt separates verification from participation. Verification asks
whether a result matches a specification or quality bar. Participation requires
a rich enough mental model to generate ideas, discuss tradeoffs, and steer the
next iteration. Better agent self-checking can reduce some verification work,
but it does not automatically supply that human mental model.

The source is the written version of a 2026 AI Engineer conference talk by a
Design Engineer at Notion. It is a practitioner thesis illustrated with
workflow examples, not a controlled comparison demonstrating that its methods
outperform ordinary review across teams or codebases.

## Explanation Artifacts and Checks

Litt's `/explain-diff` workflow produces HTML, Markdown, or Notion explainers.
The artifact teaches relevant background, states the goal and intuition before
implementation detail, and presents code in a prose-driven “literate diff”
rather than filesystem order. He still reads the raw diff, but uses the
explainer first.

An interactive quiz follows the explanation. His rule is not to send or review
code until he can pass it. This turns comprehension into an explicit gate and
counterbalances an agent loop that can otherwise outrun the human. It is a
personal operating rule from the source, not a universal merge policy.

## Micro-Worlds

The interactive examples are concrete tools for developing intuition rather
than a general architecture-analysis framework:

- A Prolog interpreter debugger lets the developer step through time, inspect
  the stack and evaluated rules, and leave notes while learning execution.
- A website-migration command center lets the developer perform a generated
  port incrementally while observing the old and new sites and the evolving
  file tree side by side.

In both cases the agent writes code that helps the person understand other
code. The point is not to delegate debugging or migration entirely, but to make
direct manipulation faster and more legible.

## From Solo Comprehension to Shared Understanding

Most detailed examples concern systems Litt's own agents are building, but the
talk also extends the idea to team work. Collaborative explainer documents,
technical plans, comments, and shared environments can create a common mental
model for reviewing and evolving a system together.

The commute discussion made this boundary explicit. Personal comprehension and
team review are related but not identical: a micro-world can teach one person a
mechanism, while a team also needs durable artifacts, vocabulary, and a place
to challenge the model together. Neither should be mistaken for proof that the
generated system is correct.

## Shift Judgment Left, Review by Exception

Rachel Laycock argues that teams have overloaded pull-request review with
quality control, security, architectural alignment, mentoring, knowledge
sharing, and ownership. As agent output grows, waiting until a finished diff to
perform all of that work creates a human queue rather than a scalable system.

Her alternative moves feedback closer to the decisions it informs: explore
designs before implementation, pair or work as a group for knowledge transfer,
encode architectural constraints as fitness functions, and automate formatting,
testing, static analysis, and known security checks. Human review remains
appropriate by exception for high-blast-radius, security-sensitive,
architectural, unfamiliar, or low-confidence changes.

The saved commute discussion challenged the safety claim. The article explains
why universal diff review does not scale and offers earlier safeguards, but it
does not demonstrate that selective review is equally safe. Its strongest case
is therefore organizational and architectural: understand systems rather than
depending on every engineer to inspect every generated diff. That approach
still requires explicit risk criteria, observable tests, shared design work,
and escalation when confidence is low.

## Independent Verification and Ownership

Addy Osmani argues that reducing human line reading requires trustworthy
replacement checks and deliberate preservation of review's other functions.
Tests need an authority outside the implementation: a specification, reference
implementation, proof, or other independent oracle. A second agent may share
the first agent's assumptions. Human review can scale with consequence, while
humans retain approval and the power to refuse shipment.

His practical advice spans individual and team responsibilities: understand
intent, explain the change, disclose review limits, retain coding skill, budget
for comprehension, mentor deliberately, keep approval artifacts manageable,
measure outcomes, and match accountability with authority. This is not a single
seven-item checklist. His economics compare checking unread work with undoing
missed failures; adoption timelines remain predictions. Upstream assumptions,
interfaces, and requirements still need judgment. Agent-maintainable code and
valuable verification artifacts do not remove that obligation.

The existing caution still applies: these arguments do not prove that selective
review is equally safe in every system.

## Saved Commute Discussion: Practical Questions

The September 29–30 discussion explored Osmani's argument in detail. The
following is discussion-derived analysis and a proposed experiment, rather than
an additional process prescribed by the article.

### Replace Each Function of Review

The first question was what explicitly replaces traditional review. Separate
bug finding from explanation, knowledge transfer, team norms, and mentoring.
An automated first pass can supply findings without teaching a teammate how the
system works. Pair planning, walkthroughs, an engineer explaining the change
back to another person, and explicit conventions address different needs.
A passing suite alone does not demonstrate shared understanding.

### Test Order Is Different from Test Authority

The discussion challenged whether TDD supplies enough independence. Writing
tests first does not help if both tests and implementation encode the same
mistaken assumptions. Ask where the expected behavior comes from and who can
challenge it; merely assigning two agents is not an independent oracle.

A lightweight startup experiment was proposed: a human writes or approves the
specification, Sol generates tests and edge cases, and Claude implements from
the same specification. The assistant proposed initially withholding the full
test set and retaining some edge cases for a later check. These are hypotheses
about reducing correlated errors, not proven guarantees. Ambiguous
specifications can mislead both models; clarity and consequential cases matter
more than the provider split. Keep extra friction proportional to risk rather
than turning every small change into a slow ceremony.

### Blast Radius Includes Business and User Consequences

Brad rejected a narrow interpretation that treats blast radius as only
security or authorization. Core business rules, user-visible behavior,
incorrect state transitions, and consequential data writes can merit attention
alongside security-sensitive code. Risk and mitigation are the useful framing.

Two distinct triage decisions follow: which PR deserves scarce human attention,
and which parts of that PR deserve deeper inspection. The discussion proposed
an agent-produced risk map covering impact, likelihood, reversibility,
observability, novelty, and confidence in the checks. Inspect decision logic,
interfaces, state transitions, writes, and gaps in evidence; avoid relying only
on a fixed list of sensitive files. This risk-map proposal is commute synthesis,
not an Osmani scoring formula.

### Make Approval Judgeable

Brad asked whether the article supplies a metric for a human-sized approval.
It offers a qualitative constraint rather than a universal line count or time
limit: a person needs a sufficiently small, explainable artifact to make a
meaningful judgment. Disclose what was personally inspected, what agents or
checks covered, and what remains uncertain. Split review surfaces when a single
approval would hide more than the reviewer can assess.

A [2013 Microsoft study](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ICSE202013-codereview.pdf)
classified 78 of 570 review comments as defect-related, about 14%. This is one
study's classification, not a general defect-detection rate or evidence that
all remaining review effort is disposable. It helps explain why replacing bug
finding alone would leave other review functions unaddressed.

### Check Upstream Intent without Inventing a Rigid Process

The resumed discussion asked whether upstream independence requires a second
specification team, exhaustive business-rule detail, or broad problem framing.
No such mandatory second-team process was established. The useful checks focus
on intent, constraints, interfaces, units, and assumptions whose failure would
be consequential. A small boundary error can matter as much as a mistaken
product goal. Humans still need to judge whether the result is worth building,
works for its users, and will hold up.

The remaining walkthrough connected competitive pressure with recovery cost,
verification oracles with domain-specific caution, and reliability with the
surrounding system of monitoring, flags, and rollback. It also examined code
structure for future agent maintainers, sharing specifications, tests, and
failure histories, and the risk of blaming a human who cannot refuse a release.
These remain evaluation questions; the discussion did not establish universal
adoption dates, regulatory permission, or a completed implementation decision.

## Review the proposed contracts before implementation

<!-- source-item-id: 1a2a2d7d50caa86f:12 -->

Brad asked what was distinctive about [Jon Williams’s argument for typed languages](https://jonathannen.com/typed-languages-for-ai-coding/)
on jonathannen.com. Williams treats signatures as a way to steer an agent.
They expose the boundaries between components and give the next agent a
starting point for understanding a call without reading every implementation.
Williams usually reads type changes first when reviewing code. He also runs
the TypeScript compiler before pushes so the agent can fix errors early.

Brad proposed moving the architectural decision earlier, while the design is
still cheap to change.

1. **Review the proposal.** Ask the agent for the proposed types, interfaces
   and function signatures, the affected callers and the behavior each
   boundary should guarantee. Agree on those contracts before implementation.
2. **Implement against the approved contracts.** Use compiler diagnostics
   to find affected callers during refactoring. Check the behavior with
   tests and bring any new contract decisions back for review.

For example, a proposed lookup that can return an empty result makes every
caller responsible for handling absence. A reviewer can decide at the
signature stage whether the lookup should instead return an explicit error
with a reason. The compiler can then identify callers that still assume
success.

## Source Notes

### [Understanding is the new bottleneck](https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck?utm_source=tldrdev)

<!-- source-item-id: 1a00013ac9bf7ecf-03 -->

TLDR Dev, 2026-08-14.

The source supplies the participation thesis, explainer and quiz workflow,
micro-world examples, and shared-space extension. The solo-versus-team framing
and explicit evidence qualification preserve the saved commute discussion as
synthesis rather than attributing a controlled result to the talk.

### [Maybe We Shouldn't Be Reviewing All This Code](https://martinfowler.com/rachels-ramblings/code-review.html?utm_source=tldrdev)

<!-- source-item-id: 1a066fbd74e24644-05 -->

Rachel Laycock, 2026-09-02. The article argues for moving feedback and shared
reasoning earlier, automating deterministic checks, and reserving human review
for exceptional risk. The qualification that this is a scalability argument
rather than proof of equal safety preserves Brad's commute skepticism and the
requested back-and-forth discussion.

### [The Code Nobody Reads](https://addyo.substack.com/p/the-code-nobody-reads)

<!-- source-item-id: 20260929-tldr:general-005 -->

Addy Osmani, September 28, 2026; TLDR General September 29, item 3. Direct public
reading grounds the source summary. Targeted recovery of the September 29–30
shared conversation establishes the explicit save and repeated requests to
preserve this discussion, omitted by the later bundle. The original URL remains
available for manual sharing.

## The harness as a long-term codebase steward

Joseph Smarr's December 17 personal blog post, [My new job is figuring out my new job](https://josephsmarr.com/2026/12/17/my-new-job-is-figuring-out-my-new-job/),
announces that he joined Anthropic's Claude Code team. He reports spending
roughly 80% of his tokens refining the initial 20% in his recent Shopify
work. Tests typically passed early, yet the design could still accumulate
duplication, confusing abstractions and unnecessary complexity.

His example is a performance-sensitive dependency graph whose traversal uses
topological order and batched fetching. When another developer needed
different preview behavior, an agent-generated change essentially duplicated
the traversal. Smarr extended the original implementation to accommodate the
requirement, avoiding two copies to maintain. He argues that cheap generation
cannot resolve ambiguous intent or determine which existing behavior external
callers depend on.

The commute asked whether the essay offered concrete new techniques for
heavy Claude Code users or described a research program. Smarr's proposed
harness would retain knowledge between sessions and across engineers,
investigate simplification opportunities between PRs, and identify consequential
ambiguities and design trade-offs early enough to influence the work.
These are prospective capabilities. The source confirms his team but does
not give a specific new job title.

There are practical implications today. The discussion identified explicit
design documents and comments explaining non-obvious behavior as ways to retain
intent. Review generated changes for structural quality, reuse and ownership
of state even when the acceptance tests pass. Have agents surface unresolved
requirements, significant complexity and architectural boundary changes for
human judgment. Over the life of a codebase, these habits preserve a shared
mental model and make subsequent work easier to plan.

<!-- source-item-id: 1a289102f67fe31d:6 -->

## Related

- {% include wiki-related-link.md slug="ai-native-software-engineering" %}
- {% include wiki-related-link.md slug="review-driven-software-factories" %}
- {% include wiki-related-link.md slug="deterministic-agent-workflows" %}
- {% include wiki-related-link.md slug="agent-context-handoff" %}
- {% include wiki-related-link.md slug="workslop-and-effort-symmetry" %}

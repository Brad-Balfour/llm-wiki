---
type: concept
title: 'Long-Running Agent Harnesses'
# prettier-ignore
aliases: ["The Coming Loop","Hidden Technical Debt of AI Systems: Agent Harness","Codex-maxxing for long-running work","Autoresearch","Software Factories, Light and Dark","The Continuous Thunderdome","The Harness Is the Thing","Harness Engineering","Introducing the Agents API"]
# prettier-ignore
tags: ["ai-agents","agent-harnesses","long-running-agents","software-factories","verification","context-management","feedback-loops"]
wiki_slug: long-running-agent-harnesses
created: 2026-08-24
updated: 2026-12-21
confidence: medium
# prettier-ignore
provenance: [{"source_item_id":"url_1fbd37ebeb0805e9","url":"https://openai.com/index/codex-maxxing-long-running-work/"},{"source_item_id":"url_d3b96db102288163","url":"https://leehanchung.github.io/blogs/2026/05/08/hidden-technical-debt-agent-harness/"},{"source_item_id":"url_2eece697b1d063df","url":"https://lucumr.pocoo.org/2026/6/23/the-coming-loop/"},{"source_item_id":"url_7e29fd14ca16f2a8","url":"https://www.latent.space/p/autoresearch-introspection"},{"source_item_id":"url_6becd8bc303db51e","url":"https://yegge.ai/essays/the-shape-of-things-to-come/"},{"source_item_id":"url_050f975f8d6191b8","url":"https://addyo.substack.com/p/software-factories-light-and-dark"},{"source_item_id":"1a042ecbb2412172-06","url":"https://scott-fryxell.github.io/blog/the-harness-is-the-thing/"},{"source_item_id":"1a0480e09f24878f-13","url":"https://habitat-thinking.github.io/ai-literacy-superpowers/plugins/ai-literacy-superpowers/explanation/harness-engineering/"},{"source_item_id":"1a0903454aaa91c2-06","url":"https://openai.com/index/introducing-the-agents-api/"},{"source_item_id":"dev-004","url":"https://claude.dev/blog/getting-the-most-out-of-opus-5-5/"},{"source_item_id":"20261007-tldr:general-014","url":"https://lucumr.pocoo.org/2026/10/6/codemode/"},{"source_item_id":"1a217dccefdca9ed:05","url":"https://benjamincongdon.me/blog/2026/11/25/Late-Mid-Game-Software-Engineering/"},{"source_item_id":"1a284790b125a606:013","url":"https://claude.dev/blog/rethinking-claude-code-best-practices/"}]
---

# Long-Running Agent Harnesses

A long-running agent harness keeps a goal alive beyond one model turn by preserving state, selecting the next action, evaluating progress, and deciding whether work should continue, stop, or escalate.

## Key Ideas

- The loop is the repeated unit of work; the harness supplies its tools, memory, permissions, budget, and completion gates.
- Durable project state should live outside a single context window in inspectable artifacts such as plans, progress records, tests, commits, and task graphs.
- A production harness should be narrow, observable, and easy to replace as model capabilities change; training and research harnesses have different requirements.
- More autonomous loops increase the importance of verifiers, cost limits, scoped credentials, audit logs, and human escalation.
- A software factory is not merely a larger agent. It is a collection of harnessed loops with a work queue, shared evidence, and a governed path to production.

## State and Completion Live Outside the Model

An agent normally stops when its own turn-level reasoning says it is done. A harness can keep the task alive by checking external state and then continuing the session, starting a fresh one with retained evidence, or routing the work elsewhere. This makes the completion contract an engineering artifact rather than a conversational impression.

The most durable state is usually simple and inspectable: an accepted plan, a list of remaining work, test output, repository history, and explicit blockers. OpenAI's long-running-work guide emphasizes verifiable decomposition and persistent workspaces. Armin Ronacher similarly describes queues and outer loops that decide whether a model's apparent stopping point is actually the end.

## Stop Conditions, Steering, and Evidence

Addy Osmani's Opus 5.5 guide makes the long-run contract explicit: define done,
name the conditions that require input, and continue when those conditions do
not apply. Follow-up constraints can steer work already underway; an updated
task file carries progress through context summarization. Delegation also has
an acceptance gate: the parent checks each subagent's evidence before using its
result. Research should state what could not be confirmed and where it looked.

The October 2 Dev discussion requested these general lessons beyond the model
named in the article. Its synthesis is an inspectable record of the original
objective, accepted steering, completed work, remaining work, and blockers.
Compaction should preserve that record rather than reset the objective.

Findings distinguish three states: **confirmed**, **checked but not found in a
bounded search**, and **could not verify**. This taxonomy comes from the commute
discussion. It prevents missing access or an incomplete search from becoming a
confident negative claim. Mid-run corrections should update the task state;
they need not discard useful work or start a fresh session.

## Harnesses Should Be Replaceable

Han Lee frames prompts, tools, context management, memory, subagent topology, guardrails, verifiers, and observability as one evolving harness layer. Some of that structure compensates for a particular model generation's weaknesses. Treating it as permanent architecture can turn yesterday's workaround into tomorrow's constraint.

This creates two simultaneous requirements:

- keep production authority narrow through allowlists, scoped credentials, idempotent retries, runtime limits, and auditability; and
- keep orchestration modular enough to remove when a stronger model can reliably own the behavior itself.

## Outer Loops Need Signals, Not Just More Tokens

Autoresearch extends the loop from doing work to improving the system that does the work. The proposed “agent recipe” records the harness, evaluators, judges, human feedback, failures, and model choices that produced a working configuration. That history matters because source code alone does not explain why a loop evolved into its current shape.

The source is an interview about an emerging product category, not independent evidence that self-improving factories are broadly reliable. Its practical starting point is narrower: identify valuable feedback signals, control cost, retain human questions as first-class inputs, and use Git or another durable ledger as the audit trail.

## A Personal Harness Can Abstract Across Models

Scott Fryxell describes one lightweight harness shared across Cursor, Claude,
and Pi rather than rebuilding the workflow around each model. It separates
exploration, planning, implementation, criticism, and promotion into explicit
roles and reserves frontier models for planning and difficult seams while using
cheaper models for routine work. That is a practical model-routing pattern, not
evidence that the particular role names are universal. His reported 75% drop
in Fable usage is a personal measurement from one setup.

The commute discussion sharpened the useful boundary: a harness can preserve
one working method while the model underneath changes. The value is not a
larger prompt. It is the inspectable division of labor, the retained state
between roles, and an explicit point where reviewed work becomes accepted
project state.

## Managed Harness, Customer-Controlled Execution

OpenAI's Agents API makes the harness a managed service while leaving the
execution boundary configurable. The public beta exposes the infrastructure
behind Codex for long-running work, context compaction, tool discovery, and
subagent delegation. OpenAI operates the harness, while the agent's compute can
run in an OpenAI-hosted environment, customer infrastructure, or a sandbox
partner.

The self-hosted path draws a useful systems boundary: OpenAI runs the harness,
but a customer runs `codex exec-server` inside an isolated laptop, container,
or remote workspace. The executor performs shell, file, and local MCP work at
the harness's request over an outbound WebSocket. Because files and credentials
are shared inside one environment, the documentation requires isolation by
user or workload.

The commute discussion translated that architecture into an office software
workflow: a ticket can enter a tightly scoped implementation loop, then pass to
an independent reviewer before promotion. Permissions, tests, and human gates
remain part of the harness rather than model discretion. A Coder workspace
could plausibly host the self-hosted executor if it satisfies the documented
networking, CLI, key, and isolation requirements; that is an architectural
inference, not a compatibility claim made by OpenAI.

OpenAI says there is no additional Agents API fee beyond model tokens and tool
use. Whether a particular employer's ChatGPT Enterprise agreement includes or
separately bills API use is an organization-specific commercial question and
should be verified against that agreement.

## A Harness Is a Living Constraint System

Habitat Thinking presents harness engineering as progressive hardening.
Architectural rules can begin unverified, move to agent review when judgment is
needed, and become deterministic checks when a stable mechanical oracle exists.
A living `HARNESS.md`, periodic garbage-collection rules, and three enforcement
loops separate fast advisory feedback, merge-blocking review, and scheduled
investigation.

This makes harness maintenance part of the product. Constraints acquire a
half-life as the codebase and models change; checks should be promoted,
rewritten, or removed based on observed failures. The source is documentation
for one plugin and extends earlier harness ideas with its own loop model, so its
taxonomy is a useful design example rather than an established standard.

## Automation Must Earn the Dark

Addy Osmani distinguishes a lit factory, where people own consequential judgment, from a dark factory whose code is produced and verified only by machines. The useful rule is back-pressure: grant no more autonomy than the system can cheaply and reliably verify.

Short, low-blast-radius loops can earn unattended operation when they have fast, stable, difficult-to-game oracles. Product intent, architecture, security boundaries, billing behavior, and public contracts usually need human judgment earlier in the loop. Moving that judgment upstream can be more scalable than reviewing an enormous generated diff after the design has already multiplied.

Steve Yegge's Wheelhouse account is a vivid practitioner report about persistent identities, task graphs, high token consumption, and large agent fleets. Its predictions about the end of CI/CD or human code review are speculative, and its extraordinary throughput and cost claims are self-reported. The durable lesson is to measure the operating system around the agents—work supply, state, convergence, verification, and cost—not to assume one bespoke setup generalizes.

## Source Notes

### [Getting the most out of Opus 5.5 in Claude and Claude Code](https://claude.dev/blog/getting-the-most-out-of-opus-5-5/)

<!-- source-item-id: dev-004 -->

Addy Osmani, 2026-09-22. Read directly for the October 2 save of the article and
surrounding discussion. Completion rules, follow-up steering, persistent task
files, and verification of delegated evidence are durable workflow guidance.
Reported model performance is not independent evidence for this project's
historical comparison.

### [Codex-maxxing for long-running work](https://openai.com/index/codex-maxxing-long-running-work/)

<!-- source-item-id: url_1fbd37ebeb0805e9 -->

OpenAI, 2026-06-22. The landing page introduces Jason Liu's guide to persistent workspaces, verifiable decomposition, continuity across workstreams, and deliberate human delegation.

### [Hidden Technical Debt of AI Systems: Agent Harness](https://leehanchung.github.io/blogs/2026/05/08/hidden-technical-debt-agent-harness/)

<!-- source-item-id: url_d3b96db102288163 -->

Han Lee, 2026-05-08. A detailed practitioner synthesis of harness layers, research-versus-production requirements, and the risk of making temporary orchestration load-bearing.

### [The Coming Loop](https://lucumr.pocoo.org/2026/6/23/the-coming-loop/)

<!-- source-item-id: url_2eece697b1d063df -->

Armin Ronacher, 2026-06-23. Describes the outer-loop pattern that keeps a task alive after a coding agent would normally stop.

### [Autoresearch: The feedback loop behind self-improving agents](https://www.latent.space/p/autoresearch-introspection)

<!-- source-item-id: url_7e29fd14ca16f2a8 -->

Latent Space, 2026-07-01. Interview with Introspection co-founder Roland Gavrilescu about outer loops, agent recipes, feedback signals, cost, and retained human input.

### [The Shape of Things to Come, Part 1: The Continuous Thunderdome](https://yegge.ai/essays/the-shape-of-things-to-come/)

<!-- source-item-id: url_6becd8bc303db51e -->

Steve Yegge, 2026-08. A self-reported account of the bespoke Wheelhouse harness and its agent fleet; its broader forecasts remain unvalidated.

### [Software Factories, Light and Dark](https://addyo.substack.com/p/software-factories-light-and-dark)

<!-- source-item-id: url_050f975f8d6191b8 -->

Addy Osmani, 2026-07-22. Connects loops, harnesses, factories, verification back-pressure, comprehension debt, and human ownership of the outer loop.

### [The Harness Is the Thing](https://scott-fryxell.github.io/blog/the-harness-is-the-thing/)

<!-- source-item-id: 1a042ecbb2412172-06 -->

Scott Fryxell. A practitioner account of a personal multi-model harness with
specialized roles, selective frontier-model use, and self-reported cost
reduction.

### [Harness Engineering](https://habitat-thinking.github.io/ai-literacy-superpowers/plugins/ai-literacy-superpowers/explanation/harness-engineering/)

<!-- source-item-id: 1a0480e09f24878f-13 -->

Habitat Thinking. Documents a living harness, progressive enforcement from
agent judgment to deterministic checks, garbage collection, and inner, middle,
and outer feedback loops.

### [Introducing the Agents API](https://openai.com/index/introducing-the-agents-api/)

<!-- source-item-id: 1a0903454aaa91c2-06 -->

OpenAI, 2026-09-10. Announces the public beta, the managed-harness boundary,
three compute-placement options, long-running and multi-agent capabilities, and
token-and-tool billing without an additional Agents API fee. The corresponding
[self-hosted environment guide](https://developers.openai.com/api/docs/guides/agents-api/environments/self-hosted)
documents the customer-run executor, outbound connection, credentials, and
isolation requirements.

## Generated Code Can Orchestrate Harness Tools

[Armin Ronacher's October 6 Codemode article](https://lucumr.pocoo.org/2026/10/6/codemode/)
describes generated JavaScript composing tool calls beside the harness.
Pi uses a restricted QuickJS/WASM runtime without direct network, filesystem,
or timers; tools bridge to the separate target execution environment.
One example fetches 100 GitHub issues, classifies them concurrently with Jev,
retains structured results, and returns a selected subset. This illustrates
composition, not measured classification performance. Model APIs, MCP tool
discovery, images, and subagent coordination require harness interfaces rather
than an assumption that every operation is an ordinary shell command.

[Mastra introduced Code Mode on June 9](https://mastra.ai/blog/introducing-code-mode),
before Ronacher's post, which does not mention Mastra. Its `createCodeMode()`
helper supplies a tool and generated instructions; the default tool is
`execute_typescript`. The launch article documents `@mastra/core@1.38.0` and
suggests E2B, Modal, or Daytona for production. The saved conversation's “beta”
qualification is not established by the opened sources.

[Current Mastra docs](https://mastra.ai/docs/agents/code-mode) distinguish
scoped `external_*` functions from host-side tools retaining validation,
request context, and tracing. Default `LocalSandbox` uses host Node and host
privileges; other transports provide different isolation. Those current
options should not all be attributed to the June launch, and the word sandbox
alone does not establish Pi-equivalent restrictions.
[AgentController](https://mastra.ai/docs/harness/agent-controller) manages
interactive sessions, approvals, models, and subagents; it is a separate system.

The October 7 wiki request explicitly saves the back-and-forth about where code
runs, harness versus environment authority, sandboxing, MCP, and the Mastra
comparison. The comparison is commute synthesis, not a relationship asserted
by Ronacher. Separate code isolation from the permissions and effects of each
called tool. Generated orchestration can batch mechanical work and return
compact evidence, but does not itself provide durable execution, retries,
permission checks, or recovery. No comparative benchmark was performed.

## Improve the process as agent capabilities change

Ben Congdon divides engineering work into agent coordination, high-stakes
technical decisions, organizational work, automatable work still done by
hand, and improvement of the engineering process itself. The commute
discussion focused on the last category. Remove obsolete steps, prototype
alternatives, push agents against unfamiliar tasks to learn where they
break, and build small tools to reduce coordination. Protect time for this
work and share discoveries with colleagues. Congdon has seen smaller,
independently automated loops work well and describes a frontier that moves
as agents improve and targets become easier to verify. [Late Mid-Game Software Engineering](https://benjamincongdon.me/blog/2026/11/25/Late-Mid-Game-Software-Engineering/)

The discussion applied this to recurring architecture violations in
agent-generated PRs. Add a focused check or specialist review that catches
the violation early, test whether it catches representative failures,
and use the evidence to decide how much manual review the task still
needs.

<!-- source-item-id: 1a217dccefdca9ed:05 -->

## Move supervision from instructions into the execution environment

Lydia Hallie's December 16 playbook, [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/),
describes the shift from frequently steering and approving a coding agent to
configuring the conditions under which it can complete longer tasks. The
December 18 commute asked for the article's technically novel guidance and
the original source alone. The intake verified the following points there.

- Use prompt auditing to retire model-specific workarounds and keep only
  instructions that still supply important project context.
- Auto mode reviews intended commands with a separate model. In Anthropic's
  controlled test with 1,053 paid participants, people caught about 14% of
  deliberately planted dangerous commands and the classifier caught 89%.
  This comparison measures detection of planted commands.
- Deny rules match tool calls and command text. Process isolation additionally
  limits what an approved command can access after launch. Cloud execution
  can keep credentials outside the agent's environment.
- Review acceptance tests before implementation. Use an end-to-end verification
  skill and protect tests, hook scripts and settings from implementation edits.
  The Stop hook interprets exit code 2 as a failed check to retry with feedback,
  0 as success, and other exit codes as hook errors. Bound the retry loop.
- Run required CI on every PR. An independent reviewer identifies defects,
  the implementing session addresses them, and established policies govern
  merge eligibility. Single-repository cloud sessions inherit repository
  hooks and deny rules, while Project cloud threads do not.

The commute explored how these mechanisms fit together as a supervisory
architecture. A specification should define verifiable outcomes and give
the implementation agent room to choose the means. Protecting the acceptance
criteria makes that independence meaningful. For a long-running task, failure
feedback should trigger another attempt when possible and should escalate
when the budget or an important human decision is reached. A model may
write the implementation and suggest checks, while the acceptance policy
remains owned by the project. This is the discussion's synthesis.

<!-- source-item-id: 1a284790b125a606:013 -->

## Related

- {% include wiki-related-link.md slug="review-driven-software-factories" %}
- {% include wiki-related-link.md slug="deterministic-agent-workflows" %}
- {% include wiki-related-link.md slug="agent-autonomy-boundaries" %}
- {% include wiki-related-link.md slug="agent-context-handoff" %}

<!-- source-item-id: 20261007-tldr:general-014 -->

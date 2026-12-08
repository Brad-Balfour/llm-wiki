---
type: concept
title: 'Review-Driven Software Factories'
# prettier-ignore
aliases: ["Why Software Factories Fail","Human-in-the-loop software factories","Agentic documentation workflows","Foreman software factory","Hiring Agents Is the Easy Part","Warp Factories","Quality Assurance Agent","Stop being the code review bottleneck","How Uber built a software factory for agentic coding","When code is abundant","How to Write an Effective Software Design Document","MOLT Sinai","Harness engineering: leveraging Codex in an agent-first world","Pure UI in the Agentic Era"]
# prettier-ignore
tags: ["ai-agents","software-design","planning","code-review","context-management","documentation","workflow-automation","platform-engineering","governance","mcp"]
wiki_slug: review-driven-software-factories
created: 2026-07-25
updated: 2026-12-07
confidence: medium
# prettier-ignore
provenance: [{"source_item_id":"20261027-tldr:general-014","url":"https://kiro.dev/blog/software-factory-stability/"},{"source_item_id":"url_kiro_factory_20260918","url":"https://kiro.dev/blog/software-factory-1000-prs/"},{"source_item_id":"20261023-tldr-dev:dev-006","url":"https://lethain.com/small-changes/"},{"source_item_id":"20261019-tldr-dev:dev-005","url":"https://jovidecroock.com/blog/gittifacts/"},{"source_item_id":"dev-20260724-01","url":"https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md"},{"source_item_id":"19fd6c96b2d39a67-11","url":"https://github.blog/ai-and-ml/github-copilot/automating-cross-repo-documentation-with-github-agentic-workflows/?utm_source=tldrdev"},{"source_item_id":"19ffad638bac0403-02","url":"https://blog.cloudflare.com/astro-issue-triage/?utm_source=tldrdev"},{"source_item_id":"19ffffe9eeaeab99-06","url":"https://github.com/vercel-labs/eve-software-factory-template?utm_source=tldrnewsletter"},{"source_item_id":"19ffb53bd896ad92-11","url":"https://x.com/AlanaDLevin/status/2087526319999303784"},{"source_item_id":"1a01a57197aa438b-18","url":"https://techcrunch.com/2026/08/18/warps-new-system-is-an-out-of-the-box-software-factory-for-ai-development/?utm_source=tldrai"},{"source_item_id":"url_adf03cc09f382e8e","url":"https://www.warp.dev/factories/request-access"},{"source_item_id":"url_79e1f7b5ba46a169","url":"https://docs.warp.dev/factories/"},{"source_item_id":"url_80300d7978de226c","url":"https://docs.warp.dev/factories/infrastructure-and-security/"},{"source_item_id":"url_853c86ea5e82c5b4","url":"https://www.linkedin.com/blog/engineering/ai/qa-agent-reimagining-software-quality-with-ai-driven-autonomous-testing"},{"source_item_id":"url_f7ffc84157ac5d1c","url":"https://newsletter.posthog.com/p/code-review-tips"},{"source_item_id":"1a038ac5916976e5-05","url":"https://newsletter.port.io/p/how-uber-built-a-software-factory?utm_source=tldrnewsletter"},{"source_item_id":"1a03919a99717a24-09","url":"https://about.gitlab.com/blog/when-code-is-abundant/?utm_source=tldrai"},{"source_item_id":"url_74ac61e244043f10","url":"https://claude.com/blog/the-ai-native-sdlc-playbook"},{"source_item_id":"1a0a4ca47348bc23-04","url":"https://refactoringenglish.com/excerpts/write-an-effective-design-doc/"},{"source_item_id":"20261006-tldr-ai:ai-006","url":"https://www.theaithinker.com/p/how-to-build-an-ai-native-software"},{"source_item_id":"20261012-tldr-dev:dev-003","url":"https://www.cockroachlabs.com/blog/experiment-running-hospital-code/"},{"source_item_id":"url_293d0f9661696880","url":"https://openai.com/index/harness-engineering/"},{"source_item_id":"20261015-tldr-dev:dev-004","url":"https://mattrothenberg.com/notes/pure-ui-agentic-era/"},{"source_item_id":"20261119-tldr-dev:dev-011","url":"https://factory.mastra.ai/"},{"source_item_id":"1a217cbc3637708f:15","url":"https://zarar.dev/software-factory/"},{"source_item_id":"1a20d80b9b345c0a:003","url":"https://lethain.com/small-changes/"},{"source_item_id":"1a2318bcddbe96e3:003","url":"https://boristane.com/blog/self-improving-software-is-inevitable/"},{"source_item_id":"1a23205c7d9b6544:004","url":"https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/"},{"source_item_id":"1a236af324d5e7b2:005","url":"https://githubnext.com/projects/projections/"},{"source_item_id":"1a2507daaef46d54:6","url":"https://www.michalprzadka.com/blog/factory-worker"}]
---

# Review-Driven Software Factories

Reliable AI-assisted software development treats specifications, plans, and review decisions as durable source artifacts while using agents to accelerate bounded implementation work.

[Agentic Engineering Maturity](agentic-engineering-maturity.md) describes how
to find delivery bottlenecks by comparing a new prototype with a real change
in an existing product.

## Kiro Crew: Factory and Review Loop

Kiro's [September factory account](https://kiro.dev/blog/software-factory-1000-prs/) describes the wider workflow: agents triage, implement, review and merge work through queues, while a coordinating agent can manage sessions and revise plans. The authors report three full-time engineers and community contributors merged 1,000 PRs in a week; that throughput is a first-party report, not proof of customer value or defect rates. The human retains the goal, and the authors identify durable coordination, scoped memory, host-enforced permissions and an independent audit trail as governance needs.

Their [October review account](https://kiro.dev/blog/software-factory-stability/) describes the quality system around that factory. Role-specific reviewers examine design, first principles, UX and code, including different model families. A blocking finding must identify evidence, a trigger and consequence; reversible design disagreements are generally advisory. Isolated end-to-end tests supply screenshots and video, and trusted review rules come from the base branch rather than untrusted PR code. The team's single readiness verdict requires every expected check to have run and passed; its prepare-pr loop investigates failures, fixes valid findings and replies to others. Simple changes can be merged automatically under their tiering policy. These are the team's reported practices, not universal thresholds for other organizations.

A distinctive safeguard addresses review-driven growth: after repeated rounds, a retrospective checks whether fixes are converging or adding unnecessary mechanisms. A conductor considers whether to simplify, stop or revert, escalating when it cannot decide. The authors also describe local review before submission, deferring minor findings, staged cheaper checks, and post-merge security and process checks. Their public [review prompts](https://github.com/kirodotdev/KiroCrew/tree/main/.github/review-prompts) and [CI and review documentation](https://github.com/kirodotdev/KiroCrew/blob/main/docs/ci/ci-and-reviews.md) make the approach inspectable.

The commute discussion distinguished the full factory from its review subsystem and asked how accountability works without line-by-line human reading. Kiro's answer is a reconstructable record of code, test evidence, review findings and resolutions. Applying a similar system requires deciding which changes still need human approval and measuring outcomes beyond PR counts. The discussion's comparison with other review systems is synthesis, not an independent evaluation of Kiro's results.

<!-- source-item-id: 20261027-tldr:general-014 -->
<!-- source-item-id: url_kiro_factory_20260918 -->

## CI-Controlled Small Changes

[Will Larson's account of Imprint's small-change policy](https://lethain.com/small-changes/) describes an internal category of pull requests eligible to bypass individual human review, not a commercial review product. The company reported roughly four times as many merged PRs per engineer over two years and a rise in median review time from 33 to 77 minutes; those figures alone do not establish a causal relationship. The author also reported fewer incidents over a half-year comparison, but did not attribute that change to this newly introduced policy.

Eligibility is enforced by a CI check, with a label used for discovery rather than self-authorization. The reported gates include fewer than 1,000 changed lines, no P1/P2 AI review findings, at least ten prior merged PRs in each affected service, exclusions for shared libraries and repository-configured paths, and limits on affected applications and services. The source literally describes the frontend limit as fewer than one application and the backend limit as fewer than three services; the frontend wording is ambiguous and should be verified before implementation. The commute discussion described the frontend cutoff differently, so it is not treated as a verified rule here. An approval skill approves or ignores eligible changes after other checks and sensitive-path exclusions; it does not replace the enforcement check.

At publication around ten percent of changes qualified and the author said it was too early for meaningful results. The user asked how review capacity can keep pace with AI-assisted output and emphasized understanding the actual rules. The reusable idea is to define a narrow, measurable exception and improve verification as it expands; these particular cutoffs are not validated universal safety thresholds.

<!-- source-item-id: 20261023-tldr-dev:dev-006 -->

## Model delivery costs through the review queue

Zarar Siddiqi's simulator estimates median cost per shipped feature over
nine simulated six-month runs by default. Its starting scenario has three
people, eight coding agents and three new feature requests per day.
Agents and CI keep working overnight while completed changes wait for
human review. The commute discussion picked out that queue as the likely
bottleneck to watch when adding agent capacity. [What does your software factory cost?](https://zarar.dev/software-factory/)

Compare shipped throughput, review backlog and cost per shipped feature
when varying agent capacity, review effort, defect detection and conflicts.
More concurrent work can add waiting, merge conflicts and rework even as
individual runs get cheaper. The simulator draws some defaults from industry
examples and estimates many others. It omits infrastructure and assigns
bugs equal severity. Its partial human review samples randomly. The
discussion proposed choosing review by risk in practice, especially for
financial changes, and using the simulator to explore trade-offs.

<!-- source-item-id: 1a217cbc3637708f:15 -->

## What the Imprint review experiment adds

Imprint reported 42% fewer incidents and 78% fewer critical incidents
half over half alongside higher PR throughput and longer median review
times. The expedited path was newly introduced. Larson groups PRs for
teaching and recurring verification gaps, and treats escaped defects as
inputs to improve CI and the harness. Its centrally run fleet can assess
how many independent reviewers a change requires. The commute discussion
asked which review responsibilities need human judgment and which checks
can handle consistently. [Speeding up code review with small-change](https://lethain.com/small-changes/)

<!-- source-item-id: 1a20d80b9b345c0a:003 -->

## Key Ideas

- Review leverage is highest upstream, before implementation multiplies an incorrect product or architecture decision.
- Plans and specifications preserve intent across context compaction and model handoffs.
- Subagents isolate noisy exploration, but human alignment and accountable review remain necessary.
- The source presents experience-driven practices rather than strongly validated universal rules.

## Operating Model

1. Review the product intent before agents turn it into architecture.
2. Review the architecture before implementation multiplies its assumptions.
3. Keep the accepted specification and plan as source artifacts that survive
   context-window changes.
4. Give implementation agents bounded tasks and compact only after durable
   decisions have been written down.
5. Review for mental alignment with the system's intent, supported by tests and
   targeted code inspection, instead of pretending exhaustive line-by-line
   reading is always possible.

Subagents are useful here as context-isolation boundaries: research, review, and
implementation can happen without filling the main decision context with every
intermediate detail. They do not make accountability or cross-boundary review
optional.

## Design Documents as Attention Budgets

Michael Lynch's design-document guidance adds a practical filter to upstream
review: document decisions in proportion to the penalty for being wrong. A
hard-to-reverse language, storage, security, or interface choice deserves more
space and review than an easily changed presentation detail. The goal is not to
specify the implementation twice, but to spend reviewer attention where a bad
decision would be expensive.

An effective document should stand on its own for a capable reader who was not
in the preceding meetings. It establishes the objective and background, makes
goals and non-goals explicit, shows important scenarios and diagrams, records
constraints, and links related material. Optional sections should follow the
project's actual risk: interfaces, dependencies, SLOs, monitoring, security,
privacy, or legal concerns matter only when they help reviewers test the design.

Open questions belong in the document rather than being hidden until the author
has a polished answer. Each should state the problem, plausible options, and
the next step; once resolved, retain the discussion beside the decision. This
turns the document into a durable decision record and gives reviewers a clear
place to contribute, instead of presenting a finished-looking proposal that
discourages useful challenge.

## Documentation as a Review-Driven Propagation Workflow

Documentation drift across repositories is a useful concrete instance of this
operating model. A merged product change can trigger an agent that decides
whether user-facing documentation is needed, drafts the change in the docs
repository, and opens a review request for the engineer who approved the
feature. The agent performs the mechanical propagation; the subject-matter
expert remains accountable for correctness.

The reliable boundary is narrower than “let an agent update documentation”:

- Resolve release branches and other routing metadata deterministically before
  invoking the model.
- Give the agent read access and let it emit structured write intent rather
  than granting it unrestricted repository writes.
- Materialize that intent through scoped tooling with allow-listed repositories,
  branches, labels, and protected files.
- Keep generated documentation pull requests as drafts and assign the engineer
  who reviewed the product change as the documentation reviewer.
- Teach the docs-worthiness gate with negative examples such as CI-only,
  tests-only, dependency, logging, and internal-refactor changes.
- Fall back to a visible issue when the write path fails so work is not silently
  lost.

GitHub reports that the Aspire team ran this check on 396 merged product pull
requests during a 30-day window. The workflow created 82 documentation pull
requests, all of which merged, with a reported median merge time of 44.8 hours.
Those results are one team's operational evidence, not a general benchmark, but
they demonstrate an important shape: frequent automated judgment can coexist
with sparse writes, constrained authority, and human approval.

## Issue Triage as a Durable State Machine

Astro's automated issue-triage pipeline is a more ambitious instance of the
same review-driven pattern. Cloudflare reports that it reduced Astro's open
issue count from more than 200 to about 30 by automating the work between a bug
report and a reviewable fix—not by auto-closing old reports.

The triage skill mirrors four maintainer stages: reproduce, diagnose, verify,
and fix. Each stage runs in an isolated subagent and passes a `report.md`
forward, which makes the handoff explicit and limits the tendency to force a
solution before establishing that a bug exists. GitHub issue labels provide the
state machine, while issue comments hold the durable history. When the agents
find a fix, the workflow publishes a preview for the original reporter; a pull
request is opened only after the reporter confirms the patch.

This design separates three responsibilities that are easy to blur:

- GitHub Actions is the reproducible execution harness and permission boundary.
- The triage skill defines the domain procedure and isolated handoffs.
- Flue is the platform-neutral agent runtime beneath the workflow.

The source says the same event-to-workflow shape could begin with Slack, a cron
job, or a webhook. The commute discussion extended that into possible Jira,
Datadog, Rollbar, Slack, and Claude-triggered designs. Those are useful design
options, not claims about Astro's deployed system: a production variant should
use a structured alert or ticket as the source of truth and treat chat as a
trigger or human review surface.

The pipeline's failures also become maintenance evidence. Repeated agent
mistakes exposed opaque abstractions, missing rationale in documentation, and
insufficient tests. Fixing those boundaries improved the next agent run and the
codebase for human contributors too. That is a stronger feedback loop than
merely retrying the same prompt.

## Foreman as a Ready-Made Assembly Line

Vercel Labs' Foreman template packages a similar review-driven loop as a
deployable `eve` software factory. It moves GitHub or Linear work through four
stations:

1. A Classifier decides task type, priority, complexity, and whether the request
   is actionable.
2. An Analyst works from a live checkout and produces a plan with acceptance
   criteria.
3. An Implementer executes in its own sandbox, runs repository checks, and
   pushes a branch.
4. A Reviewer judges the pushed branch against the real diff and attaches
   evidence to its verdict.

Each station has its own instructions, sandbox, and tools. The Reviewer sees the
branch rather than the Implementer's hidden reasoning, making the diff and test
evidence the handoff boundary. A shared “factory brain” supplies repository
notes at the start of later runs without collapsing the four roles into one
context.

Work can arrive through a `factory` issue label, an authorized GitHub mention,
a Linear Agent Session, or a local development TUI. The ordinary output is a
reviewed draft pull request; people still decide when it is ready and whether to
merge. Red CI on factory-owned branches can trigger another bounded diagnosis
and fix, while an ordinary pull request receives only an orienting summary.

The published setup is intentionally Vercel-centric. Its deploy flow configures
GitHub and Linear connectors plus Vercel Blob state, then asks for the target
repository and issue label. Local development links to a Vercel project, pulls
its environment, and runs the TUI; local runs are treated as untrusted, so
GitHub changes wait for explicit approval.

Foreman and Astro's Cloudflare workflow occupy different layers. Foreman is a
ready-made task-to-draft-PR assembly line built on `eve`; Astro's deployed
pipeline is a domain-specific issue-triage state machine, with Flue as the
lower-level runtime extracted from it. The useful common pattern is not their
hosting provider but their explicit stages, isolated execution, durable state,
diff-based review, and retained human judgment.

## Agent Performance Management Beyond Software Review

Alana Levin and Caleb Shack use an employee-management analogy to separate
three parts of deploying agents:

1. Screening tests whether an agent can perform a workflow; offline evaluations
   already cover part of this boundary.
2. Onboarding gives the agent organizational context, tool access, permissions,
   and a place in existing work.
3. Ongoing performance review judges whether completed work is actually good
   and turns feedback into improvement.

Their main interest is the third step. Completion is an inadequate quality
signal when work must also be efficient, conform to tacit organizational
standards, and remain safe under real permissions. The article raises open
questions about who defines quality, whether feedback can compound within an
agent rather than an external evaluation store, who owns company-specific
feedback, when every company needs a custom evaluation layer, and where
liability falls when an agent goes rogue.

This is an organizational evaluation and governance thesis, not a
software-development review method. The commute discussion found the employee
lens distinctive but deliberately connected it to this page's existing review
material: both make verification the constraint after raw capability becomes
cheap. That relationship is synthesis. The source does not claim that employee
performance practices validate code, nor does it report measured results from
a software factory.

## Factory Infrastructure as a Product

Warp Factories packages the common infrastructure beneath a software factory
instead of prescribing one fixed development agent. Its published workflow
uses the familiar triage, specification, implementation, review, and
verification stages, while allowing a team to decide which stages are
automated. Work can enter from systems such as Linear, Jira, Slack, or Teams,
and execution can use different coding models and harnesses, including Codex
and Claude Code.

The product claim is broader than task orchestration. Warp describes cloud or
self-hosted execution, shared agent memory, cross-run evaluation, centralized
visibility, token-spend measurement, audit trails, and self-improvement loops.
Those capabilities turn the factory itself into an operated system: teams can
compare configurations, inspect runs, and change the loop rather than managing
each agent as an isolated coding session.

This extends the patterns already visible in Foreman and Astro without making
them interchangeable. Foreman is a concrete task-to-draft-PR template, and
Astro's workflow is a domain-specific issue-triage state machine. Warp
Factories is positioned as reusable infrastructure for teams that do not want
to assemble the cloud execution, memory, evaluation, integration, and
observability layers themselves. That comparison is synthesis from the three
published systems, not a benchmark showing that one implementation is more
reliable than another.

The human boundary remains important. Warp's own account says its factory is
not intended to eliminate software engineers, and its public materials stress
visibility, auditability, and operator control. A packaged platform can reduce
the infrastructure burden, but it does not remove the need to define success,
constrain authority, verify artifacts, or decide when work is ready to ship.

## Autonomous Testing as a Factory Reviewer

LinkedIn's QA Agent is a concrete example of specialized review work moving
into an agent loop. It combines a high-level planner, an analytical model, a
visual grounding model, device drivers, deterministic replay of previously
successful actions, and independent evaluators. The agent reportedly found
more than 200 valid bugs, including regressions in revenue-impacting flows.

The architecture matters more than the headline count. Known stable paths run
cheaply and deterministically, while changed screens invoke visual reasoning.
View-tree changes, analytics logs, action history, and a two-stage error check
act as separate guardrails before a bug report is filed. Natural-language test
authoring broadens who can specify coverage, but the surrounding evaluators and
false-positive filtering are what make that flexibility usable at scale.

These are LinkedIn's own production results, not an independent comparison with
scripted testing or human exploratory QA. The system also tests observable UI
behavior; it does not replace lower-level correctness, security, accessibility,
or performance evidence.

## Review Pipelines Should Route Human Attention

PostHog describes four complementary patterns: independent agent reviewers,
loops that handle CI and review toil, deterministic gates for low-risk
approvals, and small changes that can be verified by direct observation. The
reviewer that wrote the code should not be the only reviewer, and ambiguous
findings should remain visible for a person rather than being forced into an
automatic fix or dismissal.

Its StampHog report is especially useful because the approval boundary is
explicit: clean PR state, deny-listed high-risk areas, diff-size limits, and an
LLM check that may tighten but not loosen the deterministic gate. PostHog says
the agent handled 1,600 PRs in one month and roughly one third of final stamps
in a quarter. Those figures demonstrate local operating scale, not a general
benchmark for safe automated approval.

## The Factory Needs a Platform Substrate

An account of Uber's internal software factory shows what sits underneath the
review loop when it has to serve thousands of engineers. The reported platform
combines a context graph, a registry of reusable skills, warm execution
environments, an inference gateway, and an MCP gateway. Together these pieces
make organizational context and tools discoverable without placing every API
description or credential directly into an agent's prompt.

The MCP gateway is the most reusable architectural idea. It provides a single
governed entry point for more than 1,000 reported tools, spanning internal APIs
and services such as Google, Slack, and Jira. Agents first discover the narrow
tool they need and then call it through centrally managed authentication and
policy. Compact responses and executable helper scripts reportedly reduced
tool-related token use by more than 40 percent. This is context engineering at
the platform boundary: constrain discovery, mediate authority, and return only
the evidence needed for the current step.

The source reports that Uber's context graph contains 40 million entries across
150 types, its skills registry contains 2,500 skills used in 20,000 daily runs,
more than 70 percent of pull requests are agent-written, and code shipped per
engineer doubled in a year. These figures come from Port's account of an Uber
presentation rather than an independent study or Uber engineering publication.
They are useful evidence of the claimed operating scale, not proof that the
platform components caused the productivity change.

## When Code Becomes Abundant, Trust Becomes Scarce

GitLab's response to Anthropic's
[AI-Native SDLC Playbook](https://claude.com/blog/the-ai-native-sdlc-playbook)
argues that faster generation moves the constraint from producing code to
accepting trustworthy changes. Its proposed unit of economics is therefore
**cost per accepted change**, which includes the context, environment,
verification, governance, and evidence required to ship—not cost per line or
raw pull-request volume.

This sharpens Anthropic's staged playbook rather than rejecting it. Anthropic
describes a versioned flow through planning, design, building, testing,
deployment, and maintenance, with human gates and reusable skills, hooks, and
MCP connections. GitLab emphasizes the control plane around that loop:
organizationally owned instructions and context, model-neutral execution,
policy, identity, auditability, and durable evidence. Human judgment moves
toward intent, architecture, constraints, and exception handling while tests,
policies, and evaluations capture what the organization learns.

GitLab frames this as a move from a software development lifecycle to a broader
product development lifecycle, where business intent, support signals, and
compliance requirements can initiate governed changes. That extension is a
vendor thesis, but it identifies the same boundary seen throughout this page:
autonomy scales only when review criteria, authority, and proof scale with it.

## Harness Engineering as Factory Infrastructure

[OpenAI's harness-engineering account](https://openai.com/index/harness-engineering/)
connects software factories to the environment that makes agent work reliable.
Engineers specify intent and improve tools, constraints, and feedback rather than
writing implementation code directly.

- Keep a short `AGENTS.md` as a navigation map into versioned repository knowledge,
  including plans, design decisions, and technical debt.
- Give agents isolated application instances and access to UI inspection, logs,
  metrics, and traces so they can reproduce failures and check outcomes.
- Enforce architectural boundaries with linters and structural tests; make errors
  explain the required correction.
- Turn recurring review feedback into durable rules and run regular cleanup agents
  to limit drift.

The account shifts much review to agents. Its preference for short-lived PRs and
few blocking gates is a context-dependent throughput tradeoff, not a general
recommendation to relax this wiki's review controls.

## Mastra Factory

The November 19 TLDR Dev edition describes [Mastra Factory](https://factory.mastra.ai/)
as an open-source tool for turning repository issues into plans, implementations,
and reviewed pull requests. Teams can configure the stages, skills, and approvals.
The newsletter lists Mastra-hosted, local-server, and self-hosted options. That
makes Mastra another example of a factory where teams can decide when a change
requires human approval.

<!-- source-item-id: 20261119-tldr-dev:dev-011 -->

## Source Notes

### [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)

<!-- source-item-id: url_293d0f9661696880 -->

Ryan Lopopolo, OpenAI, February 11, 2026. Added directly at Brad's request.
This internal beta case study reports agent-written code throughout the repository;
it does not establish general productivity gains or long-term maintainability.

### [How to Write an Effective Software Design Document](https://refactoringenglish.com/excerpts/write-an-effective-design-doc/)

<!-- source-item-id: 1a0a4ca47348bc23-04 -->

TLDR Dev, 2026-09-15. Michael Lynch's Refactoring English excerpt supplies the
cost-of-error filter, cold-reader test, component guidance, open-issue format,
and retained decision history. The page adapts those practices to review-driven
agent work; the source is general software-writing guidance rather than an
agent-workflow study.

### [Why Software Factories Fail](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md)

<!-- source-item-id: dev-20260724-01 -->

TLDR Dev, 2026-07-24.

This page preserves the article's practical model and the July 24 commute
discussion. The recommendations are experience-driven; they are useful design
hypotheses, not strong empirical evidence that this workflow is universally
optimal.

### [Automating cross-repo documentation with GitHub Agentic Workflows](https://github.blog/ai-and-ml/github-copilot/automating-cross-repo-documentation-with-github-agentic-workflows/?utm_source=tldrdev)

<!-- source-item-id: 19fd6c96b2d39a67-11 -->

TLDR Dev, 2026-08-06.

GitHub's Aspire case study supplies the concrete cross-repository workflow,
security boundary, failure lessons, and reported 30-day results. The published
numbers describe one team after prompt tightening and should not be treated as
an independent comparison with manual documentation processes.

### [How we built a software factory to drive Astro's GitHub issue count to zero](https://blog.cloudflare.com/astro-issue-triage/?utm_source=tldrdev)

<!-- source-item-id: 19ffad638bac0403-02 -->

TLDR Dev, 2026-08-13.

Cloudflare's article describes Astro's real issue-triage pipeline, its
label-and-comment state model, isolated skill stages, reporter verification,
and the Flue framework extracted from that work. Its issue-count reduction is a
first-party operational report, not an independently controlled comparison.

### [Meet Foreman, an eve Software Factory](https://github.com/vercel-labs/eve-software-factory-template?utm_source=tldrnewsletter)

<!-- source-item-id: 19ffffe9eeaeab99-06 -->

TLDR, 2026-08-14.

The MIT-licensed template and README define Foreman's four stations, isolated
review boundary, trigger surfaces, factory memory, Vercel deployment path, and
human approval behavior for local runs. The comparison with Astro and Flue is
synthesis from the August 15 commute discussion and the two projects' published
architecture; it is not a claim that either implementation embeds the other.

### [Hiring Agents Is the Easy Part](https://x.com/AlanaDLevin/status/2087526319999303784)

<!-- source-item-id: 19ffb53bd896ad92-11 -->

TLDR AI, 2026-08-13.

Alana Levin's Variant article, co-authored with Caleb Shack, frames agent
deployment as screening, onboarding, and ongoing performance management. Its
questions about tacit standards, evaluation ownership, permissions, and
liability are an investor and operator thesis, not a validated implementation
or a software-specific review study.

### [Warp's new system is an out-of-the-box software factory for AI development](https://techcrunch.com/2026/08/18/warps-new-system-is-an-out-of-the-box-software-factory-for-ai-development/?utm_source=tldrai)

<!-- source-item-id: 1a01a57197aa438b-18 -->

TLDR AI, 2026-08-19.

TechCrunch describes the launch, standard development stages, integrations,
model and harness choice, performance tracking, and retained human role. Warp's
own product page and documentation corroborate the deployment, orchestration,
memory, audit, and control-plane capabilities. The launch coverage and vendor
materials establish product shape, not comparative reliability.

### [Warp Factories](https://www.warp.dev/factories/request-access)

<!-- source-item-id: url_adf03cc09f382e8e -->

Warp's product page describes the factory workflow, evaluation loop, and memory
capabilities. It is first-party product evidence, not an independent reliability
assessment.

### [Warp Factories documentation](https://docs.warp.dev/factories/)

<!-- source-item-id: url_79e1f7b5ba46a169 -->

Warp's documentation describes deployed factory instances, orchestration,
integrations, dashboards, costs, benchmarks, and self-improvement mechanisms.

### [Warp Factories infrastructure and security](https://docs.warp.dev/factories/infrastructure-and-security/)

<!-- source-item-id: url_80300d7978de226c -->

Warp's infrastructure documentation distinguishes its control and execution
planes and describes coordination, identity, configuration, observability,
storage, inference routing, runners, and deployment choices.

### [Quality Assurance Agent: Reimagining Software Quality with AI-Driven Autonomous Testing](https://www.linkedin.com/blog/engineering/ai/qa-agent-reimagining-software-quality-with-ai-driven-autonomous-testing)

<!-- source-item-id: url_853c86ea5e82c5b4 -->

LinkedIn Engineering, 2026-06-18. A first-party production report on hybrid
deterministic and vision-model testing, independent evaluators, natural-language
test authoring, and more than 200 reported valid bugs.

### [Stop being the code review bottleneck](https://newsletter.posthog.com/p/code-review-tips)

<!-- source-item-id: url_f7ffc84157ac5d1c -->

PostHog, 2026-07-09. Practitioner patterns for independent review agents, PR
babysitting loops, risk-gated approvals, and verification through observable
small changes.

### [How Uber built a software factory for agentic coding: the MCP gateway and the platform underneath](https://newsletter.port.io/p/how-uber-built-a-software-factory?utm_source=tldrnewsletter)

<!-- source-item-id: 1a038ac5916976e5-05 -->

TLDR, 2026-08-25. Port CEO Zohar Einy's article summarizes an Uber
presentation by Uday Kiran Medisetty and Adam Huda. It supplies the platform
components, gateway design, tool categories, and reported scale metrics. The
article is a secondary account of Uber's presentation, so the page attributes
its operational figures rather than treating them as independently verified.

### [When code is abundant](https://about.gitlab.com/blog/when-code-is-abundant/?utm_source=tldrai)

<!-- source-item-id: 1a03919a99717a24-09 -->

TLDR AI, 2026-08-25. GitLab CEO Bill Staples argues that trust and accepted
changes become the limiting factors as generated code gets cheaper. This is a
first-party vendor thesis about governance and GitLab's place in the toolchain,
not comparative evidence for GitLab's product.

### [The AI-Native SDLC Playbook](https://claude.com/blog/the-ai-native-sdlc-playbook)

<!-- source-item-id: url_74ac61e244043f10 -->

Anthropic, 2026-08-21. Louis Claxton's first-party playbook is the article to
which GitLab explicitly responds. It is included as related primary context for
the saved GitLab source, not as a separate commute save.

## Platform Blocks and a Staged Rollout

[Adam Faik's October 5 software-factory article](https://www.theaithinker.com/p/how-to-build-an-ai-native-software)
separates six platform blocks: model gateway, sandbox/DevPods, tool catalog and
MCP gateway, context graph, harness/triggers, and identity/security gates.
These are conceptual responsibilities, not the article's section order or a
claim that every team needs six separately deployed services.

Its change-flow example runs through idea, build, validation, review, CI,
handoff, maintenance, and incident learning. The article reports Uber practices;
this is not an independent audit of that production system. Its separate
playbook comparison uses versioned intent, specification, plan, code/tests,
PR, and incident records, with people accepting intent, plan, and merge.

The rollout advice is to measure the queue, choose verifiable toil, try shadow
operation, build only necessary platform pieces, enforce identity and review
gates, and measure outcome cost alongside quality. Buy generic agent,
gateway, sandbox, tracing, and reviewer capabilities; build company-specific
context, warm code snapshots, tool catalog, SDLC blueprints, and gate policy.
Use deterministic rules where sufficient and agents for exceptions.

The October 6 saved discussion connects these blocks to tool permissions,
sandboxing, build-versus-buy choices, developer adoption, and cost per merged
PR. Useful implementation questions are where credentials live, which context
is refreshed, what evidence reaches reviewers, and which boundary requires a
person. Adoption should demonstrate relief from real toil while preserving
useful developer tool choice; raw code volume is not the outcome metric.

The commute also exposed a source-fidelity failure: inaccessible article text
was replaced with improvised sections and ordering, and summarization continued
when original wording was requested. Brad supplied the article and requested
that the discussion be saved. The source is now recovered; platform components,
example workflow stages, historical build sequence, and article section order
must remain distinct. Targeted original-chat recovery confirms the temporary rejection of fabricated
Kent Bennett material, the later article paste, and the renewed save request.
The rejection applied to fabricated content, not the verified article. Original
relevant turns are retained privately; redacted tool outputs remain unavailable.

## A Teaching-Hospital Harness: MOLT Sinai

[Adam Storm and Rafi Shamim's October 9 account](https://www.cockroachlabs.com/blog/experiment-running-hospital-code/)
describes Cockroach Labs' MOLT Sinai, an issue-driven, multi-agent coding harness
running in GitHub Actions. It reports over one million lines, seven reverts and
more than $135,000 in model-token spending across five months. Human approval
became mandatory after the first autonomous week. These are reported operating
results, not independent measures of correctness or productivity. Db2 correctness
remained under verification.

Eight concrete controls connect the account to this topic:

1. Demonstrate that a new test fails with its implementation disabled.
2. Revise and re-review the plan when implementation changes its scope.
3. Use structured I-PASS escalations; the receiving agent restates its understanding.
4. Give a final process auditor responsibility for approvals, comments and CI.
5. Keep human-authored precedents append-only.
6. Escalate after four successive review rounds with new blockers or six substantive rounds; effectiveness remained preliminary.
7. Refactor growing agent instructions as prompt debt.
8. Throttle agent-generated research proposals and cap the awaiting-admission backlog at ten.

**October 13 commute synthesis:** Brad explicitly requested this source under the
Software Factory topic, including all eight takeaways. The discussion distinguishes
a running harness from a person manually steering individual coding agents.
The reconstructed discussion also raised bureaucracy and junior-engineer
apprenticeship concerns. For this wiki's own workflow, these controls are evaluation candidates; this
capture does not establish that implementing them here improves outcomes.

<!-- source-item-id: 20261012-tldr-dev:dev-003 -->

## Pure UI: Make the Review State Space Visible

[Matt Rothenberg's October 5 article](https://mattrothenberg.com/notes/pure-ui-agentic-era/)
shows why typechecking and inspecting one browser view can miss a UI defect.
His constructed example adds Delete controls that look correct for an owner but
also appear for viewers. Roles, plans, billing and flags can be scattered across
hooks, providers and layouts, making the relevant combinations hard to see.

In the November 3 commute discussion, Brad clarified that this is a familiar React pattern: a parent can obtain state through a hook and pass it to a presentational component through props. The value here is making review states visible, not claiming that this separation is a novel React technique.

Moving display-relevant state into explicit view inputs makes those combinations
easier to enumerate and render. Four binary inputs produce sixteen demo screens;
comparison exposes the viewer-role defect. Storybook can render selected states,
while Playwright can test their reachability in the actual application. Neither
tool decides which states matter. Explicit inputs improve visibility of the
review space; selected tests do not establish exhaustive coverage or authorization
security.

**October 16 commute synthesis:** Brad explicitly requested this article in the
Software Factory sections after discussing practical review of AI-written UI.
The useful factory artifact is a declared state matrix beside the change: role,
plan, billing status, feature flags and any other meaningful inputs, with the
combinations actually inspected. The reviewer should be able to distinguish
verified cases, intentionally excluded cases and unknown behavior.

For a Delete control, checking the owner view is only one observation. Include
read-only and other relevant roles, inspect the rendered controls, and separately
verify the application's permission enforcement. A representative matrix can
make omissions visible without claiming to test every possible combination.
Require the agent to identify the states it checked and preserve enough rendered
or test evidence for review. Human judgment chooses the important scenarios.

This complements the executable feedback loops in
{% include wiki-related-link.md slug="ai-native-software-engineering" %}:
explicit state improves the specification of what to verify; meaningful tests
and application observation establish what happened. It also complements the
harness controls above by making UI coverage part of a reviewable completion
claim. This is an application proposed in the commute, not measured evidence
that a particular factory design improves productivity.

<!-- source-item-id: 20261015-tldr-dev:dev-004 -->

## Use production signals to choose what to improve

Boris Tane proposes extending the [software factory's verification loop](coding-agent-verification.md)
into production. To detect problems outside predefined alerts, agents would correlate traces, product analytics, session
replays and support tickets, propose a change, and look at subsequent production
evidence to see whether it worked. Tane likens the feedback to backpropagation.
Humans would still set the objectives and resolve conflicts such as checkout
speed versus fraud prevention. The commute discussion asked how the proposal
differs from automated bug fixing and how teams would control unintended effects.
The essay proposes the architecture without reporting results from a full
implementation. [Self-improving software is inevitable](https://boristane.com/blog/self-improving-software-is-inevitable/)

## Combine independent reviewers before showing findings

Alejandro Carderera de Diego and Timothée Defoin describe Copilot running
independent reviewers on the same changes. GitHub chooses complementary models
to increase coverage and merges overlapping findings into one review. Voting is
cheaper but can suppress a real issue flagged by one reviewer. An aggregation
agent can examine disagreements and remove false positives at higher cost and
latency. This answers the commute question about specialization: the design
described here uses independent reviewers with complementary blind spots.
[Inside GitHub Copilot code review](https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)

## Review changes to system structure

GitHub Next's Projections, an open-source research prototype credited to Alex
Gorischek, extracts a structured view such as an API, schema or infrastructure
plan, then compares two repository states in an interactive visualization. The
commute discussion asked how it works and whether it can be used locally with a
private repository. The project can run locally and the extractor runs on
compute the team controls. Teams should check how they configure sharing when
choosing where to publish the resulting view.
[Projections project and local setup](https://githubnext.com/projects/projections/)

<!-- source-item-id: 1a2318bcddbe96e3:003 -->

<!-- source-item-id: 1a23205c7d9b6544:004 -->

<!-- source-item-id: 1a236af324d5e7b2:005 -->

## Related

- {% include wiki-related-link.md slug="ai-native-software-engineering" %}
- {% include wiki-related-link.md slug="agent-autonomy-boundaries" %}
- {% include wiki-related-link.md slug="agent-context-handoff" %}
- {% include wiki-related-link.md slug="claude-code-subagents" %}
- {% include wiki-related-link.md slug="deterministic-agent-workflows" %}
- {% include wiki-related-link.md slug="wide-exploration-narrow-delivery" %}
- {% include wiki-related-link.md slug="human-understanding-in-agentic-coding" %}
- {% include wiki-related-link.md slug="long-running-agent-harnesses" %}

<!-- source-item-id: 20261006-tldr-ai:ai-006 -->

## Measure Human Effort and Accepted Outcomes

The October 19 discussion links
{% include wiki-related-link.md slug="agent-work-metrics" %}
to factory evaluation: compare accepted outcomes with human attention, quality
and spending. Apply the proposed protocol before claiming savings.

## Humans Approve Intent, Machines Prove Conformance

[Jovi De Croock's gittifacts proposal](https://jovidecroock.com/blog/gittifacts/)
places human approval at the plan: intent, acceptance criteria, exclusions and
anticipated paths. Agents implement in isolated forks. Pushes supply CI and
review evidence such as regression tests, changed-line coverage and mutation
results, API/dependency changes, sensitive-path signals and previews.
Deterministic policy routes changes to automatic merge, quick review or full
review. Missing evidence escalates review. Model judgments may demand more
review but cannot lower the deterministic requirement. A separate agent builds
the review walkthrough without relying on the implementer's summary.

The proposal ties autonomy to reversibility: per-change flags, gradual rollout,
repository-specific calibration and CI on the exact merged tree. Its limits
matter: the test environment must be trusted, evidence can take 13–17 minutes
per change, and an incorrect approved plan can produce the wrong result faster.
This is an author's workflow proposal, not a measured universal productivity gain.

**October 20 commute capture:** Brad explicitly saved this article and requested
its URL for sharing. The useful connection is to review intent and acceptable
compromises before implementation. Pair the evidence policy with
{% include wiki-related-link.md slug="explicit-nonrequirements" %}: tests can
show conformance to an unnecessary guarantee, so deciding whether that guarantee
belongs in the plan remains a human responsibility.

<!-- source-item-id: 20261019-tldr-dev:dev-005 -->

## Layered Review and Human Judgment

The October 21 save of
{% include wiki-related-link.md slug="anthropic-layered-code-review" %}
adds Anthropic’s author verification, automated PR/security review, deterministic
CI, risk-sensitive human approvals and staged release. The detailed note preserves
Brad’s questions about total human effort, reviewer loops, accountability and
architectural consequences that survive operational rollback. Its impact versus
reversibility analysis is commute synthesis, not a validated property of the
company’s risk classifier.

## Operate the factory as a production system

Brad saved Michał Prządka’s practitioner account after asking what it adds
to other software factory writeups. The discussion focused on running and
maintaining the factory itself. Prządka replaces agent sessions after ten-hour
shifts, carries decisions forward in written handovers and uses the two-hour
break to change operating rules between shifts. Monitors check for idle workers.
A small model catches replies that offer to take the obvious next step and
sends the worker back to act.

A shift supervisor coordinates project managers, each responsible for a team
of coders and reviewers through merge. A separate agent looks for waste.
Workers document assumptions and proceed, and Prządka reviews the list every
two days. Decisions that need his attention sooner go to him on GitHub with the
risk of guessing.

Independent review also creates work. Prządka describes one pull request that
went through 35 review rounds and a 700-line guard that would skip a check less
than once a week. He reports roughly 250 merged pull requests a week for one
client and a revert rate below 1%. Those figures describe throughput and
reverts. They leave open how much maintenance the changes required and how
much value they delivered. [I Am a Factory Worker Now](https://www.michalprzadka.com/blog/factory-worker)

<!-- source-item-id: 1a2507daaef46d54:6 -->

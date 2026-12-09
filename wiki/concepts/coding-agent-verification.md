---
type: concept
title: 'Coding Agent Verification'
aliases: []
tags: ['ai-agents', 'developer-tools']
wiki_slug: coding-agent-verification
created: 2026-11-23
updated: 2026-12-08
confidence: medium
# prettier-ignore
provenance: [{"source_item_id":"20261117-tldr-ai:ai-014","url":"https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/"},{"source_item_id":"1a22c6dc1c4140fe-item-006","url":"https://jonathannen.com/cold-cases/"},{"source_item_id":"1a255970d15c5e8e-12","url":"https://github.com/antithesishq/bombadil"}]
---

# Coding Agent Verification

[Addy Osmani's account of Claude Code verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)
describes how a team gives coding agents evidence that a change works. The
commute worked through each mechanism and asked where to run checks, what a
commit gate actually proves, and how a team can tell whether its reviewer
finds meaningful defects.

## Choosing what to test

- **End-to-end tests** exercise a user flow in a running system. A browser,
  mobile simulator or local API harness provides evidence tied to a specific
  failed step. A fast, reliable project verification skill can encode how
  to start the app, run the flow and inspect the result.
- **Property-based tests** generate inputs and check a property across them.
  Examples discussed include a round trip through serialization, the
  invariant that normalization is idempotent, and equivalence with a simple
  reference implementation. The article advises running cheap checks early
  and heavier tests before committing. It gives no runtime budget or
  dedicated CI stage for property-based tests.
- **Differential tests** feed the same generated or representative inputs to
  two implementations and compare results. An existing implementation can
  serve as the oracle for a migration. Normalize irrelevant output
  differences and explicitly record intended changes. A matching result
  shows preservation of behavior for the tested inputs.

## Property-based browser testing with Bombadil

[Antithesis's Bombadil](https://github.com/antithesishq/bombadil) explores a
running interface and checks properties as it goes. Here a property is a
condition that should hold across many interaction sequences. A scripted
end-to-end test typically fixes the sequence and expected outcome in advance.
Generated sequences explore combinations of actions and timing that the
author of a script may never think to include.

The December 8 discussion used an example of switching the selected account,
navigating back and submitting while an earlier request is still pending.
The account shown when the user submits should agree with the account the
application acts on. A browser test can exercise the interaction among
navigation history, frontend state, delayed responses and backend behavior.
Unit and integration property tests can cover narrower rules with more
control over inputs. Keep scripted end-to-end tests for essential flows and
use generated sequences to explore what happens between those known paths.
A coding agent can help write the properties once the owner states what the
application must guarantee.

<!-- source-item-id: 1a255970d15c5e8e-12 -->

## Review and commit evidence

Osmani reports that owners write checks and that Claude escalates failures
after three unsuccessful rounds. The team has 39 reliability checks and
typically selects three to ten based on the diff. One checks that a modified
message format can still load older transcripts through `--resume`. The
article gives no implementation details for the trigger matcher.

The team tunes one primary reviewer and carries earlier findings into later
rounds. Managed Claude Code Review reads `REVIEW.md` from the base or default
branch. `CLAUDE.md` can guide ordinary agent work, and local review commands
need their own verified configuration. Use an independent rule source and
attach evidence to the commit reviewed. Run inexpensive tests, builds and
lint checks before opening a pull request.

The described commit stamp records the verification performed, including an
explicit absence. The session gate looks for `/code-review` or `/verify`;
a recorded invocation by itself supplies no evidence of a passing result.
The gate can be off, log what it would block in observe mode, or block in
enforce mode. A commit can carry an explanation. After two blocked attempts
in a session, the next can proceed under the team's escape rule.

## Measuring and improving the checks

The team replays historical incidents at their original repository state
using a short answer key for the actual defect. Stable, size-matched merged
changes help measure over-flagging. Hold-out cases stay separate from tuning
cases. Checking recall at each stage shows whether a candidate defect was
discarded later. The commute distinguished severity from provenance: a
pre-existing defect can be serious even when the current author did not
introduce it.

Osmani describes two feedback paths. A repeated, diff-visible pattern from
at least two PRs can become a rule after three agents challenge it and a
human approves it. For a known incident, two of three independent bug finders
must reproduce the finding to count it as detectable in the replay. Missing
a detectable bug on a small diff can justify a targeted rule.

The article says to investigate flaky tests and document a deletion if the
cause cannot be found. The commute called out the coverage cost of deleting
a check. Keeping the suite and instructions small works best when each
retained check has a clear purpose and known evidence. The human owner's job
is to define the acceptance criteria and assess the resulting evidence.

## Cold reads check the PR description against the diff

Jon Williams gives an agent a clean context with the diff and codebase and
asks it to describe the change. A separate judge compares that account with
the PR description, diff and history. An A is one condition for auto-merge.
In 1,894 PRs, 15% had a discrepancy relevant to a reviewer. Williams counted
242 omissions, 97 contradictions and 21 claims unsupported by the diff.
C-or-worse grades rose from 2.4% for changes of ten lines or fewer to 39.5%
above 1,000 lines. Longer descriptions did not score better. [How effective are Cold Reads for Agentic Review?](https://jonathannen.com/cold-cases/)

The raw share graded C or worse fell from 33% in September to 8% in
November, as median diff size fell from 106 to 37 changed lines. Holding
size mix constant, Williams reported 28% in September and 10% in November.
The commute discussion proposed using the grade alongside correctness
tests and conventional review. A blocked PR gives the team a chance to
inspect the discrepancy, such as a stale description, unreported side effect
or UI-only guard, and fix how the change was produced. The original page
was available during intake and confirmed the figures discussed from a
reproduction.

<!-- source-item-id: 1a22c6dc1c4140fe-item-006 -->

## Related

- {% include wiki-related-link.md slug="agent-memory-and-verification" %}

<!-- source-item-id: 20261117-tldr-ai:ai-014 -->

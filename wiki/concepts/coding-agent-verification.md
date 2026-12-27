---
type: concept
title: 'Coding Agent Verification'
aliases: []
tags: ['ai-agents', 'developer-tools']
wiki_slug: coding-agent-verification
created: 2026-11-23
updated: 2026-12-27
confidence: medium
# prettier-ignore
provenance: [{"source_item_id":"20261117-tldr-ai:ai-014","url":"https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/"},{"source_item_id":"1a22c6dc1c4140fe-item-006","url":"https://jonathannen.com/cold-cases/"},{"source_item_id":"1a255970d15c5e8e-12","url":"https://github.com/antithesishq/bombadil"},{"source_item_id":"1a25ac153762682b:003","url":"https://claude.dev/blog/our-prs-doubled-every-45-days/"},{"source_item_id":"1a25ac153762682b:012","url":"https://swizec.com/blog/if-you-liked-it-you-shoulda-put-a-linter-on-it"},{"source_item_id":"1a2989a6a16e9e4f:12","url":"https://addyo.substack.com/p/testing-for-coding-agents"},{"source_item_id":"1a29da9dbceabb9e:05","url":"https://github.com/githubnext/pdd-kit"}]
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

## Testing for coding agents

The December 22 commute saved [Addy Osmani’s Testing for coding agents](https://addyo.substack.com/p/testing-for-coding-agents)
and requested the full taxonomy of checks. The newsletter describes automated
verification as a feedback loop that lets coding agents discover mistakes and
correct their own work. The saved discussion distinguishes these categories.

| Verification                     | Purpose and practical use                                                                                                                                                                                                                 |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Type checking, linting and build | Catch incompatible types, violations of code rules and compilation errors early. Give the agent a fast, repeatable command with clear pass/fail results and actionable diagnostics.                                                       |
| Unit tests                       | Check concrete expected outputs for small units of behavior. Reproduce a reported defect with a failing test before changing the implementation so the test can demonstrate the fix.                                                      |
| Integration tests                | Exercise components with real dependencies, such as a containerized database. Use test environments or mocks when an external service cannot be controlled.                                                                               |
| End-to-end tests                 | Exercise critical user journeys and failure paths in a running system. Check several relevant outcomes, isolate seeded fixtures, use semantic selectors and event-based waits, parallelize independent tests and investigate flaky tests. |
| Property-based tests             | Generate inputs and shrink failures to minimal counterexamples. Check invariants such as bounds, serialization round trips, idempotence and equivalence with a simple reference implementation.                                           |
| TLA+ model checking              | Explore possible state transitions and concurrency failures in distributed systems before implementation. Deliberately violate an invariant to check that the specification catches it, and test the resulting implementation separately. |

The saved discussion also describes a Claude Code workflow. A human approves
the user journeys, the agent implements Playwright tests incrementally, and a
deliberate break confirms that a test can detect failure. Document the test
commands, protect the tests from inappropriate edits, and enforce execution
through hooks, CI and manual review. Run quick smoke tests locally and slower
full suites in CI where appropriate.

These checks support safe delegation by giving the agent observable evidence
of its work. Product value, user experience, maintainability and security
still require human judgment.

<!-- source-item-id: 1a2989a6a16e9e4f:12 -->

## Proving a rule and checking it in CI

<!-- source-item-id: 1a29da9dbceabb9e:05 -->

[Proof-Driven Development Kit](https://github.com/githubnext/pdd-kit) is a
Microsoft Research and GitHub Next prototype. The developer describes a
behavior and reviews the logical specification. The agent writes a proof
that the implementation satisfies those rules, runs the verifier and adds
the check to CI. A failed proof can expose a mistake in the code or a rule
that needs clarification. External functions that the proof assumes correct
still need explicit contracts and tests.

Brad asked how widely teams had adopted the kit. The discussion reported
896 stars, 46 forks, 707 commits and 224 new stars the previous day. Those
unverified session figures measure interest and repository activity. The
discussion found no evidence of widespread external production deployment.
A practical trial would start with a bounded rule, such as when a cart
qualifies for free shipping, and check that the proof survives a change to
the checkout implementation.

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

## Decide which changes need human review

Mohamed Hegazy's December 8 Claude.dev Engineering article describes a review
policy that combines automated checks and risk classification. Anthropic used
incidents, public issues, reverts, follow-up fixes and failed canary promotions
to evaluate the checks. It held back some historical changes for evaluation.
Lower-risk changes could land with the author as the only human or without a
human reviewer where policy allowed. Sensitive paths kept human involvement.
A shared policy set defaults, with teams able to override classifications for
their product or folder. PR Steward handled conflicts and test failures while
approval and merge remained separate decisions.

The commute asked about authorship and publication, then walked through the
article's sections, paragraphs, figures and table. One important example was
Claude Code CLI startup. A crash before auto-update can leave users unable
to recover through the normal update path. Reducing the code loaded at
startup narrowed the surface that needed strict review. After merge, daily
reliability and incident data fed into classifier evaluations and revisions.
[Hegazy's original article and figures](https://claude.dev/blog/our-prs-doubled-every-45-days/).

The article reports that reverts fell from 4.9 to 1.6 per thousand changes from
June to October, excluding fix-forwards, while merges grew more than sevenfold.
For the web app, median approval wait went from 5 to 2 hours, merge to
production from 11 to 4, and first push to production from 21 to 8. The
discussion called out that review, deployment and reliability work happened
in parallel. The improvements cannot be attributed to approval changes alone.

<!-- source-item-id: 1a25ac153762682b:003 -->

## Turn recurring review comments into linters

Swizec Teller's December 8 blog post describes converting team-specific review
rules into automated checks that developers and agents can run before pushing.
He reports about 107 custom linters, a drop in low-risk PR merge time from
20 hours to 57 minutes, and an increase from about 5 to 13 merged PRs per
person per week alongside other workflow changes.
[Swizec Teller's original article](https://swizec.com/blog/if-you-liked-it-you-shoulda-put-a-linter-on-it).

The commute asked what was new about the approach and which stack it applied
to. It discussed Python, Flask, SQLAlchemy, React and TypeScript, and rules
for service boundaries, React effects, type assertions, structured logging
and design tokens. The observation was that agents lower the cost of writing
checks for a team's own conventions. A linter can resolve a recurring review
question while an approval policy determines when the remaining decisions
need a person.

<!-- source-item-id: 1a25ac153762682b:012 -->

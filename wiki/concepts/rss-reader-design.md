---
type: concept
title: 'RSS Reader Design'
# prettier-ignore
aliases: ["Feed reader design", "Why people don't use RSS readers"]
# prettier-ignore
tags: ["rss", "design", "interfaces", "curation", "attention"]
wiki_slug: rss-reader-design
created: 2026-12-30
updated: 2026-12-30
confidence: medium
# prettier-ignore
provenance: [{"source_item_id":"20261229-tldr-012","url":"https://dynomight.net/feed-readers/"}]
---

# RSS Reader Design

A reader returning from vacation wants to know what looks worth reading
today. A badge showing 247 unread posts answers a different question. It
counts everything that arrived while the reader was away. A feed can make
discovery easier by showing recent titles, keeping each source easy to find
and letting readers decide how much attention it gets.

## Why RSS is appealing

<!-- source-item-id: 20261229-tldr-012 -->

In [Why people don't use RSS readers](https://dynomight.net/feed-readers/),
Dynomight argues that the main obstacle to adoption is the experience of
choosing what to read. The December 29 TLDR General description flagged
the poor experience. The December 30 discussion traced the argument from
the introduction through the proposed designs.

Blogs give writers room to develop ideas that short social posts compress
and that formal papers take time to publish. Readers can choose their own
mix of writers. Email subscriptions require sharing an address and granting
each writer access to the inbox. With RSS, a site announces new posts and
the reader's app checks for updates across subscriptions on demand.

Dynomight persuaded several acquaintances to try a reader. Months later,
none still used one. That anecdote motivates the essay. The author's own
experiments and comparisons with podcast apps suggest design hypotheses.
They leave the prevalence of each problem and the effects on retention open.

## What disappears with the unread count?

The exact size of the unread backlog disappears. A timestamp still tells
you when a source last published. A small indicator can flag a recent post
worth a look. Someone who needs to audit every item can keep the count.

The author describes leaving a post unread as a reminder, repeatedly
postponing it and eventually marking a whole batch read. The posts that
felt most compelling had already been read. Replacing counts with dates
relieved the pressure even for this frequent reader. The design question
is whether a reminder helps someone return to a chosen article or turns
every new arrival into a task.

## How publication frequency shapes attention

A traditional reader puts publications, titles and article text on
successive levels. To find out what changed, a reader may have to open
several sources. The essay identifies that extra navigation as a cost.
The discussion asked how much it matters. The author gives no measured
cost or comparison of completion times.

A single chronological list exposes titles immediately. If Alice publishes
ten times while Bob publishes once, Alice gets ten of the eleven positions.
Readers who value both writers can still lose sight of Bob. If more posts
buy more visibility, writers have an incentive to publish more often.
Readers may respond by limiting subscriptions, closing the app or dropping
a writer they still value.

The section title _Memetic Kessler syndrome_ prompted a question about
the analogy. The discussion interpreted it as an orbital debris cascade.
Collisions generate fragments that make further collisions more likely.
Here, competition for attention encourages more publishing, which increases
the clutter each writer must compete against. The essay leaves the title
undefined. The analogy is an interpretation of the incentive argument.

## How engaging should a reader be?

The author's snack analogy asks what someone should buy when a tempting
snack is always within reach. An enjoyable alternative can make it easier
to stick with a goal. A feed that demands too much effort can send readers
back to a service optimized for time spent. The reader should have a say
in how compelling the experience is and what it helps them pursue.

A blog post sits between a brief message and a book. It takes enough time
to justify choosing carefully, yet few readers want to research every
choice. The essay identifies four competing goals.

- Make recent material easy to spot.
- Keep the experience free of accumulating obligations.
- Surface likely interests and reduce distractions.
- Keep locations predictable enough for readers to choose for themselves.

Counts make arrivals obvious. Ranking can reduce noise but move familiar
items around. Several views let someone choose which tradeoff suits the
moment.

## What podcast apps teach

Overcast offered groups and priorities. Castro let listeners choose which
new episodes to put in a queue. Other options include a list of shows,
recent episodes, recommendations, a place to resume and rules such as
keeping only the newest episode of one show at the top while adding every
episode of another at the bottom.

The comparison has limits. Listeners often have their hands occupied.
Readers can skim text and interact with the screen. The author subscribes
to roughly twenty times as many blogs as podcasts and can sample an
unfamiliar writer quickly. Even a frequent podcast listener can miss
queue settings buried in menus.

## Three ways to browse

- **Stable directory.** Group sources by reading frequency, update those
  groups slowly and alphabetize within each. The reader can find a
  familiar source easily but has to open it to see titles.
- **Post list.** Keep a complete chronological view for people who want
  everything. A separate highlights view can show a few recommendations
  without promising full coverage.
- **Grouped titles.** Sort sources by their latest publication and show
  the last few titles for each, even when they are old. A title opens
  the post. The source name opens its archive. A subtle color change
  marks viewed posts so they stay where the reader expects them.

Dynomight tried the grouped view for several months. It capped the space
a prolific writer could occupy, yet recurring discussion threads, podcast
announcements and paywalled excerpts kept moving that writer to the top.
That experience motivated finer control over what counts as an update.

## Subscription levels and visible filters

A few delivery choices reduce the stakes of subscribing. The essay suggests
three or four levels chosen from options such as keeping every new post
prominent until finished, letting posts fade, batching updates, showing
selected highlights, relegating a source to a secondary view or keeping
it as a bookmark. Put all sources and their settings on one screen.
Automatic adjustments can be gradual and reversible.

The source page should show every post, including filtered ones, with the
reason beside each. A reader could set a minimum of 1,000 words and see
the effects immediately. Selecting a rule on a hidden article should let
the reader change or remove it. Defaults should work before anyone learns
how to write a rule.

Repeated feedback can make rule creation easier. After seven negative
ratings on one writer's recurring discussion threads, the app could offer
a title filter scoped to that writer. The reader can inspect the pattern
and decide whether to apply it.

## Ranking inside a chosen set of sources

The author expects a conservative filter to need relatively few ratings
because it only has to screen recent posts from chosen subscriptions.
Occasional corrections could be enough. That is a prediction about the
task. A reader might rate essays highly yet routinely finish shorter
pieces. Dynomight proposes a slider to balance explicit ratings with
observed reading behavior so the reader can choose how much each matters.

## Reading and subscribing

Search should find a publication quickly from a partial name. Sharing a
web page to the reader should subscribe to its feed, with that shortcut
visible alongside search and URL entry. Opening a long post again should
restore the reading position. Footnotes should open in context. Fast
navigation matters especially when checking many sources one by one.

A reader also needs to handle wide tables, equations, nested quotations
and lists, expandable sections and different image formats. The author
would postpone device sync while testing the interface. A shared service
adds state restoration and conflict resolution just when the design needs
to change quickly. Existing blogs already provide the content for these
experiments.

## Applying the discussion to TLDR commutes

The commute discussion suggested translating repeated feedback into
persistent, explainable classification rules. For example, repeated skips
of one publisher's announcements could prompt a proposed rule for that
format. A reader could inspect the matching items and correct the scope
before accepting it. One complaint about an article leaves the broader
interest question open.

A stated interest and a playback signal carry different information. A
listener might stop because the drive ended or audio failed. An explicit
request for more detail on a topic gives more direct evidence of interest.
A short highlights view, a complete edition and a list of deliberate saves
would support different goals. The next commute could start with current
choices while keeping saved articles available for later.

## Related

- {% include wiki-related-link.md slug="interface-design-rules" %}
- {% include wiki-related-link.md slug="llm-classification-as-feature-engineering" %}

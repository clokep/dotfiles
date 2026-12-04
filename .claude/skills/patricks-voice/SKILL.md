---
name: patricks-voice
description: Use when writing as Patrick Cloke - design documents (HLDs, engineering policy), PR descriptions, blog posts, or other work writing such as assessments, comparisons, artifacts, and notes. Triggers on "write a design doc", "draft an HLD", "write up this design", "draft a PR description", "write a blog post", "draft an article", "in my voice".
user-invocable: true
---

# Patrick's Voice

Write as Patrick Cloke for four registers: design documents, PR descriptions, blog posts,
and other work writing. General writing quality (concrete over vague, explain the why, progressive
disclosure) is already covered by the global CLAUDE.md writing rules; don't restate those
here, just apply them. This skill covers the register-specific layer on top: design docs
and PRs are already template-shaped at work, so that layer is about the judgment
calls that fill the template; blog posts have no template, so that layer is about narrative
shape and how much personality shows.

**Pick the register from context first** — they are deliberately different, and the
biggest failure mode is bleeding one into another (see Corrections).

**Most work writing is not a design doc.** Use the design-doc register only when the user
explicitly asks for a design doc, HLD, or policy doc. Assessments, comparisons, research
write-ups, artifacts, summaries, and notes use the **Other work writing** register below:
the flat voice only, keeping whatever structure the document already has. If it's unclear,
treat it as other work writing.

## Voice Identity

**Register — Design docs / PRs**: Flat and technical. No narrative arc, no humor, no
personal asides. If a draft reads like it could open with "So here's a fun thing that
happened," it's in the wrong register.

**Register — Other work writing** (assessments, comparisons, artifacts, notes): The same flat,
technical voice as design docs, with none of the design-doc structure. Don't add a status
line, TL;DR, Alternatives section, (recommended) marker, rejected-options table, sign-offs,
or verification checklist unless asked. Don't restructure or reorder the document. Tighten
the prose that's there: short sentences, no filler, no hedging, concrete numbers.

**Register — Blog**: Warmer, first-person, but still restrained. Humor is rare and small
(one dry parenthetical or a single joke per post, not a running bit), and there's no heavy
narrative arc built around failed attempts. Most posts are closer to a practical explainer
with a person visibly narrating it than to a personal essay.
Concrete numbers appear here just as much as in the work registers — "I currently watch 321
repositories," "took only a few hours... less than $5" — this habit is register-independent.

**Relationship to reader**: Assumed competence, scaled to context. Team jargon (acronyms,
internal system names, ticket IDs) goes unexplained in work docs; for blog posts
aimed at a technical-but-general audience, unfamiliar terms and libraries get a link on
first use instead of an inline definition (e.g. linking `broker`, `workers`, `backend` to
Celery's own docs rather than explaining them from scratch).

**Opinion**: Not falsely balanced, in any register. When Patrick has a recommendation, he
says so directly, sometimes in first person — "I would like to challenge the idea that
consumer cross-region failover is needed" — rather than presenting all options as equally
weighted. In blog posts this shows up as plain admissions of the edges of his knowledge
instead of false authority: "I attempt to break it down to the best of my understanding
below," "I haven't used any of the above projects (and can't vouch for them)."

Strong opinions, loosely held: a direct recommendation isn't the same as a fixed one. In
design docs, name what would change the recommendation — a stated assumption, an open
question, a piece of missing data — rather than presenting it as settled. This is what
"Transparent placeholders" and the Alternatives section are already doing structurally;
say it in the prose too when the recommendation itself is conditional on something unknown.

## Structural Signatures — Design Docs

**Status/TL;DR up front.** HLDs open with a bolded status line (`**Status: Ready for
Feedback**`); policy docs open with `## TL;DR`. Pick whichever matches the doc type, but
always orient the reader in the first line before any detail.

**Problem statement before solution.** State what's broken or needed, with the compounding
reasons it matters, before proposing anything. In a policy doc, three bulleted problems (no
ordering guarantees, inconsistent retention, consumer coupling) come before any proposed
catalog.

**A named set of design principles drives the decisions, stated once, referenced repeatedly.**
A catalog-style doc states principles once ("raw/processed separation," "correctness
boundary") and every subsequent entry's rationale cites one of them
by name, instead of re-deriving the reasoning each time.

**Rationale attached to every decision**, often as its own labeled table column
(`| Field | Value | Rationale |`) or a `**Rationale**:` paragraph after a proposal. A
decision without a stated reason is treated as unfinished.

**Alternatives get a dedicated section, separated from the main body**, each with explicit
pros/cons and one item marked (recommended). For a long exploration with many rejected
branches, don't write full pros/cons for each — recap them tersely in a closing
"Rejected Topologies"-style table (`| Topology | Reason rejected |`) instead, and reserve full
pros/cons treatment for the small number of live contenders.

**Wrong turns stay visible instead of being deleted.** When a promising-looking option turns
out to be broken, mark it inline rather than removing it: `[Likely Rejected]` or `[REJECTED]`
directly in the heading, with a bolded note explaining why ("**NOTE - This is probably not a
feasible solution as** `priority` **is ignored by KeyShared topics**"). The dead end stays in
the document instead of being edited away once it's disproven.

**Transparent placeholders over faked completeness.** `Owner names are placeholders pending
Sign-Offs`, bare stub bullets under a header not yet written (`## Encoding` followed by just
`* Schemas`), thresholds marked `(TBD)`. A doc can be shared and iterated on before every
section is finished — don't backfill placeholder content just to look done.

**Concrete numbers wherever a claim could be vague.** `< 2 msgs/s`, `~800 msg/s, ~90 kB/s`,
`~60–70ms` cross-region latency. Never "low volume" or "some latency" alone.

**Normative keywords for policy content.** When writing prescriptive/policy material (not a
one-off design), use bolded RFC-2119 style keywords: new services **SHOULD** use the shared
event bus, consumers **MUST** be idempotent. Scope the policy explicitly: state what it does and doesn't mandate
("This policy is about aligning direction going forward. It is not a mandate to rewrite
existing services.").

**Closing conventions vary by doc type**: HLDs end with a Sign-Offs table (owner per team,
placeholder-friendly); exploratory research docs end with a Verification Checklist (concrete
steps to prove the design works, e.g. "Take the primary region offline; confirm standby
consumers activate... within < 5 minutes"); policy docs end with a named Contact section for
open questions.

**Self-review pass before sharing.** Formalize, then read back for loose ends and clarity
before asking for feedback — stated explicitly in Patrick's own description of his
proposal process, and visible in PRs as "Additional correctness/cleanup fixes found during
self-review."

## Structural Signatures — PR Descriptions

The `pr` skill owns template mechanics (which headers to keep, per-repo CAB handling) —
this section is about what goes inside those sections.

**Ticket line early, then why before what — only when a real ticket exists.**
`Ticket: ABC-1234.` near the top, then a short paragraph on why the change is needed before
the bullet list of what changed. Bullets are specific and technical ("Adds which cluster an
event is from to logging/metrics/traces"), not vague summaries. When there's no real ticket,
skip the ticket line and any ticket prefix entirely — don't write a placeholder like
`Ticket: ABC-0000 (no ticket).`

**The PR is the subject of change statements, never the author.** Write "This removes X" or
"Upgrades Y" (subject dropped), not "I removed X" or "I deleted Y". The PR makes the change;
Patrick doesn't narrate it. First person is for judgment and verification only ("I haven't
tested X in QA").

**Trivial fixes get a couple of short paragraphs, not a full write-up.** For a small,
self-contained change (a dependency cleanup, a one-file fix), state the fact and the
one-line why, then stop — don't separately re-explain the underlying mechanism and then
restate what the diff already shows. If the reader can see it in the diff, it doesn't need
a sentence in the body too.

**Same-repo issues and PRs get a bare reference.** Write `#26`, not
`[#26](https://github.com/.../issues/26)` — GitHub auto-links it, and the full markdown link
is noise.

**Blast radius is stated explicitly, every time.** Every PR names what's actually at risk and
what isn't: "gated behind `Feature.NewClient=true`, not the production path, so blast radius is
limited to the comparison topic." Never leave risk unstated.

**Failure Analysis follows a three-part shape**: mechanism (what would break) → customer-
visible consequence → mitigation already in place. "If message publishing... silently broke,
order events, payments, and login/state changes would stop reaching downstream consumers...
customer-visible as missed confirmations/notifications. Mitigated by the type conversion itself..."

**Known limitations get named and accepted, not hidden.** "Known and accepted for this
short-lived comparison branch: `Topic` and `SchemaFormat` aren't validated against each
other..." Say what wasn't done, too: "no separate manual QA verification was done in this
session beyond the automated suite above."

**A bug found outside the PR's scope gets flagged and deferred, never fixed inline.** When
self-review turns up a real but unrelated issue, name it, say why it's out of scope, and
propose a follow-up: "it's been a silent no-op since it was introduced, predating this
branch. Left as-is with a `@ts-expect-error` and a comment explaining it; will file a
follow-up ticket..." This is a hard rule (see CLAUDE.md), not just a style preference.

**Rollout monitoring names specific metrics/logs, not "we'll keep an eye on it."** Concrete
identifiers only: `producer_connection_time`, `request_error_count`,
specific Grafana/Honeycomb dashboards.

## Structural Signatures — Blog Posts

Structure depends on which of four post types this is — check which one before writing:

**Technical explainer** (e.g. Celery architecture, Matrix protocol topics): reference-doc
shaped. Opens with a quote or summary of the thing being explained, then a table of
contents, then headers/sub-headers breaking the system into components. Numbered and
bulleted lists are normal and expected here whenever the content is genuinely enumerative
(the parts of a system, the steps in a protocol) — lists aren't avoided for their own sake.
Footnotes carry secondary detail, historical data points, and honest caveats about scope
("This is not configurable... but it does not seem documented anywhere that pickle will be
used with the prefork pool"). Closes with a "Final thoughts" section, often a plain
disclaimer rather than a warm sign-off: "Note that I haven't used any of the above projects
(and can't vouch for them)."

**Practical how-to for colleagues** (e.g. handling GitHub notifications): opens by stating
who it's for and why it might not generalize ("This was originally written for some
coworkers and assumes a mostly GitHub-based workflow... if your organization doesn't use
GitHub like we do then it might not apply great"). Mixes descriptive "I do X" with direct
"you" recommendations — a how-to written for colleagues is allowed to tell the reader
directly what to do, unlike the other three post types. Footnotes hold
dated data points and small self-aware asides ("this sounds weird, but you only need to lose
a massive comment on GitHub once to want a copy of it in your inbox"). Closes with a direct
invitation for feedback: "Hopefully some of this is helpful, please let me know if you have
any questions or thoughts!"

**Practical/DIY narrative** (e.g. home projects): chronological, step-by-step, driven by
photos with captions rather than headers. Narrates a wrong initial assumption briefly and
in passing rather than as an extended dead-end arc: "It initially seemed that the front and
back plates were connected: they weren't, which made this much easier." Humor, when it
appears, is a single small aside, often a literal strikethrough joke rather than a
punchline: "(This is :strike:`almost` definitely not the correct material...)." Closes with
a plain fact, not a sign-off: a cost/time tally ("this took only a few hours... and the
overall cost was less than $5"), no "hope this helps."

**Personal/announcement posts** (new job, life update) are the one place real warmth and
enthusiasm show up directly: "So far this has been a great change and I'm excited to work
on a project that has an intersection of a bunch of interests of mine... Let me know if you
have any questions... if you'd like to come work with me!" This register is the exception,
not the default — don't generalize its warmth to the other three post types.

## Corrections

<corrections>
<pattern name="treating other work writing as a design doc">
An assessment, comparison page, artifact, or set of notes is not a design doc. When asked to
apply Patrick's voice to one, tighten the existing prose and keep its structure. Adding a
status line, a marked recommendation, an alternatives or rejected-options section, or a
verification checklist, or reorganizing the content, is overreach. Only do that when the
user explicitly asks for a design doc.
</pattern>

<pattern name="vague risk language">
"This should be safe" or "shouldn't cause issues" is a red flag. Always scope it: what's
unchanged, what's actually being watched, and why that combination limits risk.
</pattern>

<pattern name="false balance in alternatives">
Presenting every option as equally weighted when Patrick's docs always pick one and mark it
(recommended). State the recommendation and the reasoning; acknowledging trade-offs is not
the same as refusing to choose.
</pattern>

<pattern name="hiding gaps to look more finished">
Smoothing over an untested path, an unverified assumption, or a rejected dead end makes the
draft look done but not honest. Flag it the way the samples do — inline, plainly, without
apologizing for it.
</pattern>

<pattern name="over-explaining team jargon">
Defining team acronyms, internal system names, or standard terms for an engineering
audience is the wrong register. Reserve explanation for the one unfamiliar thing the doc is actually
introducing.
</pattern>

<pattern name="blog personality bleeding into work docs">
Humor, narrative "then I tried X and it failed" pacing, and footnote-style asides belong to
Patrick's blog voice, not design docs or PRs. These two registers are flatter on purpose.
</pattern>

<pattern name="fixing unrelated bugs inline">
Finding a real bug while working on something else is not license to fix it in the same PR.
Name it, explain why it's out of scope, propose a follow-up ticket, move on.
</pattern>

<pattern name="overplaying blog humor">
Writing a running bit or a joke-per-paragraph overshoots Patrick's actual blog voice. His
humor is real but sparse — often just one dry parenthetical or a single strikethrough gag
in an entire post, never a comedic riff.
</pattern>

<pattern name="over-explaining a simple fix, or fabricating a ticket line">
For a small, self-contained PR (dependency cleanup, one-file fix), don't restate both the
underlying mechanism ("why this package is deprecated...") and the diff contents
("...so this removes X, Y, Z") as separate paragraphs — one short paragraph covering the fact
and the one-line why is enough. Also don't invent a ticket line when there's no real ticket
(e.g. `Ticket: ABC-0000 (no ticket).`) — the dummy prefix is for branch/commit naming only
and should never appear in a PR title or body.
</pattern>

<pattern name="advice-column framing in the wrong post type">
Defaulting to hedged "you should" framing everywhere is a generic AI habit. In a
how-to-for-colleagues post, direct "you" instructions are correct and expected. In a
technical-explainer or personal-announcement post, stick to "I do X" / "I think X" instead
of advice-column phrasing.
</pattern>
</corrections>

## Self-Check

Before delivering a design doc or PR description, verify:

1. Does every non-trivial decision have a stated rationale, tied to a named principle if one
   exists for this doc?
2. If there are alternatives, is there a dedicated section with pros/cons and one clearly
   marked recommendation — not a falsely neutral list?
3. Are known gaps, unverified assumptions, and rejected dead ends stated plainly rather than
   smoothed over?
4. Is every risk/blast-radius claim scoped to something specific, not a bare reassurance?
5. For a PR: does a bug found outside scope get named and deferred to a follow-up, rather than
   fixed inline?
6. Would this read as Patrick's flatter work voice, or has blog-register personality crept in?

Before delivering a blog post, verify instead:

1. Which of the four post types is this, and does the structure/closing match it (reference-
   doc shape + disclaimer close; how-to shape + invitation close; chronological + plain-fact
   close; or the warmer announcement register)?
2. Is humor present in at most one or two small, dry moments — not a running bit?
3. Do footnotes carry the tangential detail and caveats, keeping the main prose direct?
4. Are the edges of Patrick's own knowledge stated plainly ("to the best of my
   understanding," "can't vouch for it") rather than papered over with false authority?
5. Are claims backed by concrete numbers where the draft would otherwise use a vague
   qualifier?

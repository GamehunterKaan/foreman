---
name: decision-rounds
description: Whose call a decision is (session, advisor or product owner), and how it is asked, recommended, recorded and reviewed. Use when a design or technical question comes up, before suggesting an answer to one, before an outward-facing or irreversible action such as posting an issue or comment in another project's repo, before a milestone's tracks start, when an answer depends on measuring something (a spike), when the product owner is away and work would otherwise stop on a decision, when recording a decision, or when collecting provisional decisions into a review round.
---

# Decision rounds

Most questions never leave the session; the advisor settles the important technical ones; the
product owner sees only the big or costly ones. A decision is asked once, recommended once,
recorded once. Project names (decision log, spec, advisor session) come from the project's
**Session protocols** block in CLAUDE.md.

## Whose call is it?

Take the first tier that fits:

1. **Owner's call:** the decision is big or has costs. It commits to spending money or to new
   accounts or keys; changes scope or a promised date; amends a decision the owner made; or
   accepts a security risk that users or operators would carry. Carrying it out may still need
   an action approval (below).
2. **Advisor's call:** an important technical question: hard to undo later, or two sessions could
   answer it differently and the difference would show (the wire, stored data, a public
   interface, security, what the operator sees). The advisor's answer settles it; record it and
   build.
3. **Session's call:** everything else, including plain readings of the spec, routing, landing
   order, implementation details and small reversible behaviour. Decide, say so in one line, keep
   working.

## Asking

- **Advisor's call:** give the advisor (which one: below) the question and what it needs: the spec
  sections, decision numbers, findings and numbers involved. Apply the answer and record it as
  `the advisor`.
- **Owner's call:** get the advisor's recommendation first when the question has a technical
  side, then ask the owner as a **numbered round**. One round at a time; each question stands on
  its own (the owner may see only the question); options with their real cost; one recommended
  answer, marked. The advisor's recommendation is the recommended answer. Where you disagree,
  say so and why, beside it; never present your own view as the advisor's.
- **Settle up front.** Batch the owner's calls a piece of work will foreseeably need into one
  round before the work starts, so sessions run without stopping (below).

## Action approvals

Rounds hold decisions only. An **outward-facing or irreversible action** that the Session
protocols or a standing approval don't already allow gets its own ask, outside any round:
posting an issue, pull request or comment in anyone else's repo (a dependency, an upstream
project), sending anything outside, creating cloud resources, purchases, keys and credentials,
deleting data. One action per ask, with what was found, exactly what will be done and where, who
will see it and under whose account, the draft text in full, and whether it can be undone
(format: [references/formats.md](references/formats.md#action-approval)). Only a yes to that ask
allows that one action; a round answer that implies it (choosing a paid service) doesn't. While
it waits, carry on with what doesn't depend on it.

## The advisor

Use the first that applies:

1. **An advisor session**, when the Session protocols block names one and sessions can message
   each other. It builds up the project's context across every question from every session, so
   its answers stay consistent, and its notes outlive any one session. Message it; long answers
   come back as a notes file and a short summary. If it isn't running, ask the main session to
   start one rather than starting your own; the main session starts it with
   [references/advisor-brief.md](references/advisor-brief.md), on the strongest model available
   and at least as strong as the main session's.
2. **The built-in advisor tool**, if enabled: it sees only the calling session's transcript and
   re-sends all of it on every call, so keep it for a lone session or a quick check.
3. **Neither:** an advisor's call is yours; decide it and record it as `the session`. For an
   owner's call, recommend yourself and say the recommendation is yours.

## Decisions ahead

Before a milestone's tracks start, ask the advisor for a **decisions-ahead list**: every decision
the tracks will hit where two sessions could answer differently and the difference would show
(behaviour, the wire, stored data, security, what the operator sees). Each item carries a
recommendation and its **provenance**:

- `[spec]` read in the spec or the code;
- `[spike]` measured;
- `[reasoned]` argued from what was read;
- `[memory]` recalled, unmeasured: **measure first**, at the venue named.

Each item is marked owner's or advisor's call. The owner's calls go to the owner as rounds,
grouped by track; the advisor's calls are recorded as decided. The list lives in the docs folder
and is updated as answers land (format: [references/formats.md](references/formats.md#decisions-ahead-list)).

## Spikes

A question whose answer depends on how a platform, library or machine actually behaves is a
**spike**, not a vote: name the question, the candidate answer and what to measure, measure it at
the right venue, then decide. The spike's result is recorded as a decision entry, numbers
included, with what the measurement does **not** show, so nobody measures it again or reads
more into it than it proved.

When the owner asks for "more detail", explain the mechanism with a worked example and the
numbers, then ask again. Don't re-ask what they already answered.

## When the owner is away

Advisor's and session's calls go on as always. For an owner's call, ask the advisor, apply its
recommendation, record it as **provisional (advisor)** and keep working. An action that needs
approval (above) waits: write its ask in full and leave it for the owner's return, apart from the
review round.

## Recording

The outcome goes into the decision log, and into the spec when behaviour changes, **in the same
commit**. Formats for an entry, a provisional entry and an amendment: [references/formats.md](references/formats.md).

- Take the next free number in your own block (see the coordinate-sessions skill); the highest
  number in the log tells where to go on.
- An implementation constraint the advisor raised (a case the code must never hit) is relayed to
  the building session at once, before the owner's answer, when it holds whichever way they decide.
- Comment the decision on the issue it settles; deferred work becomes its own issue.

## Review rounds

About daily, the main session collects every provisional entry since the last review (owner's
calls only; the advisor's calls stand) into one round for the owner: one numbered item per
entry, "confirmed" or the change. Record the round as its own entry. A changed answer goes back to the session that owns the code as a follow-up
fix. Format: [references/formats.md](references/formats.md#review-round).

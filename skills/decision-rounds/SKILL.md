---
name: decision-rounds
description: How design decisions are asked, recommended, recorded and reviewed. Use when a design question comes up, before suggesting an answer to one, before a milestone's tracks start, when an answer depends on measuring something (a spike), when the product owner is away and work would otherwise stop on a decision, when recording a decision, or when collecting provisional decisions into a review round.
---

# Decision rounds

The product owner decides design; sessions decide everything else and keep working. A decision is
asked once, recommended once, recorded once. Project names (decision log, spec, advisor session)
come from the project's **Session protocols** block in CLAUDE.md.

## Is it a design question?

- **Design:** behaviour a user or customer would notice, a security trade-off, a public interface,
  scope, anything that amends an earlier decision.
- **Not design:** plain readings of the spec, routing, status, file ownership between sessions,
  landing order, which session does what. The session or the main session settles these and
  says so in one line.

## Asking

1. **Advisor first** (which advisor: below). Give it the question and the context it needs: the
   spec sections, decision numbers, findings and numbers involved.
2. **Then the product owner, as a numbered round.** One round at a time; each question stands on
   its own (the owner may see only the question); options with their real cost; one recommended
   answer, marked. The advisor's recommendation is the recommended answer. Where you disagree,
   say so and why, beside it; never present your own view as the advisor's.
3. **Settle up front.** Batch the decisions a piece of work will foreseeably need into one round
   before the work starts, so sessions run without stopping (below).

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
3. **Neither:** recommend yourself, and say the recommendation is yours.

Ask any advisor only important technical or design questions; plain readings and routing stay
with the session.

## Decisions ahead

Before a milestone's tracks start, ask the advisor for a **decisions-ahead list**: every decision
the tracks will hit where two sessions could answer differently and the difference would show
(behaviour, the wire, stored data, security, what the operator sees). Each item carries a
recommendation and its **provenance**:

- `[spec]` read in the spec or the code;
- `[spike]` measured;
- `[reasoned]` argued from what was read;
- `[memory]` recalled, unmeasured: **measure first**, at the venue named.

The list goes to the owner as rounds, grouped by track; it lives in the docs folder and is
updated as answers land (format: [references/formats.md](references/formats.md#decisions-ahead-list)).

## Spikes

A question whose answer depends on how a platform, library or machine actually behaves is a
**spike**, not a vote: name the question, the candidate answer and what to measure, measure it at
the right venue, then decide. The spike's result is recorded as a decision entry, numbers
included, with what the measurement does **not** show, so nobody measures it again or reads
more into it than it proved.

When the owner asks for "more detail", explain the mechanism with a worked example and the
numbers, then ask again. Don't re-ask what they already answered.

## When the owner is away

Ask the advisor, apply its recommendation, record it as **provisional (advisor)** and keep
working. Stop and wait only for what is irreversible or outward-facing: cloud resources,
purchases, keys, sending anything outside, deleting data.

## Recording

The outcome goes into the decision log, and into the spec when behaviour changes, **in the same
commit**. Formats for an entry, a provisional entry and an amendment: [references/formats.md](references/formats.md).

- Take the next free number in your own block (see the coordinate-sessions skill); the highest
  number in the log tells where to go on.
- An implementation constraint the advisor raised (a case the code must never hit) is relayed to
  the building session at once, before the owner's answer, when it holds whichever way they decide.
- Comment the decision on the issue it settles; deferred work becomes its own issue.

## Review rounds

About daily, the main session collects every provisional entry since the last review into one
round for the owner: one numbered item per entry, "confirmed" or the change. Record the round
as its own entry. A changed answer goes back to the session that owns the code as a follow-up
fix. Format: [references/formats.md](references/formats.md#review-round).

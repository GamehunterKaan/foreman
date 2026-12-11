# Decision formats

## Entry

```markdown
**D42. Sign-in locks after five failures; the limit is configurable (the product owner, 2026-03-02).**
<What was found or asked, with the numbers.> *Decision:* (1) <the first point, with its default and
whether it is configurable>. (2) <...>. *The price:* <what this leaves open, said plainly>.
<What remains, and who builds it.>
```

- Title says the outcome, not the question.
- The parenthesis says who decided and when: `the product owner`, `the advisor's recommendation,
  taken by the product owner`, `the advisor` (an advisor's call, final), `the session` (an
  advisor's call in a project with no advisor), or `provisional (advisor)` (an owner's call made
  while the owner was away).
- *The price* is required whenever a trade-off was made: the next reader needs it to reopen the
  decision honestly.

## Provisional entry

```markdown
**D57. An unknown client counts as new (provisional (advisor), track B, 2026-03-04).** <Question, the advisor's answer, what was built.>
```

## Amendment

Name the entry it changes in the title (`amends D40's "both"`) and give the reason in one
sentence. The old entry's text stays as it was: the log is append-only.

## Review round

```markdown
**D63. The product owner's review of M2's provisional decisions (2026-03-05).**
Eleven items, those made since D48; ten stand as written.
1. **D51 confirmed:** <one line of what it means>.
2. **D57 changed:** <the new answer>; track B builds it.
```

## Question to the product owner

```text
Q1. <Question that stands alone, naming the thing it is about>
  (a) <option>: <what it costs>   ← recommended (advisor, or mine when there is none)
  (b) <option>: <what it costs>
  Advisor: <one-line reason>. Mine: <agree, or disagree and why>.   (only with an advisor)
```

## Action approval

```text
<Action in one line: e.g. "Open an issue in example-org/libfoo about the timeout bug">
  Found: <what happened, with the evidence: error, version, a minimal repro>
  Action: <exactly what will be done, and where (repo, channel, account, resource)>
  Seen by: <who: public, the maintainers, a customer>, under <whose account>
  Text: <the draft in full, as it would be posted or sent>
  Undo: <can it be deleted or reverted, and what stays (notifications, copies)>
  If no: <what happens instead, e.g. the workaround stays and the bug is tracked in #57>
```

## Decisions-ahead list

```markdown
# M2: design decisions the tracks will hit, with recommendations (advisor, 2026-03-01)

Inputs read: <issues, decision numbers, spec sections, code>. Not read in full: <...>.
Kept: only what two sessions could answer differently, where the difference would show.

## Track A: <name> (#<issue>)

1. **<Decision>.** Owner's call. Rec: <answer>. *Why:* <one or two lines>. `[reasoned]`
2. **<Decision>.** Advisor's call. Rec: <answer>. *Why:* <...>. `[memory]`: measure first on <venue>.

## Spike S1: <question> (#<issue>)
Candidate: <answer>. Measure: <what, where>. Result: <filled in when measured, with its D-number>.

## Superseded since this list was written
- Item A2: answered by D57 (changed: <how>).
```

# The living documents

Each file has one job. The spec says **what**; the decision log says **why**; lessons say **what
surprised us**; the test plan says **how it's proved**, and the results log **what ran**. A fact
lives in one of them, never two. The test plan and results templates are in the verification
skill.

## SPEC.md

The authoritative description of the product. Code follows it; a behaviour change updates it in
the same commit; a gap found in it is fixed or raised, never worked around.

```markdown
# <Project>: specification

**Status:** <milestone in progress>. Decisions: [docs/decisions.md](docs/decisions.md).

## 1. Concept
<The problem, the idea, who it is for.> Glossary: **<word>**: <meaning>. ...

## 2. Architecture
## 3. ... one section per part or concern settled in the interview ...
## N-3. Code layout
<Directories, what each owns, which track owns it.>
## N-2. Roadmap
<M0, M1, ...: scope and acceptance boxes for each.>
## N-1. Verification
<What proves each feature, and where it runs.>
## N. Open questions
<Each with who answers it.>
```

Cite the decision behind a rule inline: `(D12)`.

## docs/decisions.md

```markdown
# Decision log

Why <project> is built the way it is. SPEC.md says *what*; this file says *why*, so nobody
re-argues a settled choice without knowing its reason.

- Read the relevant entries before proposing to change a decision.
- Big or costly decisions are made with the product owner in numbered question rounds; the
  advisor settles important technical ones. Append the outcome here
  and update SPEC.md in the same commit.
- To reverse a decision, add an entry naming the one it supersedes; the old one stays.

**D1. <Outcome as the title> (the product owner, <date>).** <Context.> *Decision:* <...>.
*The price:* <what it leaves open>.
```

Entry formats for later decisions are in the decision-rounds skill.

## docs/lessons.md

```markdown
# Lessons

What this project taught us: choices that worked and should be kept, and gotchas that cost real
time. Add to this file whenever something surprises you; a gotcha recorded once saves the next
session the same afternoon.

## What worked: keep doing it

## Gotchas
<One bullet each: the symptom, the cause, the fix or the rule. Group by area as it grows.
Seed it with what the interview's spikes ran into.>
```

CLAUDE.md points sessions at lessons for the areas they cover ("read before touching X").

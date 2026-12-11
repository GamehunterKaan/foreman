---
name: start-project
description: Turn a project idea into a spec, a decision log, a lessons file, a test plan and a plan of milestones and tracks, through rounds of questions.
disable-model-invocation: true
argument-hint: "<your project idea, in a sentence or a page>"
---

# Start a project

The idea is in `$ARGUMENTS`. If it's empty, ask for it in one line ("What do you want to build,
and for whom?") and wait.

You interview the user until the design and the plan are settled, then write the project's living
documents. The user decides; you recommend, and you find every fact yourself.

## 1. Look before asking

Check the working folder: empty, or existing code, docs, a git repo, a remote? Read what's there.
Facts you can look up (what the code does, what a library supports, what a platform allows) are
yours to find, with a subagent when the search is wide; never ask the user for them.

## 2. Size it

Judge the project from the idea and the folder, and say which size you're treating it as in the
first round, so the user can correct it:

- **Small:** one session can build it; one track; no team. The interview batches the branches
  that obviously don't apply into one question ("Data, trust and operations don't apply here:
  yes?"), there is no advisor session, no decisions-ahead list and no decision-number blocks.
- **Large:** several tracks or sessions, real security or data stakes, or months of work. Every
  branch gets its own questions, and you suggest an advisor session (decision-rounds skill) for
  the decisions that follow.

## 3. Interview in rounds

Treat the design as a **tree**: each decision opens the decisions that depend on it. Each round
asks the **frontier**, every question whose prerequisites are already answered, numbered, each
with your recommended answer, worded so "yes" accepts it (format: decision-rounds'
[formats.md](../decision-rounds/references/formats.md#question-to-the-product-owner)). Recompute
the frontier after each round; a question that depends on one still open waits. The branches to
cover: [references/branches.md](references/branches.md).

- **An answer that fits no option:** restate your reading of it at the top of the next round, for
  correction.
- **A later finding undercuts a confirmed answer:** reopen it in the next round, with what the
  finding costs.
- **An answer that depends on how something actually behaves** (speed, a platform's quirk, a
  library's limit) is a **spike**: measure it before asking, following
  [references/spikes.md](references/spikes.md). A spike that downloads gigabytes, costs money or
  changes the machine outside the folder needs the user's OK first, or becomes M0's first box.
- **A judgement only the user's senses can make** (how a voice sounds, how a screen looks): show
  them the artefact and ask.

## 4. The plan

Propose it as its own round once the design branches are settled:

- **M0** is the smallest end-to-end thing that proves the idea runs. Each later milestone has a
  scope and checkable acceptance boxes.
- **Tracks** for the first milestone are cut **by directory**, so no two sessions write the same
  files; name the critical path and the landing order. A small project has one track, built by
  the main session itself.
- **Decision numbers:** the interview's decisions are D1–Dn. A large project gives each track a
  block of ten starting at the next round ten above Dn; the main session takes numbers above
  every block.
- **Decisions ahead** (large projects): the decisions the tracks will hit, recommended by the
  advisor (or by you, marked as yours), go to the user as the next rounds. Each answer becomes a
  decision entry; only items still open stay in a list.

## 5. Check, summarise, confirm

Before the summary, check the answers against each other and against the spikes; a contradiction
goes back to the user as one more round. Then give one summary of the design and the plan
("Here is what we'll build: …"). **Done when** every branch is visited, nothing is silently
assumed and the user confirms the summary. Write nothing before that.

## 6. Write the documents

From [references/documents.md](references/documents.md):

- `SPEC.md`: what is built, section by section, with a glossary, the code layout and the roadmap.
- `docs/decisions.md`: one entry per decision the rounds settled, with its reason and price.
- `docs/lessons.md`: seeded with every gotcha the spikes found; empty sections otherwise.
- `docs/test-plan.md` and `docs/test-results.md`, from the verification skill's templates: only
  the venues and cadences that apply, each venue checked by running something on it (and its state
  read before any rule that would change it, such as a snapshot restore); the spikes logged as
  one-off rows with commit `none (interview)`.
- `CLAUDE.md`, including the **Session protocols** block
  ([references/claude-md.md](references/claude-md.md)) filled in with this project's names, and
  the shared notes folder created if one is named.
- `.gitignore` for spike artefacts and local tool folders.

Every decision in the spec traces to a decision entry; every open question sits in the spec's
open-questions section, not in your head.

## 7. Hand over

1. `git init` if there is no repo; commit the documents. Pushing, creating a remote repo and
   creating milestones and issues are outward-facing: ask first. With a remote, create the GitHub
   milestone `M0` and open in it the tracking issue and one issue per track, each with its
   checklist (coordinate-sessions skill).
   Without one, the same checklists go in the notes folder, `M0-track-<x>.md`.
2. Tell the user what was written, the first milestone's tracks and how to start them: one
   session per track with coordinate-sessions' brief, or, for a small project, carry on here.

From here on, the documents stay current through the other skills: decision-rounds appends to
the log and updates the spec in the same commit; any session that hits a surprise adds it to
lessons; every feature lands with its test-plan rows.

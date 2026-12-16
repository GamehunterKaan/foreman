# foreman

Skills for running one software project with many Claude Code sessions at once: a **main
session** that coordinates, **track sessions** that build in parallel, an **advisor session**
that settles technical questions, and a **product owner** (you) who decides the big or costly
calls.

They grew out of a multi-milestone project with a dozen sessions and over 600 recorded decisions:
the habits that kept the sessions from stepping on each other, stopping to wait on the owner,
or burning usage.

You type four of them:

| Command | What it does |
|---|---|
| `/start-project <idea>` | Interviews you about the idea in rounds of questions, each with a recommended answer, until the design is settled; then writes `SPEC.md`, `docs/decisions.md`, `docs/lessons.md`, the test plan and results log, and `CLAUDE.md`, and splits the work into milestones and tracks. |
| `/adopt-project [context]` | For an existing project with no docs: reads the code and writes `SPEC.md` (what the code does today), `docs/decisions.md`, `docs/lessons.md`, the test plan and results log, and the Session protocols in `CLAUDE.md`, merged into any existing one. Changes no code; asks one round about what the code can't show. |
| `/plan-change <feature or change>` | Interviews you about a new feature, improvement or change the same way, sending technical questions to the advisor session (and starting it if none is running); then amends the spec, decision log and test plan (or, in a project without them, records the change in a plan file under `docs/plans/`), splits the work into tracks and milestones where it needs them, and opens the issues. |
| `/goodnight [what's allowed]` | Settles tonight's foreseeable decisions before you leave, keeps the sessions working and relaying overnight, winds them down, writes a morning brief and, if you allowed it, shuts the machine down. |

Claude reaches for the other five on its own when the situation matches:

| Skill | Reach for it when |
|---|---|
| `decision-rounds` | A design question comes up; before a milestone (the decisions-ahead list); an answer that needs measuring (a spike); you're away and work would stop on a decision; recording a decision; collecting provisional decisions into a review. |
| `coordinate-sessions` | Planning a milestone, cutting work into tracks, briefing a track, clearing, compacting, renaming or archiving sessions, relaying between sessions, landing order, closing a milestone. |
| `verification` | A feature lands and needs its tests; choosing where and how often a test runs; recording a lab, cloud, hardware or long run; before a release or a milestone's close. |
| `hands-on-checks` | A check needs your hands: real hardware, passwords and sign-ins, approval prompts. You type every secret; Claude prepares, guides and records. |
| `session-hygiene` | Pushing; before compacting or ending a session; leaving sessions running overnight; winding down and shutting down; scarce usage or a loaded machine. |

## Install

As a plugin:

```text
/plugin marketplace add GamehunterKaan/foreman
/plugin install foreman@foreman
```

Or copy the folders under `skills/` into `~/.claude/skills/` (every project) or a project's
`.claude/skills/` (one project).

## Set up a project

A new project: run `/start-project` with your idea. An existing project with no docs: run
`/adopt-project`; it documents the code as it is. New work on either later: `/plan-change`.

To set up an existing project by hand instead, paste the **Session protocols** block from
[skills/start-project/references/claude-md.md](skills/start-project/references/claude-md.md)
into its `CLAUDE.md` (shared) or `CLAUDE.local.md` (your machine only) and fill in the names: the
decision log, the spec, the lessons file, the advisor session, the shared notes folder, the gate
and push commands. The skills read those names; anything left out falls back to a default.

What the skills assume:

- **Three living documents:** a spec the code follows (`SPEC.md`), a log of numbered decisions
  (`docs/decisions.md`) and a lessons file of gotchas already paid for (`docs/lessons.md`).
- **A shared notes folder outside git**, for resume notes and the advisor's longer answers.
- **A local gate** (a script that runs format, lint, tests and builds) and a **push script** that
  takes a lock, rebases and pushes, so parallel sessions don't race.
- **Cross-session messaging** (the Claude desktop app's sessions, or any setup where sessions can
  message each other). Without it, you relay by hand and the protocols still hold.

## The ideas in one screen

- **Decide before building.** Before a milestone, the advisor lists the decisions the tracks will
  hit, each with a recommendation and where it came from; what depends on real behaviour is
  measured in a spike first.
- **You see only the big calls.** Sessions decide small questions themselves; a stronger-model
  advisor session settles the important technical ones; decisions that are big or cost money
  come to you as a numbered round with the advisor's recommendation marked.
- **Never stop for a decision.** While you're away, sessions apply the advisor's answer to your
  calls as a *provisional* entry and keep going; you review them in a batch.
- **Cut by directory.** Tracks own files, never share them; each gets a block of ten decision
  numbers so entries never collide.
- **Notes outlive sessions.** Every session writes resume notes before it compacts or stops, and
  the night ends with a brief of what waits on you.
- **Every feature lands with its test rows**, and every run outside the push gate is logged, so a
  skipped run is visible.
- **One gate per push, no polling, short messages.** Usage and machine time are the scarce
  resources.

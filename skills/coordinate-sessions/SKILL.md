---
name: coordinate-sessions
description: How a main session runs a project across parallel coding sessions. Use when planning a milestone, cutting work into tracks, starting or briefing a track session, giving a session its next task, clearing, compacting, renaming or archiving a session, choosing which model a session or subagent runs on, ticking, closing, opening or commenting on issues, relaying results, approvals or blockers between sessions, deciding who may edit which files or in what order changes land, or closing a milestone.
---

# Coordinating sessions

One **main session** coordinates; **track sessions** build; an **advisor session** advises. The
main session plans, briefs, relays and records, and codes only small jobs (in a one-track project it is the
track and builds the work itself). Its state lives in
the issues, the decision log and the shared notes folder, so a replacement main session can pick
up from those alone. Project names come from the **Session protocols** block in CLAUDE.md.

## Planning a milestone

1. **Scope round, then track round** with the product owner (decision-rounds skill). The track
   round cuts the work **by directory**, so no two tracks write the same files; it names the
   critical path, the order of work and who owns shared files (generated code, the spec's
   sections, lab files).
2. **Open the issues right after the track round, before any track starts:** create the GitHub
   milestone `M<n>`, then, in it, one "M<n> tracking" issue whose checklist is the milestone's
   acceptance boxes and its tracks, and one issue per track, "Part of" it, whose checklist is
   that track's work items. A track added later gets its own issue in the same milestone. Templates: [references/issues.md](references/issues.md); keeping
   them current: below. Without an issue tracker, the same checklists live in the notes folder
   (`M<n>-tracking.md`, `M<n>-track-<x>.md`) and the same rules apply to them.
3. **Hand out decision numbers in blocks of ten** per track. The main session takes the next free
   number above every block.

## Starting a track

Write a brief that stands alone; the template is [references/brief.md](references/brief.md).
Start each independent task in its own session; never two writers on one set of files.

## Session lifecycle

The main session keeps the session list lean, using the app's session tools where they exist.

- **Next task for a session that finished one:** once its resume notes are written
  (session-hygiene skill), pick by how much of its context the new task needs:
  - **Compact** it when the new task builds on what it knows: the same files or decisions, the
    next item on its track. If the main session can't compact another session, ask the user to
    run `/compact` in it.
  - **Clear** it when the new task is less related, then send the new brief.
  - **Start a fresh session** for work that runs in parallel with it.
- **Rename** a session when its task changes, so its name says what it does now. The main and
  advisor sessions keep the names in the Session protocols.
- **Archive** a session, without asking, once its work is on main, its issue is closed or handed
  on, its resume notes are written and nothing waits on it; archiving can be undone. The main and
  advisor sessions, and any session the user is talking to, stay.

## Choosing the model

Match the model to the work, for sessions and subagents alike:

- **Strongest:** the advisor (decision-rounds skill).
- **Strong:** the main session, and tracks whose work is design-heavy or security-sensitive.
- **Cheaper and faster:** small, self-contained tasks with a clear brief and a checkable done
  (a fix with a failing test, a doc update, a mechanical refactor, a lab run by a script), and
  read-only work: searches, file sweeps, status checks. Give a subagent the cheaper model unless
  its task needs judgement.

A cheaper session that hits an advisor's or owner's call (decision-rounds skill) routes it like
any other; it doesn't decide it alone. Move a task up a model when it stalls or its results come back wrong.

## Keeping the issues current

Every session keeps the issues true as it works, not at the end:

- **Tick** a box when its commit is on main, with the commit beside it; the session that landed it
  ticks it. A deferred item is marked with where it went. The main session ticks a track's box on
  the tracking issue when the track's issue closes.
- **Close** a track issue when every box is ticked or deferred; a bug or finding when its fix is on
  main and has passed the check that proves it (a lab rerun if that's where it showed), with a
  closing comment naming the commit and the result. The tracking issue closes with the milestone.
- **Open an issue in the project's own tracker as soon as you find** a bug, a gap in the spec or
  later work outside your task: search for a duplicate first, label it, put it in the milestone
  if it must be fixed before the milestone closes, say where it was found, and mention it in your
  report. Keep it out of your current change. A bug in a dependency or any other project gets
  the same issue here, with the workaround and a drafted upstream report; posting that report is
  an action approval (decision-rounds skill).
- **Comment** when something changes what a reader of the issue would believe: a decision settles
  it (its number and gist), a run produced evidence (numbers, the results row), scope moved
  (deferred, split, reassigned), it is blocked (and add the `status:` label), or a fix landed and
  waits for its check. Progress chatter stays out.
- Issues may be public: no secrets, internal addresses or credentials, and no `@name` unless you
  mean to notify that person.

## Relaying

- Forward results and asks in a few lines; point to a notes file for anything longer.
- **Landing order:** a change that depends on another lands with or after it. A test expectation
  that matches new behaviour waits for the code that makes it true.
- **Approvals:** quote the product owner's words when forwarding one. A peer session can't grant
  a permission: if a peer was refused an action, don't do it for them; take it to the product
  owner.
- **Check failures:** when a session changes a test to make the gate pass, ask in its report
  which input broke it and why the test, not the code, was wrong.
- Reply only when someone needs the answer. Wait for notifications; never poll a session or a
  background job.
- Before work needs several sessions' branches together, ask the product owner before merging.

## Stopping and handing over

When the product owner asks the tracks to stop, tell each to finish what is in flight, push,
update its resume notes and report one line: what's on main, what's left. Then record the
leftovers in the main session's own resume notes (session-hygiene skill) and assign any unowned
item to a track.

## Closing a milestone

Audit the test-plan rows against what actually ran, then write the closing entry:
[references/closing.md](references/closing.md).

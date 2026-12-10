---
name: session-hygiene
description: Habits that keep many long-running sessions in one repo safe and cheap. Use before a push, before compacting, clearing or ending a session, when the user leaves sessions to run unattended or overnight, when winding sessions down or shutting the machine down, or when usage or machine load is scarce.
---

# Session hygiene

Many sessions share one repo, one machine and one usage budget. Project names (gate, push script,
notes folder, parallelism limit) come from the **Session protocols** block in CLAUDE.md.

## Pushing

- **Commit first, then push with the push script**: it takes the shared push lock, rebases on the
  remote main and pushes; it removes only a lock it took or one whose process is gone.
- **The gate runs once per push**, inside the push hook on the rebased tree. Don't run it yourself
  right before pushing. While working, test only the packages you touched.
- **Docs-only changes run no tests and no gate.** Anything else (code, scripts, build files,
  test data, lab files) is code.
- **The user's uncommitted edits stay theirs:** stash them around the push and pop them after
  (`git stash -q && <push>; git stash pop -q`). Check `git show --stat` for accidental
  whole-file rewrites (line endings).
- Small commits, batched into one push where you can.

## Resume notes

Before compacting, clearing, handing over or stopping, write `<session>-resume.md` in the shared
notes folder: state, what's on main, local commits not pushed, what's next, open questions,
decision numbers used. Template: [references/resume-notes.md](references/resume-notes.md).
Notes hold no secrets, keys or private URLs.

## Usage

- **Find code with the code index first** (if the repo has one), then read only the lines you
  need. Keep tool output short: tail, head, counts, quiet flags; long logs go to a file you grep.
- **Short messages, caveman style:** facts, commits, what's next. Cross-session messages carry the
  result and the ask, under ten lines; anything longer goes to a notes file.
- Reply only when someone needs the answer. Wait for notifications instead of polling.
- Re-read nothing you just wrote or edited; repeat no command to see the same output.

## Machine load

When the machine is also the user's desktop: limited build parallelism, one gate at a time per
session, lab VMs powered off as soon as your rows on them are done, and long runs (soaks) only
when the main session says the machine is free. Never touch a VM or process another session's
run is using.

## Unattended and overnight

When the user leaves sessions running: [references/unattended.md](references/unattended.md),
including the wind-down and shutdown checklist.

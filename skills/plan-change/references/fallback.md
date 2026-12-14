# Fallback: a project without the documents

Each piece the project lacks falls back on its own; a piece it has is followed as usual.

| Missing | Fallback |
|---|---|
| Session protocols block | A document found at a default name (the brackets in [claude-md.md](../../start-project/references/claude-md.md)) is used. The tracker is read from the remote: GitHub for a GitHub remote, otherwise none. Commits stay local until the user says to push. |
| Spec, decision log, lessons or test plan | Its part of the change goes in the plan file. |
| Tracker | The plan file's **Work** list is the checklist; tracks tick it there. |
| Advisor session in the protocols | Started as usual; its name goes in the plan file. |

With a GitHub remote but no Session protocols block, opening the issues and milestone is an
action approval (decision-rounds skill), asked once at hand-over; the plan file stays the record
either way.

## The plan file

One per change, `docs/plans/<yyyy-mm-dd>-<slug>.md`, committed with the change's first commit.
Decisions are numbered `P1`, `P2`, … within the file, so they never collide with a decision log's
`D` numbers.

```markdown
# <Change>: plan (<date>)

This project has no living documents yet; this file is the change's record until
`/adopt-project` folds it in.

## What changes
<Behaviour before and after; non-goals; the code it touches.>

## Decisions
**P1. <Outcome as the title> (<who>, <date>).** <Context.> *Decision:* <...>. *The price:* <...>.

## Proof
| Test | Proves | Venue |
|---|---|---|

## Work
- [ ] <work item> (track A: <directories>)

Advisor: <session name, the built-in tool, or none>. Tracks: <names and the directories each owns>.
```

At hand-over, tell the user in one line that `/adopt-project` turns this into the project's
documents and folds the plan files in.

---
name: plan-change
description: Plan a new feature, improvement or change to an existing project through rounds of questions, then fit it into the spec, the decision log and the milestones and tracks.
disable-model-invocation: true
argument-hint: "<the feature, improvement or change, in a sentence or a page>"
---

# Plan a change

The change is in `$ARGUMENTS`. If it's empty, ask for it in one line ("What do you want to add or
change, and why?") and wait.

You interview the user until the change and its plan are settled, then amend the project's living
documents and open its issues. The user decides the big or costly calls, the advisor settles the
technical ones, and you find every fact yourself. This session plans; tracks build.

## 1. Look before asking

Read the **Session protocols** block in CLAUDE.md, then the spec, the decision log, lessons, the
test plan, the open milestones and issues, the running tracks and the directories they own, and
the code the change touches (a subagent when the search is wide). Note every decision the change
would amend. Never ask the user a fact you can look up.

Whatever the project lacks (the Session protocols block, a living document, a tracker) falls back
on its own to a plan file for this change: [references/fallback.md](references/fallback.md). Say
in the first round which pieces fall back.

## 2. Size it

Take the smallest size that holds, and say which in the first round so the user can correct it:

- **One session's work:** one directory or a few files, no other track writing them, no new
  milestone needed. One issue with a checklist, in the open milestone; this session or one track
  builds it.
- **Tracks:** it spans directories that different sessions should own, or it is too long for one
  session. Tracks inside the open milestone or the next one.
- **Milestones:** it needs more than one milestone's worth of checkable acceptance boxes, or
  part of it must ship and be proved before the rest. Its own milestones, `M<n+1>` onwards.

## 3. Interview in rounds

Use the interview rules in
[start-project/references/interview.md](../start-project/references/interview.md). Ask only the
branches of
[start-project/references/branches.md](../start-project/references/branches.md) the change
touches; leave the rest unasked. Always cover:

- **What changes and what doesn't:** the behaviour before and after, and the non-goals.
- **Decisions it amends:** name each by number; amending one the owner made is the owner's call.
- **Compatibility:** existing users, stored data, public interfaces and config; the migration and
  how it is undone.
- **Proof:** the test-plan rows and acceptance scenarios that will show it works.

Route each question by decision-rounds' "Whose call is it?": scope, behaviour users would notice
and anything with costs go to the user in the rounds; technical questions go to the advisor and
are recorded as decided; the rest you settle and state in one line.

**The advisor.** At the first advisor's call with no advisor running, start the advisor session
with [decision-rounds/references/advisor-brief.md](../decision-rounds/references/advisor-brief.md)
on the strongest model available, record its name in the Session protocols block (in the plan
file when there is none), and tell the user in one line. Without cross-session messaging, use
decision-rounds' fallbacks. Its recommendations become the recommended answers for the user's questions that
have a technical side.

## 4. The plan

Propose it as its own round, against what already exists (coordinate-sessions,
"Planning a milestone"):

- **Where it goes:** joining the open milestone changes that milestone's scope and its tracking
  issue's acceptance boxes, so it is the user's call; a new milestone takes the next free `M<n>`.
- **Tracks** are cut **by directory** around the directories running tracks already own; name the
  critical path and the landing order against the work already in flight.
- **Decision numbers:** this session takes the next free number above every block; each new track
  gets a block of ten above that.
- **Decisions ahead** for tracks: ask the advisor for the list; only the owner's calls on it go
  to the user, as the next rounds.

## 5. Check, summarise, confirm

Check the answers against each other, the spikes and the existing decisions; a contradiction goes
back to the user as one more round. Then give one summary of the change and the plan ("Here is
what changes: …"). **Done when** every touched branch is visited, every amended decision is named,
nothing is silently assumed and the user confirms the summary. Write nothing before that.

## 6. Amend the documents

In one commit (a document the project lacks: its part goes in the plan file instead):

- **Spec:** the sections the change touches, its glossary and roadmap.
- **Decision log:** one entry per decision settled, in decision-rounds' formats; a changed
  decision gets an amendment entry naming the one it changes.
- **Lessons:** every gotcha the spikes found.
- **Test plan:** the new rows (verification skill); spikes as one-off rows in the results log.
- **Status paragraph** in CLAUDE.md or the README, when the milestones change.

## 7. Hand over

1. With a Session protocols block: push with its push command and open the issues in the
   project's own tracker (coordinate-sessions' templates): a new GitHub milestone and its
   tracking issue when the change has one; one issue per track, or one issue for one session's
   work; the open milestone's tracking issue updated when the change joins it. Without a tracker,
   the same checklists go in the notes folder. Without a protocols block: the fallback's rules.
2. Tell the user what changed in the documents, the issues opened, and how to start the work: one
   session per track with coordinate-sessions' brief, or, for one session's work, carry on here.

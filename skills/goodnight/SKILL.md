---
name: goodnight
description: Hand the project to the sessions for the night: settle what they'll need, keep them working, wind them down and optionally shut the machine down.
disable-model-invocation: true
argument-hint: "[what's allowed tonight, e.g. 'you may shut the PC down when done']"
---

# Goodnight

The user is leaving the sessions to run on their own. This session is the main session for the
night. Anything the user adds in `$ARGUMENTS` is a standing permission for tonight only.

## 1. Before the user goes

Ask everything in **one message**, then let them go:

1. **Decisions:** collect the owner's calls the working sessions will foreseeably hit tonight
   and put them as one numbered round, advisor's recommendation first (decision-rounds skill).
   The advisor settles the technical ones; an owner's call not foreseen is decided provisionally.
2. **Permissions for tonight**, unless `$ARGUMENTS` already says: may the machine be shut down
   when everything is done? Which lab or cloud jobs may run without asking?
3. Anything they want ready by morning.

If they're already gone (they said they're going to sleep, or `$ARGUMENTS` reads as a
goodbye, such as "you may shut down when done"), skip the round: every new owner's call becomes a
provisional decision for the morning, and the permissions are what `$ARGUMENTS` and the standing
ones say.

## 2. Through the night

Follow the unattended rules in
[session-hygiene/references/unattended.md](../session-hygiene/references/unattended.md):

- With no other sessions (a one-track project), this session does the night's work itself under
  the same rules.
- Tell each working session, in a few lines: the user is away; owner's calls go to the advisor
  and are recorded as provisional; stop only for irreversible or outward-facing actions, and
  write each one's approval ask in full for the morning;
  report "<name> done for tonight" when its work is pushed, its VMs are off and its resume notes
  are written.
- Relay results as they land, so no session sits idle waiting on another; start follow-up work
  the plan already covers.
- Wait for notifications; never poll.

## 3. Wind down

When every session has reported done, run the wind-down checklist in the same file, item by item.
A check that fails is fixed or left and noted; never forced. A process a peer was refused
permission to stop is left to finish.

## 4. Morning brief, then shutdown

Write the main session's resume notes with a **For the morning** section:

- What landed (commits, decisions), one line each.
- **Waiting on you:** every provisional decision (owner's calls only) and every finding that
  needs the owner, for the review round, each with
  enough detail to answer it cold: the mechanism, the numbers, the options and the recommendation.
  This repeats the decision log on purpose: the brief is the one place a fact is written twice.
- **Actions waiting for your OK:** each held action as its own ask, outside the review round, in
  the action-approval format (decision-rounds skill).
- What runs next, and what is blocked on what.

Then, only if the user allowed it in their own words, shut the machine down with a delay and a
reason (`shutdown /s /t 60 /c "Overnight work done"`; `shutdown -h +1` on Linux). Otherwise end
with the brief.

When the user returns, lead with **Waiting on you** from the brief.

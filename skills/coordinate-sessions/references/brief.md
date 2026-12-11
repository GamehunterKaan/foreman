# Track brief

A brief is the only context a new session has. It names files and decisions instead of retelling
them, and says what done looks like.

```markdown
**Track <letter>: <title> (#<track issue>, part of #<tracking issue>)**

Goal: <one or two sentences: the outcome, not the steps>.

Read first: <spec sections>, <decision numbers>, <notes files>.

Decided already (don't reopen): <decision numbers with a one-line gist each>.

You own: <directories and files>. Others own: <neighbouring files you must not edit>; ask the
main session if you need a change there.

Decision numbers: D<n>–D<n+9>. New questions: decide small ones yourself; take important
technical ones to the advisor and build its answer; big or costly ones go to the main session for
the product owner's round, and you carry on with what doesn't depend on them (decision-rounds
skill, "Whose call is it?").

Landing order: <what must land before what>.

Checks: test only the packages you touch while working; the gate runs once per push through the
push script. <Build parallelism limit.>

Notes: <shared notes folder>. Write <track>-resume.md before you stop or compact.

Issues: tick your track issue's boxes as commits land, comment when a decision or result changes
an item, and open an issue in this project's tracker for anything you find outside your task.
Posting in another project's repo (a dependency bug) is a separate ask to the product owner, with
the draft (decision-rounds skill, "Action approvals").

Done means: <tests that pass, rows in the test plan, boxes in the track issue, what is on main>.
Report to the main session in one line when done, blocked, or stopping.
```

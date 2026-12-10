# docs/test-results.md template

```markdown
# Test results

One row per daily, weekly or one-off run from [test-plan.md](test-plan.md), newest first. The
before-push gate is not recorded here: the pre-push hook enforces it. Rows are never edited
afterwards; a fix gets the row of the run that checks it.

| Date | Commit | Run | Venue | Result | Notes |
|---|---|---|---|---|---|
| 2026-03-04 | <build commit> (main <commit>) | **<what ran>** (<command>, <decision or issue>) | LAB | 18 of 20 pass; 2 fail: <which> | <cause, issue filed, what reruns it> |
```

- **Result** gives counts, not adjectives: "111 of 111 caught; median 1.9 s; slowest 7.0 s".
- **Notes** name the cause of every failure and where it went (an issue, a decision, a rerun).
- A run that couldn't happen gets a row too, saying why.

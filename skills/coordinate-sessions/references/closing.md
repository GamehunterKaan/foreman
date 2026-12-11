# Closing a milestone

1. **Audit the test plan.** For every row the milestone added, find where it ran (CI, a lab, a
   cloud run, real hardware) and its result. A row with no run is either run now or moved to a
   later milestone by an entry that says so.
2. **Check every box** in the tracking issue against what's on main, not against reports.
3. **Write the closing entry** and close the issues:

```markdown
**D84. M2 is done (2026-03-20).** Every acceptance box in #31 holds. *What M2 covered:* <features,
issue numbers>. *Where it was checked:* <each environment and the scenarios run there>. *Reviews:*
<what was reviewed and how findings ended>. *Left out, with where it went:* <item → issue or
milestone>.
```

4. **Close the GitHub milestone** once no open issue is left in it: move each leftover to a later
   milestone first, as the closing entry says. Closing the issues doesn't close it:
   `gh api -X PATCH repos/{owner}/{repo}/milestones/<number> -f state=closed`.
5. Update the project's status paragraph (in CLAUDE.md or the README) in the same commit.

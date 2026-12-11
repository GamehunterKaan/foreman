# Milestone and track issues

Both issue types go in the GitHub milestone titled `M<n>` (`gh issue create --milestone M2`;
`gh issue edit` moves one). `gh` has no milestone command: create it with
`gh api repos/{owner}/{repo}/milestones -f title=M2 -f description="<name>. Tracking: #40"`.

Labels: one `type:`, one or more `area:`, and a `status:` when it waits on something.

## Tracking issue

```markdown
Title: M2 tracking: <milestone name>

Scope: D61 (scope round), D62 (track round). Spec: §<sections>. Test plan: "### M2".

## Acceptance
- [ ] <checkable outcome, with where it is proved: a test-plan row or a scenario>
- [ ] <...>

## Tracks
- [ ] A: <name> (#41)
- [ ] B: <name> (#42)

## Closing
- [ ] Test-plan rows audited against the results log
- [ ] Review of privileged code: findings fixed or decided
- [ ] Closing entry in the decision log
```

## Track issue

```markdown
Title: M2 track A: <name>

Part of #40. Owns: <directories>. Decision numbers: D70–D79. Brief: <link or notes file>.

- [ ] <work item: one checkable change, with its decision or spec section>
- [ ] <work item> (deferred to #55, D74)
- [ ] Test-plan rows added and passing where they must
- [ ] Spec and decision log up to date
```

Ticking, closing and commenting: the coordinate-sessions skill, "Keeping the issues current".

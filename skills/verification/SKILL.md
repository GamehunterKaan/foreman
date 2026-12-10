---
name: verification
description: How a project proves its features and keeps the record. Use when a feature lands and needs its tests, when choosing where or how often a test runs, when recording a lab, cloud, hardware or long run, when writing an acceptance scenario, before a release or a milestone's close, or when a run's result is in doubt.
---

# Verification

Two documents carry it: the **test plan** says which tests a feature needs, where and how often;
the **test results** log says what actually ran. A feature is done when its rows exist and pass
where they must. Templates: [references/test-plan.md](references/test-plan.md) and
[references/test-results.md](references/test-results.md).

## A feature lands

Add its rows to the test plan **in the same commit**: the test, what it proves (the spec section
or decision it checks) and the venue where it **must** pass (in bold), with any others as
optional confirmations. A row names something checkable: a test name, a scenario, a command.

## Where a test runs

Pick the cheapest venue that can tell pass from fail:

- **Local** first: anything one process can prove (unit, protocol, fuzz, in-process end to end,
  cross-builds).
- **A lab** (VMs, a real switch) for what depends on who is on the same network segment, admin
  rights, or a real OS image. Restore the VM to a clean snapshot before and after.
- **The cloud** for scale, many OS images and the internet. Create, run, collect, destroy; every
  stack is destroyed after use.
- **Real hardware** for radio, laptops, sleep and anything a VM fakes. Keep it to a checklist
  with the user at the keyboard (hands-on-checks skill).

## How often

- **Before every push:** the gate script (format, lint, vulnerability scan, tests, a short fuzz
  smoke per target, builds for every target). It is enforced by a hook, so it isn't logged.
- **Daily, weekly, when a multi-machine feature lands, before a release:** each cadence names who
  starts it, since without CI nothing runs by itself. Every such run gets a row in the results
  log, so a skipped run is visible.

## Scenarios and long runs

- **An acceptance scenario ends in pass or fail**, checked through the product's API (events,
  hits, blocks), never "look at the dashboard". Each one can reset what it changed.
- **A soak** runs the product under load for hours (12 h, 24 h) and records resources, errors and
  whether the protections held throughout. It runs only when the machine is free.
- **A result in doubt is rerun on the same build**, and the row says which build.

## Per milestone

- Close only after auditing every row the milestone added against the results log
  (coordinate-sessions skill).
- **Security review** of the code that runs privileged or decides trust: findings are fixed or
  decided (a decision entry), never left open silently.

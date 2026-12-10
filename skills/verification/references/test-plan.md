# docs/test-plan.md template

```markdown
# Test plan

Every test <project> needs, when it runs, and where. SPEC.md says *how* things are verified; this
file says *which tests at which step*. Add a row whenever a feature lands, in the same commit.

## Where tests run

List only the venues this project uses, each checked by running something on it.

| Venue | What it is | Use it for | It can't do |
|---|---|---|---|
| **LOCAL** | <the dev machine> | <one-process tests> | <what it can't prove> |
| **LAB** | <VMs, snapshots, network> | <segment-level truth, admin rights> | <scale> |
| **CLOUD** | <created and destroyed per run> | <scale, OS images, internet> | <layer-2 tricks> |
| **HW** | <real devices> | <radio, laptops, sleep> | automation; keep it to a checklist |

Rules of thumb: <one line per kind of dependency, naming its venue>. Everything else runs
**LOCAL** first; the others only confirm.

## When tests run

| Cadence | Who starts it | What runs | Venue | Time / cost |
|---|---|---|---|---|
| **Before every push** | the pre-push hook, if there is a gate | <the gate> | LOCAL | <minutes> |
| **Daily, while code changes** | <who> | <...> | <...> | <...> |
| **Weekly** | <who> | <long fuzzing, lab suites> | <...> | <...> |
| **Before a release** | <who> | <everything, plus the hardware checklist> | <...> | <...> |

Record each run other than the push gate in [test-results.md](test-results.md).

## Tests per milestone

Venue in bold is where the test *must* pass; others are optional confirmations.

### M0: <name>

| Test | Proves | Venue |
|---|---|---|
| <test or scenario name: what it does> | <SPEC §, D-number> | **LOCAL**; LAB weekly |
```

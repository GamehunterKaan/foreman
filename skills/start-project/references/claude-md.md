# CLAUDE.md template

start-project and adopt-project write this into the project's `CLAUDE.md`, filled in. An existing
project can paste just the **Session protocols** block; the other skills read the names from it,
and a line left out falls back to the default in brackets.

```markdown
# <Project>

<Two or three sentences: what it is and for whom.>

**Status:** <milestone and date>. Update this paragraph when the status changes.

## Read first

- **[SPEC.md](SPEC.md)**: the authoritative spec. Read the sections your task touches before
  writing code.
- **[docs/decisions.md](docs/decisions.md)**: why each decision was made. Read the relevant
  entries before proposing to change one.
- **[docs/lessons.md](docs/lessons.md)**: gotchas already paid for. Read before touching <areas>.
- **[docs/test-plan.md](docs/test-plan.md)**: which tests each feature needs, how often and where.
  Read before testing a feature, and add its rows in the same commit.

## Vocabulary

Use the SPEC glossary's words in code, UI, docs and logs: <the main words>.

## Build and check

<The gate command and what it runs; tool versions; how to run one package's tests.>

## How we work

- Decide small questions yourself; important technical ones go to the advisor, whose answer
  settles them; only big or costly decisions go to the product owner, as a numbered question
  round with a recommended answer (decision-rounds skill). Record the outcome in docs/decisions.md and SPEC.md in the
  same commit.
- SPEC.md tracks behaviour: a behaviour change updates it in the same commit; a gap found in it is
  fixed or raised.
- A surprise that cost time goes into docs/lessons.md the same day.
- Small commits, pushed as work progresses with the push script (once there is a remote).
- Self-contained or later work becomes an issue in this project's tracker.
- An outward-facing action not covered by the standing approvals (an issue or comment in a
  dependency's repo, anything sent outside) is asked on its own, never in a round, with the
  finding, the draft and who will see it (decision-rounds skill, "Action approvals").

## Session protocols

- **Product owner:** the user. Big or costly decisions are theirs; the advisor settles important
  technical ones; settled points and coordination are the main session's.
- **Decision log:** `docs/decisions.md`, entries `**D<n>. Title (who, date).**` [docs/decisions.md]
- **Spec:** `SPEC.md`. [SPEC.md]
- **Lessons:** `docs/lessons.md`. [docs/lessons.md]
- **Test plan and results:** `docs/test-plan.md`, `docs/test-results.md`. [same]
- **Advisor session:** "Advisor" (the strongest model available; reads and advises only). [none: the built-in advisor tool if enabled, else your own recommendation, marked as yours]
- **Main session:** "Main Session". [the session the user names as main]
- **Shared notes folder:** `../<project>-notes/` (outside git). [none]
- **Gate:** `<command>` must pass before a push that changes more than docs. [none]
- **Push:** `<command>` (takes the shared push lock, rebases, pushes). [git pull --rebase && git push; with no remote yet, commits stay local]
- **Build parallelism on a shared machine:** `<limit>`. [unlimited]
- **Issues:** labels `type:`, `area:`, `status:`; each milestone is a GitHub milestone titled `M<n>`. [no tracker: checklists in the notes folder, `M<n>-tracking.md` and `M<n>-track-<x>.md`]
- **Standing approvals:** <what sessions may do without asking, e.g. "cloud test stacks, destroyed after use">. [none]
- **Never touch:** <machines, cloud resources or files no session may change>.
```

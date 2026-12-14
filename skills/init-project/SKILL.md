---
name: init-project
description: Write the living documents (spec, decision log, lessons, test plan, Session protocols) for an existing project that has none, from its code, without changing the code.
disable-model-invocation: true
argument-hint: "[anything the code won't tell: who it's for, what to leave out]"
---

# Initialize a project's documents

You document an existing project as it is today, so the other foreman skills can work in it.
You change **documents only**: no source, config, scripts, CI or `.gitignore`; no spikes, no
issues, no milestones. Anything the user adds in `$ARGUMENTS` is context for the spec.

An empty folder or a bare idea is `/start-project`'s job: say so and stop.

## 1. Read the project

Read the README, any existing CLAUDE.md and docs, the directory layout, the build files and
scripts, the tests, CI, the git log and the remote. A subagent sweeps a large codebase. Note:

- what the project does and for whom, its parts and how they talk, its public interfaces;
- the directories and what each owns;
- every test command and CI job, and where each runs;
- documents that already do a living document's job under another name (an architecture doc, an
  ADR folder, a test checklist), and any plan files `/plan-change` left in `docs/plans/`;
- the remote and its tracker, and the gate and push commands the scripts already provide.

A project that already has a Session protocols block and its documents is set up: say what is
there and stop.

## 2. One round

Ask, in one numbered round with a recommended answer each (format: decision-rounds'
[formats.md](../decision-rounds/references/formats.md#question-to-the-product-owner)), only what
the repo can't show: the shared notes folder, whether an advisor session is used, standing
approvals, what no session may touch, and anything about the product's purpose the code leaves
unclear. Behaviour that looks accidental is not a question: it goes to the spec's open questions.

## 3. Summarise and confirm

Give one summary: the documents you'll create, the ones you'll reuse in place, and the Session
protocols lines you derived. Write nothing before the user confirms.

## 4. Write the documents

Templates: [start-project/references/documents.md](../start-project/references/documents.md),
[start-project/references/claude-md.md](../start-project/references/claude-md.md) and the
verification skill's test-plan and results templates. Create only what is missing; never
overwrite.

- **SPEC.md** describes what the code does **today**. Mark what you inferred rather than read
  `(inferred)`; put unknowns in open questions. **Code layout** lists every top-level directory.
  **Roadmap**: no milestone is open; the first `/plan-change` opens `M1`.
- **docs/decisions.md** starts with one entry: **D1. Documents adopted, describing the code at
  `<commit>`** (the product owner, <date>), plus one entry per round answer. Invent no reasons for
  past choices; a choice whose reason is unknown is stated in the spec without a decision.
- **Plan files** in `docs/plans/`: fold each one's decisions into the log as new entries (naming
  the plan file they came from) and its behaviour into the spec. Delete a plan file whose Work list
  is all ticked; one with work still open keeps only its Work list, pointing at the new entries.
- **docs/lessons.md**: gotchas the README, comments or commit messages already record; empty
  sections otherwise.
- **docs/test-plan.md** and **docs/test-results.md**: every test command and CI job found, each
  with its venue, marked "not yet run under this plan". Run nothing.
- **CLAUDE.md**: merge into an existing one (built-in `/init` may have written it): add the
  sections that are missing and the **Session protocols** block, keep everything else. Each
  protocols line points at the project's real names: an existing document used in place, the
  tracker from the remote, the gate and push commands from the scripts, and the default in
  brackets where nothing fits.

**Done when** the files you changed (`git status --short`, against what was there before you
started) are only `CLAUDE.md`, `SPEC.md` and files under `docs/`, every top-level directory is
in the code layout and every test command found is in the test plan.

## 5. Hand over

Commit the documents. Pushing waits for the user's OK. Tell the user what was written, what was
reused in place, the open questions in the spec, and that new work now starts with
`/plan-change`.

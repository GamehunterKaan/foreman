# Branches of the design tree

Visit every branch. A branch that doesn't apply is confirmed with the user (a small project
batches them into one question) and recorded as a decision too. Go deeper where an answer opens
new questions.

1. **Problem and people.** Who has the problem, how they cope today, what "solved" looks like for
   them. Who pays, who installs, who operates.
2. **Scope.** The first release in one sentence. What is explicitly out (non-goals), and what is
   later rather than never.
3. **Vocabulary.** The nouns of the domain: one word per concept, used in code, UI, docs and logs.
   These become the spec's glossary.
4. **Constraints.** Platforms, languages, budget, deadlines, licences, regulation, the hardware
   and accounts available for testing.
5. **Architecture.** The parts, where each runs, how they talk, what state each owns, what
   happens when one is down.
6. **Data.** What is stored, where, for how long, who may read it, how it is backed up and
   migrated.
7. **Trust and security.** The trust boundaries, who authenticates to whom, secrets and where
   they live, what an attacker would try first.
8. **Interfaces.** UI, API, CLI, configuration files, integrations; which of them are public and
   must stay compatible.
9. **Operations.** Install, upgrade, uninstall, monitoring, logs, support.
10. **Verification.** How each feature is proved: unit tests, a local gate script, labs, real
    hardware, real data. What runs on every push and what runs before a release. Each venue is
    checked by running something on it before it is recorded.
11. **Milestones.** Settled in the plan round (step 4), after the design branches.
12. **Working method.** Who the product owner is, whether an advisor session is used (large
    projects), the shared notes folder, how many sessions run at once, whether there is a remote
    and an issue tracker, what no session may touch.

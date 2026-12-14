# Interviewing in rounds

Shared by `/start-project` and `/plan-change`.

Treat the design as a **tree**: each decision opens the decisions that depend on it. Each round
asks the **frontier**, every question whose prerequisites are already answered, numbered, each
with your recommended answer, worded so "yes" accepts it (format: decision-rounds'
[formats.md](../../decision-rounds/references/formats.md#question-to-the-product-owner)).
Recompute the frontier after each round; a question that depends on one still open waits.

- **An answer that fits no option:** restate your reading of it at the top of the next round, for
  correction.
- **A later finding undercuts a confirmed answer:** reopen it in the next round, with what the
  finding costs.
- **An answer that depends on how something actually behaves** (speed, a platform's quirk, a
  library's limit) is a **spike**: measure it before asking, following
  [spikes.md](spikes.md). A spike that downloads gigabytes, costs money or changes the machine
  outside the folder needs the user's OK first, or becomes the first acceptance box of the work's
  first milestone.
- **A judgement only the user's senses can make** (how a voice sounds, how a screen looks): show
  them the artefact and ask.

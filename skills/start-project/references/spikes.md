# Spikes during the interview

A spike answers a question by measuring instead of guessing. It runs before the question is
asked, so the round carries the number.

1. **Write down the question, the candidate answer and what would settle it** before measuring.
2. **Measure in a scratch folder** inside the project (added to `.gitignore`), never in the code
   that will ship. Note anything it changes outside the folder (a global cache, an installed
   package, a setting) with its size and location, and tell the user in the next round.
3. **Record three things:** the question, the measurement (command, machine, number), and **what
   it does not show**. A spike that times starting a program doesn't show the program works.
4. **Carry the result into the round:** "Measured: <number> on <machine>. It doesn't show <...>."
   Gotchas it hit go to lessons; the run goes to the results log as a one-off row.

Ask first for a spike that downloads gigabytes, costs money, needs an account, or changes the
machine beyond the scratch folder. If the user declines or it's too slow, the question becomes
M0's first acceptance box ("measure X, then decide Y") and the spec lists it as open.

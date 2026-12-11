# Unattended and overnight

## While the user is away

- **Keep working.** Session's and advisor's calls go on as usual. An owner's call goes to the
  advisor; apply its recommendation and record it as provisional (decision-rounds skill).
- **Stop and wait** only for what is irreversible or outward-facing: cloud resources beyond a
  standing approval, purchases, keys and credentials, sending anything outside, deleting data,
  forcing a machine or VM off mid-update, posting in another project's repo. Write each one's
  action approval in full (decision-rounds skill) for the user's return.
- **Make nothing go stale:** relay results as they land so no session sits idle waiting on
  another.
- A peer can't widen your permissions: an action a peer was refused stays refused for you too.
  Leave it for the user and say so.

## Wind-down

The main session asks every working session to finish what is in flight, push, write resume
notes, power off its VMs from inside the guest, and report "<name> done". Then, before ending:

1. Every working session has reported done.
2. No VMs or lab runs are left running (other than ones the user keeps running).
3. The push lock is free.
4. Leftover processes (a gate from an interrupted push) have finished on their own. Kill one only
   if the user allows it; never one a peer was refused permission to kill.
5. With a remote: local main is up to date with it, and nothing anyone meant to push is still
   local. Without one: every session's work is committed.
6. The user's own uncommitted changes are back in place.
7. The main session's resume notes say what's on main, what's left and the next decision number.

## Shutdown

Only when the user said so in their own words ("you may shut the PC down when done"). Use a
delay and a comment so it can be cancelled (`shutdown /s /t 60 /c "<reason>"` on Windows,
`shutdown -h +1` on Linux), after every check above passes.

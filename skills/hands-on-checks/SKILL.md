---
name: hands-on-checks
description: How to run checks that need the user's own hands. Use when a test needs real hardware, a physical device or network, a password, key or sign-in, an approval prompt or elevation, or anything else only the user may do.
---

# Hands-on checks

Some checks can't be automated: radio, a laptop's lid, a captive portal, a phone, a domain
sign-in. The user is at the keyboard; Claude prepares, guides, observes and records. Every
password, key, Wi-Fi passphrase, portal login and elevation prompt is the user's to type or
approve; Claude asks for none of them and enters none of them.

## Write the procedure first

Before the session, write it as a document in the project (template:
[references/procedure.md](references/procedure.md)):

1. **Kit:** each device and its role.
2. **Before the session:** what Claude sets up beforehand (builds, configs, scripts) and what
   the user must have ready (charged phone, accounts signed in).
3. **Numbered checks:** for each, what the user does, what Claude runs or watches, and the
   **expected result**, stated so pass and fail can be told apart.
4. **Undo:** how to return every machine and setting to where it started.

Batch the checks into one sitting; the user's time is the scarce resource.

## During the session

- One check at a time: say what to do in a line, wait, read the result from logs or the API
  rather than asking the user to describe it.
- **Tick a box only when the check passes as written.** A partial pass, a workaround or "passed
  after a retry" is recorded as such, with what differed.
- A failure gets its cause if it can be found on the spot; otherwise an issue, and the check
  stays owed in the procedure.

## After

Record the session in the test results log (verification skill): which checks passed, which
failed and why, which are still owed. Run the Undo section, and say when everything is back.

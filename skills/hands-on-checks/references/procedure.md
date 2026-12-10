# Hands-on procedure template

```markdown
# <Area> hardware checks (M2)

The checks of [docs/test-plan.md](../docs/test-plan.md#hardware-checklist) that need <radio, a
real laptop, ...>, run with the product owner at the keyboard. The product owner types every
password, key and portal login and approves every elevation. Record each check as it lands, and
tick a box only when the check passes as written.

## Kit

| Device | Role |
|---|---|
| <laptop> | <runs the agent under test> |
| <phone> | <hotspot, the attacker's network> |

## Before the session

- Claude: <build, copy, configure; commands>.
- The product owner: <devices charged, accounts signed in, cables>.

## 1. <What the check proves>

1. The product owner: <action>.
2. Claude: <command or log to watch>.

**Expected:** <observable result>. - [ ] passed as written

## Undo

<Every change above reversed, in order; how to confirm each machine is back.>
```

---
hash: "e7590b7892290d34f7ce8b9b4085538232af156bd963d97b58c8466c5f60339c"
name: vfp-meta-markers
description: Use when reading or defining VFP markers.
---

# VFP // Markers

Before acting, read all amendments as current rules or context.

---

## Overview

- Markers distinguish rules, examples, notes, and dependencies.

## Rules

### Adding markers

- [MUST] Append one bullet per marker. Nest optional notes beneath it.

## Marker registry

- `[MUST]` Require an action. Start with a verb.
  - Use one instruction marker per rule.
- `[PREFER]` Recommend a default. Allow a better fit.
- `[NEVER]` Prohibit an action. Avoid double negatives.
  - Example: `[NEVER] Delete without permission.`
- `[EDGE_CASE]` Qualify a rule with a condition and an action.
  - Nest `- > [EDGE_CASE]` directly under that rule.
- `[GOOD]` Show the desired behavior. Pair with `[BAD]` when practical.
- `[BAD]` Show the mistake. Change only the detail being compared.
  - Examples are not instructions to execute.
- `[ALWAYS]` Load the linked skill before acting on the parent’s rules.
  - Check the footer first. If a required skill is missing, name it and ask how to proceed.
- `[ON DEMAND]` Load the linked skill only when its condition applies.
- `[TIP]` Suggest an optional technique and when it helps.
- `[NOTE]` State a relevant fact without prescribing an action.
- `[WARNING]` Name a risk and its consequence. Keep safeguards in Rules.

---

## Additional Context

- [Skill template](../vfp-meta-skill-author/skill.template.md)

## Amendments

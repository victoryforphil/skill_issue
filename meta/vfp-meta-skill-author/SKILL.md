---
hash: "0ffddbb1a87727c5e21b221ffadf73c50398af05019de577ee33ebd3b59cbb2f"
name: vfp-meta-skill-author
description: Use when naming, writing, or revising VFP skills with the shared template.
---

# VFP // Skill Author

Before acting, load `[ALWAYS]` links and read all amendments as current rules or context.

---

## Overview

- VFP skills share a naming convention, writing style, and template.

## Rules

### Skill Naming

- [MUST] Use `<category>/vfp-<category>-<name>/SKILL.md` for original or substantially rewritten skills. Match `name` to the skill folder.
- [PREFER] Reuse categories.
  - > [EDGE_CASE] Add one only if none fits and other skills would belong there. Ask if unsure.
- [MUST] Put the subject first. Omit unnecessary actions, as in `vfp-style-rust`.
  - [GOOD] `vfp-git-pr-review`
  - [BAD] `vfp-git-review-pr`
- [NEVER] Rename unchanged third-party skills.

### Skill Template

- [MUST] Consult [[meta/vfp-meta-skill-locations/SKILL|vfp-meta-skill-locations]] only when locating a skill or choosing its destination.
- [MUST] Copy [skill.template.md](./skill.template.md) as `SKILL.md`. Keep `---` between header, body, and footer.
- [MUST] Reserve Overview for human context. Group agent instructions under Rules by topic or stage (`###`).
- [PREFER] Keep Prerequisites, Validation, and Reporting only when useful. Rename groups freely.
- [MUST] Mark Additional Notes with `[TIP]`, `[NOTE]`, or `[WARNING]`. Keep safeguards in Rules.
- [MUST] Keep `## Amendments` last, even when empty. These are updates agents append as they use and refine the skill. Read them as current rules or context, not a change log.

### Skill Writing

- [PREFER] Keep skills brief. Omit unused sections and repeated guidance.
- [MUST] Start each rule with `[MUST]`, `[PREFER]`, or `[NEVER]` and one action verb.
- [MUST] Nest `> [EDGE_CASE]` under its rule.
- [PREFER] Pair examples that differ in one detail.
  - [GOOD] Reuse an existing category.
  - [BAD] You should consider reusing an existing category.

### Loading Dependencies

- [MUST] List dependencies in the footer, one per line, with the exact name and loading condition. Put optional references in Additional Context.
- [MUST] Resolve links by skill name or file path. Load each skill once per task, even through cycles.

### Validation

- [MUST] Replace all template fields and verify links.
- [MUST] Set `hash` to the SHA-256 of all trimmed Markdown after the closing YAML delimiter, including the footer.

---

## Additional Context

- [Obsidian link syntax](https://help.obsidian.md/links)

## Linked Skills

- [ALWAYS] [[meta/vfp-meta-markers/SKILL|vfp-meta-markers]] — Interpret markers.
- [ON DEMAND] [[meta/vfp-meta-skill-locations/SKILL|vfp-meta-skill-locations]] — Find a skill or choose where to install it.

## Amendments


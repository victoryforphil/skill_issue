---
hash: "b926f45a370a52667a3579b57f80501c9562f4d27cf33dd35dac312fde7b6050"
name: vfp-meta-skill-author
description: Use when creating or revising VFP skills.
---

# VFP // Skill Author

Before acting, load `[ALWAYS]` links and read all amendments as current rules or context.

---

## Overview

- One source, one name, shared across harnesses.

## Rules

### Skill Locations

- [MUST] Honor the requested destination. Ask if scope is unclear.
- [PREFER] Install shared skills at `~/.agents/skills/<name>/SKILL.md`. Keep the layout flat for OMP.
  - > [EDGE_CASE] If `~/.agent/skills/` exists, check its target. Write shared skills to the plural path.
- [MUST] Check configuration and symlinks before assuming a harness directory is private.
- [NEVER] Merge or delete skills without permission.

### Skill Naming

- [MUST] Use `<category>/vfp-<category>-<name>/SKILL.md` for original or substantially rewritten skills. Match `name` to the skill folder.
- [PREFER] Reuse categories.
  - > [EDGE_CASE] Add one only if none fits and other skills would belong there. Ask if unsure.
- [MUST] Put the subject first. Omit unnecessary actions, as in `vfp-style-rust`.
  - [GOOD] `vfp-git-pr-review`
  - [BAD] `vfp-git-review-pr`
- [NEVER] Rename unchanged third-party skills.

### Skill Template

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

- [Codex](https://developers.openai.com/codex/skills): `~/.agents/skills/` (shared).
- [Claude Code](https://code.claude.com/docs/en/skills): `~/.claude/skills/`.
- [OpenCode](https://opencode.ai/docs/skills): `~/.config/opencode/skills/`.
- [Pi](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md): `~/.pi/agent/skills/`.
- [OMP](https://omp.sh/docs/extend): `~/.omp/agent/skills/`.
- [Obsidian link syntax](https://help.obsidian.md/links)

## Linked Skills

- [ALWAYS] [[meta/vfp-meta-markers/SKILL|vfp-meta-markers]] — Interpret markers.

## Amendments


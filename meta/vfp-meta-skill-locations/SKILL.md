---
hash: "2aab8c9de2ac97f66cbfdbe2ab843238bbb0fa0b549ade653c8b1f951b59877c"
name: vfp-meta-skill-locations
description: Use to find skills or choose where to install them. Default to the user’s global skills directory.
---

# VFP // Skill Locations

Before acting, load `[ALWAYS]` links and read all amendments as current rules or context.

---

## Overview

- Skills are global by default: `~/.agents/skills/` is shared across projects.

## Rules

### Find a skill

- [PREFER] Look in `~/.agents/skills/` first, then check harness settings and defaults.
  - > [EDGE_CASE] Check `.agents/skills/` in the repository for project-specific skills or when requested.
- [MUST] Resolve symlinks before treating paths as separate installations. Report both the visible path and its target when they differ.
- [NEVER] Change files during a lookup.

### Choose a destination

- [MUST] Honor an explicit destination. Otherwise, install globally at `~/.agents/skills/<name>/SKILL.md`. Keep the layout flat for OMP.
  - > [EDGE_CASE] Use project-local `.agents/skills/` only when requested or when the skill depends on that project. Ask if the dependency is unclear.
  - > [EDGE_CASE] If `~/.agent/skills/` exists, check its target. Write shared skills to the plural path.
- [MUST] Check configuration and symlinks before assuming a harness directory is private.
- [NEVER] Merge or delete skills without permission.

---

## Additional Context

- [Codex](https://developers.openai.com/codex/skills): `~/.agents/skills/` (shared).
- [Claude Code](https://code.claude.com/docs/en/skills): `~/.claude/skills/`.
- [OpenCode](https://opencode.ai/docs/skills): `~/.config/opencode/skills/`.
- [Pi](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md): `~/.pi/agent/skills/`.
- [OMP](https://omp.sh/docs/extend): `~/.omp/agent/skills/`.

## Linked Skills

- [ALWAYS] [[meta/vfp-meta-markers/SKILL|vfp-meta-markers]] — Interpret markers.

## Amendments

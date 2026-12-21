---
hash: "706329115cf6066b5111e08366d8eb243fcf8435271b8db1996348d45f43c4cd"
name: vfp-git-commit-format
description: Use when drafting or reviewing Git commit messages in VFP style.
---

# Git // Commit Format

Before acting, load `[ALWAYS]` links and read all amendments as current rules or context.

---

## Overview

- The subject names the affected component and what changed. The body records why it changed and what was checked.

## Rules

### Subject

- [MUST] Use `Component // Description` with a concrete verb and outcome.
  - [GOOD] `Skills // Split location lookup from skill authoring`
  - [BAD] `Skills // Misc updates`
- [PREFER] Add a subcomponent only when it narrows the scope: `Drivers // UWB // Fix timeout handling`.
- [MUST] Preserve repository-required prefixes and subject casing.
  - > [EDGE_CASE] For Conventional Commits, keep the separators after the prefix: `fix(parser): csv // handle quoted commas`.
- [MUST] Prefix a linked GitHub issue / Linear Ticket / Other Task Number as `[#123]`. Omit the prefix when there is no issue.
  - > [EDGE_CASE] If the repository requires a different prefix, follow its format first.
- [PREFER] Append tags only when useful: `Skills // Git // Fixed typo (#bug)` or `[#123] Skills // Git // Fixed typo (#bug #docs)`.
- [NEVER] Invent issue numbers or use `[NO-ISSUE]`.

### Body

- [MUST] Use [commit.template.md](./commit.template.md) for agent-authored commits. Leave a blank line after the subject.
  - > [EDGE_CASE] Honor an explicit subject-only request or required repository format.
- [MUST] Include Summary and Verification. Lead with breaking changes and report actual checks or gaps.
- [PREFER] Keep Decisions, Risks, and Open Questions only when relevant. Use short bullets, not an activity log.
- [NEVER] Include empty headings, placeholders, or invented results.

### Agent attribution

- [MUST] End agent-authored messages with `// Agent: <harness> (<model>)` and `// Session: <session-id>` on separate lines.
  - > [EDGE_CASE] Omit unavailable or private values. Never publish credentials, session tokens, or private links.

### Validation

- [MUST] Check the message against the intended diff and repository rules.

---

## Linked Skills

- [ALWAYS] [[meta/vfp-meta-markers/SKILL|vfp-meta-markers]] — Interpret markers.

## Amendments

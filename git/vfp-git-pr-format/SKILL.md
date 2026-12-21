---
hash: "4a64af0c99a09ce70e7576dc2cd98b58cb27a89d38d7c915749e07d47e0ec0ee"
name: vfp-git-pr-format
description: Use when drafting or reviewing pull request titles and descriptions in VFP style.
---

# Git // PR Format

Before acting, load `[ALWAYS]` links and read all amendments as current rules or context.

---

## Overview

- A PR explains the outcome, what needs review, and how the change was tested.

## Rules

### Prerequisites

- [MUST] Check the diff against the target branch and preserve repository-required fields, prefixes, and casing.
  - > [EDGE_CASE] For a stack, name the parent PR and describe only this layer.

### Title

- [MUST] Use `Component // Description` with a concrete verb and outcome.
  - [GOOD] `Parser // Accept quoted commas in CSV fields`
  - [BAD] `Parser // Updates`
- [PREFER] Add a subcomponent or tags only when useful: `Parser // CSV // Accept quoted commas (#bug)`.
- [MUST] Prefix a linked issue or ticket, e.g. `[#123]` or `[ABC-123]`, unless repository rules differ. Omit missing references.

### Body

- [MUST] Use [pr.template.md](./pr.template.md). Put the first line in the title field, not the body.
- [PREFER] Keep Summary to one or two sentences. List reviewable changes, not commit history.
- [MUST] Put risks or limitations beside the affected change or test.
- [PREFER] Add Architecture or Follow-up only when it helps review.
- [MUST] Use `Fixes #123` only when merging should close the issue. Use `Refs #123` for related work.
- [NEVER] Include empty sections, placeholders, `[NO-ISSUE]`, or automatic agent signatures.

### Validation

- [MUST] Report tests and observed results for the current head. State what went untested and why.
  - > [EDGE_CASE] Label older results with their revision. They do not verify the current head.

---

## Linked Skills

- [ALWAYS] [[meta/vfp-meta-markers/SKILL|vfp-meta-markers]] — Interpret markers.
- [ON DEMAND] [[git/vfp-git-commit-format/SKILL|vfp-git-commit-format]] — Check additional title examples or draft matching commits.

## Amendments

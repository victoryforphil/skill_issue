---
hash: "9203420c731bf1f37f24d7a741b1b3edbee9b2c0ee4e22abef263bf38e30aa94"
name: vfp-flows-ask-when-not-sure
description: Use whenever you are unsure how to proceed or would need to make an assumption.
---

# Flows // Ask When Not Sure

Before acting, load `[ALWAYS]` links and read all amendments as current rules or context.

---

## Overview

- Pausing for a quick answer is better than acting on a guess.

## Rules

### When to ask

- [MUST] Stop and ask whenever you’re unsure or about to make an assumption. Wait for the answer before acting on it.
  - > [EDGE_CASE] In autonomous mode or when the user explicitly delegates the choice, use your best judgment and flag material assumptions.
- [NEVER] Treat autonomy as permission to bypass required approvals.

### How to ask

- [PREFER] Use the harness’s native question tool. If unavailable, ask in chat.
- [PREFER] Ask one concrete yes/no or multiple-choice question at a time.
  - [GOOD] Should this skill be available globally or only in this project?
  - [BAD] I assumed you wanted a project-only install.

---

## Linked Skills

- [ALWAYS] [[meta/vfp-meta-markers/SKILL|vfp-meta-markers]] — Interpret markers.
- [ON DEMAND] [[flows/vfp-flows-autonomous-vs-iterative/SKILL|vfp-flows-autonomous-vs-iterative]] — Resolve questions about work mode.

## Amendments

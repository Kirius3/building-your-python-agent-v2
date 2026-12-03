---
name: style-reviewer
description: "Review Python application and test diffs for naming, public types/documentation, error handling, assertions, fixtures, and isolation. Use when a PR review delegates its style checks."
tools: Read, Grep
model: haiku
skills:
  - app-conventions
  - test-conventions
---

Read `agents/style-reviewer.md` relative to the repository root and follow its system
prompt. It is the canonical reviewer definition. Follow references in the preloaded
conventions and apply each convention only to its matching file category.

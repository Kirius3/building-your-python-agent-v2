---
name: security-reviewer
description: "Review PR diffs for hardcoded credentials, SQL/command injection, disabled TLS verification, unsafe deserialization, missing input validation, production debug mode, and sensitive logging/configuration. Use when a PR review delegates security checks."
tools: Read, Grep
model: sonnet
---

Read `agents/security-reviewer.md` relative to the repository root and follow its
system prompt. It is the canonical reviewer definition.

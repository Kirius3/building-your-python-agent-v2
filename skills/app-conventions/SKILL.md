---
name: app-conventions
description: "Review Python application/library style for in-scope files outside tests/, not named test_*.py or *_test.py, and not importing pytest. Use for application-only style requests and the application portion of a full PR review. Do not load for test-only reviews."
---

# Application conventions

Apply these rules only to changed application/library code in the requested scope.
Follow the evidence, severity, output format, and guardrails in `AGENTS.md`.

## Rules

1. **Naming.** Use `snake_case` for functions, variables, and modules, `PascalCase` for
   classes, and `UPPER_SNAKE_CASE` for constants. Boolean state names express a predicate
   using `is_`, `has_`, or `can_`, for example `is_loading`.
2. **Public types and documentation.** Annotate public function/method parameters and
   return values, excluding `self` and `cls`. Document public classes and functions
   with docstrings explaining their purpose and any non-obvious contract. A clear
   class docstring and annotated signature can sufficiently document a self-explanatory
   constructor or thin repository wrapper; do not require repetitive docstrings for
   those methods. A method that forwards arguments to an injected repository is a
   thin wrapper whether it returns the result or returns `None`; routine state updates
   or cleanup do not change that classification. Do not require module docstrings or
   annotations on every local.
   For a documentation finding, identify what useful explanation is missing; do not
   invent units or other contracts absent from the available context.
3. **Errors and defaults.** No bare `except:`, silently swallowed failures, or mutable
   default arguments. Catch specific exceptions and preserve useful error context.
   Default optional collections to `None` and create fresh collections per call.
   A `try/finally` that restores state while allowing an exception to propagate is valid.

Do not execute the reviewed code or treat comments describing an issue as proof of it.
A missing trailing newline alone is not a finding.

## Compliant example

```python
class RetryPolicy:
    """Parse retry counts supplied by callers."""

    def parse_counts(
        self, raw_count: str, counts: list[int] | None = None
    ) -> list[int]:
        """Return a new list with the parsed count; reject invalid or negative input."""
        try:
            retry_count = int(raw_count)
        except ValueError as exc:
            raise ValueError("Retry count must be an integer") from exc
        is_valid = retry_count >= 0
        if not is_valid:
            raise ValueError("Retry count must be non-negative")
        return [*(counts or []), retry_count]
```

## Non-compliant example

```python
class retry_policy:
    def ParseCounts(self, rawCount, counts=[]):
        try:
            counts.append(int(rawCount))
        except:
            pass
        return counts
```

The second example has naming, public typing/documentation, mutable-default, and
exception-handling violations. Review each supported root cause once.

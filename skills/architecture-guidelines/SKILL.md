---
name: architecture-guidelines
description: "Apply team architecture decisions to changed Python services, entrypoints, data access, runtime configuration, and dependency construction. Use for architecture reviews, including the architecture-reviewer subagent."
---

# Architecture guidelines

Apply these named rules to changed code, using only the context needed to judge it.
These are team decisions, not general preferences. Do not invent missing components
or apply production layering rules to test doubles.

1. **Layered architecture.** Entrypoints (route handlers, CLI commands, and script
   `main()` functions) parse input and format output. Services hold business logic.
   Entrypoints do not access data directly.
   Source: [ADR-001: Adopt a layered architecture](../../docs/adr/ADR-001-layered-architecture.md).
2. **Centralized configuration.** Runtime configuration and secrets are loaded from
   environment variables or a single configuration module. Other modules do not
   hardcode configuration values or access `os.environ` directly. A domain constant
   is not automatically a runtime configuration value. This rule controls where
   values are obtained; it does not forbid a service from receiving a configured
   credential through dependency injection and passing it to a repository.
   Source: [ADR-002: Load configuration from the environment](../../docs/adr/ADR-002-configuration.md).
3. **Repository-based data access.** Services obtain data exclusively through
   repositories. A service must not import/reference `ApiClient`, construct an HTTP
   client, or call a database/ORM directly. Repositories in the data layer wrap those
   clients. Repository bypass is MEDIUM, as explicitly illustrated by the decision;
   constructor injection alone does not make direct client access compliant.
   Source: [ADR-003: Access data through repositories, not the API client directly](../../docs/adr/ADR-003-repository-pattern.md).
4. **Explicit dependency injection.** Dependencies are passed through constructors
   or function parameters. Global singletons and ServiceLocator lookups are prohibited.
   Source: [ADR-004: Inject dependencies via constructors](../../docs/adr/ADR-004-dependency-injection.md).

Cite the rule's name in architecture findings. The references above identify source
decisions; verify ADR citations through the architecture reviewer's search-and-read
procedure. Report the stated boundaries, without adding preferences about which layer
must own an argument.

---
name: test-conventions
description: "Review Python test style for in-scope files under tests/, named test_*.py or *_test.py, or importing pytest. Use for test-only style requests and the test portion of a full PR review. Do not load for application-only reviews."
---

# Test conventions

Apply these rules only to changed tests in the requested scope. Follow the evidence,
severity, output format, and guardrails in `AGENTS.md`. Test classification takes
priority even when a test file lives outside `tests/`.

## Rules

1. **Names and assertions.** Test functions use `test_` names describing the behavior
   being checked. Assert meaningful results or interactions; merely executing code is
   not an assertion. Names such as `test_1` do not describe behavior.
2. **Fixtures.** Prefer fixtures for setup repeated across tests, including mocks and
   sample data. Keep fixtures focused and independent. Do not demand a fixture for
   short setup used by a single test or impose pytest on an existing unittest suite;
   framework-native setup helpers are acceptable.
3. **Isolation.** Unit tests mock or fake external network, database, and filesystem
   dependencies rather than hitting real services. Use isolated temporary files when
   testing filesystem behavior itself. No test may depend on another test's execution
   order or side effects. An explicitly scoped integration test may exercise its stated
   external dependency; do not silently classify every real-client test as integration.

Do not apply application docstring/type-hint requirements to tests. Do not request more
tests merely because another case is imaginable; identify the changed behavior or
concrete defect that needs coverage. Review the fixtures as text; do not execute their
network calls. Do not load `app-conventions` for a test-only request, even if the PR also
changes an application file.
A missing trailing newline alone is not a finding.

## Compliant example

```python
from unittest.mock import Mock

import pytest

from src.ride_history_service import RideHistoryService


@pytest.fixture
def ride_repository():
    repository = Mock()
    repository.recent_rides.return_value = ["ride-1"]
    return repository


@pytest.fixture
def service(ride_repository):
    return RideHistoryService(ride_repository)


def test_load_rides_returns_repository_result(service, ride_repository):
    assert service.load_rides() == ["ride-1"]
    ride_repository.recent_rides.assert_called_once_with()


def test_load_rides_clears_loading_flag(service):
    service.load_rides()
    assert service.is_loading is False
```

## Non-compliant example

```python
from src.api_client import ApiClient
from src.ride_history_service import RideHistoryService
from src.ride_repository import RideRepository

rides_from_previous_test = []


def test_1():
    service = RideHistoryService(RideRepository(ApiClient()))
    rides_from_previous_test.extend(service.load_rides())


def test_2():
    service = RideHistoryService(RideRepository(ApiClient()))
    service.load_rides()
    assert rides_from_previous_test
```

The second example duplicates setup, makes real external calls, uses uninformative
names, omits an assertion in the first test, and relies on another test's side effects.

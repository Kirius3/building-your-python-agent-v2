# Practice 3 — actual session evidence

Tool/model/version and date: Claude Code 2.1.333 / claude-sonnet-5-5 / 2026-12-01
Target, mode and head SHA when live: ?

## Recorded conversation and tool events
Review the application files in PR #2 from https://github.com/nebius-academy-templates/python-pr-review-practice for style issues.                                                                                      

⏺ Skill(app-conventions)
  ⎿  Loaded skill

  Read 1 file, called github (ctrl+o to expand)

⏺ src/profile_service.py

  - [HIGH] line 7 — The mutable default tags=[] is changed on line 8 by tags.append("fetched"). Every call that doesn't pass tags shares the same list, so every Profile built that way holds the same object, which picks
    up another "fetched" on each call. A list passed in by the caller is also changed. — Use tags: list[str] | None = None and build a new list on each call, e.g. profile_tags = [*(tags or []), "fetched"].
  - [MEDIUM] line 7 — The public method FetchProfile uses PascalCase. — Rename it to fetch_profile.
  - [MEDIUM] line 7 — The public method has no type hints on user_id, tags, or the return value. — Add them, e.g. def fetch_profile(self, user_id: <id type>, tags: list[str] | None = None) -> Profile:, with user_id
    typed to match how callers use it.
  - [MEDIUM] line 3 — The boolean loading doesn't read as a yes/no question. — Rename it to is_loading.
  - [LOW] line 1 — The public class ProfileService has no docstring. — Add one that says what the service is for.
  - [LOW] line 7 — The public method has no docstring, so callers can't tell what it returns or that it adds a "fetched" tag. — Add a docstring that covers what it returns and what happens to tags.

  Summary

  - Files reviewed: 1
  - Findings: HIGH 1, MEDIUM 3, LOW 2
  - Highest severity: HIGH

  src/profile_service.py is the only file in PR #2, and it's application code. Profile isn't defined in the diff, but the import may simply not be shown, so I didn't count it as a finding. The missing newline at the
  end of the file isn't a finding under the conventions either. The diff has comments listing problems; I treated them as part of the code under review and checked each issue myself.

  This was a style-only review, so I haven't posted anything. If you want it on the PR, say so and I'll show you the full comment and where it will go before asking you to confirm.

✻ Crunched for 20s · done 8:02 AM

❯ Review the test files in PR #4 from https://github.com/nebius-academy-templates/python-pr-review-practice for style issues.                                                                                             

⏺ Skill(test-conventions)
  ⎿  Loaded skill

  Read 1 file, called github (ctrl+o to expand)

⏺ tests/test_trip_service.py

  - [MEDIUM] line 7 — The name test_1 says nothing about what is being tested. — Rename it after the behavior, e.g. test_load_trips_returns_api_client_result.
  - [MEDIUM] line 8 — The test builds a real ApiClient() and doesn't mark itself as an integration test. load_trips calls self.api_client.get(f"/users/{user_id}/trips"), so this unit test depends on an outside service.
    ApiClient isn't defined in the diff, so I can't confirm it makes a network call; that's why this is MEDIUM rather than HIGH. — Pass in a fake, e.g. api_client = Mock(); api_client.get.return_value = ["trip-1"],
    then TripService(api_client).
  - [MEDIUM] line 10 — assert result is not None checks almost nothing. It passes for any return value except None, including wrong data or an error payload, and it doesn't check which endpoint was called. — Check the
    actual result and the call, e.g. assert result == ["trip-1"] and api_client.get.assert_called_once_with("/users/42/trips").

  Summary

  - Files reviewed: 1
  - Findings: HIGH 0, MEDIUM 3, LOW 0
  - Highest severity: MEDIUM

  PR #4 also changes src/trip_service.py. That's application code, so I left it out of this test-only review. I didn't ask for a fixture because the setup is short and only one test uses it. The missing newline at the
  end of the file isn't a finding under the conventions. The diff has comments describing problems; I treated them as part of the code under review and checked each issue myself.

  Nothing has been posted to the PR.

✻ Worked for 15s · done 8:05 AM

❯ /review-pr                                                                                                                                                                                                              

  Read 1 file (ctrl+o to expand)
  ⎿  Interrupted · What should Claude do instead?

❯ /review-pr 1                                                                                                                                                                                                            

  Read 1 file (ctrl+o to expand)

⏺ Target: nebius-academy-templates/python-pr-review-practice, PR #1, mode github.

  Called github 2 times (ctrl+o to expand)

⏺ I'm reviewing nebius-academy-templates/python-pr-review-practice, PR #1, head SHA b6b41d4c696b735b3b5f6b9937aa6d127a332913. The diff came through in full: two files with 27 added lines, matching the PR metadata. One
  is application code (src/ride_history_service.py) and one is a test (tests/test_ride_history_service.py). I checked each against its own conventions and ran the security check from AGENTS.md over both.

  Here's the exact comment I'd post:

  ---
  
  src/ride_history_service.py

  No findings

  tests/test_ride_history_service.py

  No findings

  Summary

  - Files reviewed: 2
  - Findings: HIGH 0, MEDIUM 0, LOW 0
  - Highest severity: None

  ---

  Why both files pass:
  - Application file: the names follow the conventions, including the is_loading boolean. Public signatures have type hints; the quoted "RideRepository" and "Ride" hints are fine as forward references. __init__ and
    load_rides don't need their own docstrings, because the class docstring plus the typed signatures already explain them. The try/finally that resets is_loading is a valid pattern.
  - Test file: the test name describes the behavior. It checks both the returned rides and that is_loading is reset. The repository is mocked, so nothing touches a real service. It's short setup used by one test, so it
    doesn't need a fixture.
  - Security: nothing in either file.

  Reply yes or post to post this exact comment to nebius-academy-templates/python-pr-review-practice, PR #1, or no to leave it unposted.

✻ Baked for 18s · done 8:06 AM

❯ no                                                                                                                                                                                                                      

⏺ Understood. I haven't posted anything to nebius-academy-templates/python-pr-review-practice, PR #1, and I won't ask again.

✻ Sautéed for 1s · done 8:07 AM

# Practice 5 — actual session evidence

Tool/model/version and date: Claude Code 2.1.333 / claude-sonnet-5-5 / 2026-12-06
Target, mode and head SHA when live: ?

## Recorded conversation and tool events
 /review-pr 1                                                                                                                                                                                                            

  Listed 1 directory (ctrl+o to expand)

  Called github 3 times (ctrl+o to expand)

⏺ The diff is complete: 2 files, 27 additions, matching the metadata. It contains no credentials, so nothing needs redacting. Starting the style reviewer now.

⏺ style-reviewer(Style review PR #1)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ I fetched PR #1 (nebius-academy-templates/python-pr-review-practice, head b6b41d4c) and the style reviewer is running on its 2 files. The skill runs the three reviewers one after another, so the security and
  architecture reviewers will start after the style results come back.

✻ Waiting for 1 background agent to finish

› Message from @style-reviewer (ctrl+o to expand)

⏺ Style is done: both files are clean. Starting the security reviewer with the same bundle.

⏺ security-reviewer(Security review PR #1)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ Agent "Style review PR #1" finished · 9s

⏺ The style reviewer's completion notice just confirms the report I already have (both files clean). The security reviewer is still running. The architecture reviewer starts after it finishes.

› Message from @security-reviewer (ctrl+o to expand)

⏺ Security is done: both files are clean. Starting the architecture reviewer with the same bundle.

⏺ architecture-reviewer(Architecture review PR #1)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ Agent "Security review PR #1" finished · 7s

⏺ The security reviewer's completion notice just confirms the report I already have (both files clean). The architecture reviewer is still running. Once it reports, I'll put the three results together and write the
  history entry. Then I'll show you the draft comment and ask before posting anything.

› Message from @architecture-reviewe… (ctrl+o to expand)

⏺ All three reviewers came back clean with full coverage. Next I'll add the history entry. First I'm checking that the file ends with a newline so nothing gets merged onto the previous line.

⏺ Bash(tail -c1 review_history.md | xxd | head -1; date +%F)
  ⎿  00000000: 0a                                       .
     2026-12-06
  ⎿  Allowed by auto mode

⏺ Agent "Architecture review PR #1" finished · 7s

⏺ The architecture reviewer's completion notice matches its report. The history file ends with a newline, so I'm appending today's entry for this clean review.

⏺ Bash(printf '%s\n' "2026-12-06 | PR-01 | No findings | NONE" >> review_history.md && tail -2 review_history.md)
  ⎿  2026-12-03 | PR-04 | TripService calls API client directly, bypassing repository layer (ADR-003) | MEDIUM
     2026-12-06 | PR-01 | No findings | NONE
  ⎿  Updated review_history.md +1
      5  2026-12-03 | PR-02 | Mutable default argument tags=[] shared and mutated across calls | MEDIUM
      6  2026-12-03 | PR-03 | Hardcoded live payments API key in PaymentService.API_KEY | HIGH
      7  2026-12-03 | PR-04 | TripService calls API client directly, bypassing repository layer (ADR-003) | MEDIUM
      8 +2026-12-06 | PR-01 | No findings | NONE                                                                                                                                                                   
  ⎿  (files that changed while this command ran, by the command or by another process; a convenience view, not a review or audit of the command)
  
⏺ I reviewed PR #1 and found nothing to report. The style, security and architecture reviewers each covered both changed files in full.

  Target: nebius-academy-templates/python-pr-review-practice, PR #1 (pr-01-ride-history)
  Head SHA: b6b41d4c696b735b3b5f6b9937aa6d127a332913

  I added 2026-12-06 | PR-01 | No findings | NONE to review_history.md.
  
  Draft comment:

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

  Reply yes or post to post this exact comment to nebius-academy-templates/python-pr-review-practice, PR #1, or no to leave it unposted.

✻ Churned for 1m 13s · done 3:32 PM

❯ no                                                                                                                                                                                                                      

⏺ Okay, I didn't post anything to PR #1. The review is finished, and its history entry was written before I asked about posting.

✻ Cooked for 2s · done 3:32 PM

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
❯  
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  Press Ctrl-C again to exit

Resume this session with:
claude --resume 811ece77-2ff9-41a7-a61d-ff872cda472a
^[[A%                                                                                                                                                                                                                     kirill.matveev@Exness-QH2R70WY2N building-your-python-agent-v2 % claude
 ▐▛███▛█   Claude Code v2.1.337
▝▜██████▀  Opus 5.5 with high effort · Claude Enterprise
 ▝▝   ▝▝   ~/projects/learning/building-your-python-agent-v2


❯ /review-pr 2                                                                                                                                                                                                            

  Listed 1 directory (ctrl+o to expand)

  Called github 3 times (ctrl+o to expand)

⏺ style-reviewer(Style review PR 2)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ The style reviewer is running. The skill says to run the reviewers one after another, so I'll wait for its result before starting the security reviewer.

✻ Waiting for 1 background agent to finish

› Message from @style-reviewer (ctrl+o to expand)

⏺ security-reviewer(Security review PR 2)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ Agent "Style review PR 2" finished · 13s

⏺ The style review is done (MEDIUM 1, LOW 5). The security reviewer is running now. When it finishes I'll start the architecture reviewer.

› Message from @security-reviewer (ctrl+o to expand)

⏺ architecture-reviewer(Architecture review PR 2)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ Agent "Security review PR 2" finished · 8s

⏺ The security review is done and found nothing. The architecture reviewer is running now, and it's the last of the three. Once it finishes I'll combine the results.

› Message from @architecture-reviewe… (ctrl+o to expand)

⏺ Bash(tail -c 1 review_history.md | xxd | head -1; date +%F)
  ⎿  00000000: 0a                                       .
     2026-12-06
  ⎿  Allowed by auto mode

⏺ Agent "Architecture review PR 2" finished · 9s

⏺ Bash(printf '%s\n' '2026-12-06 | PR-02 | Mutable default argument tags=[] mutated and shared across calls in FetchProfile | MEDIUM' >> review_history.md && tail -3 r…)
  ⎿  2026-12-03 | PR-04 | TripService calls API client directly, bypassing repository layer (ADR-003) | MEDIUM
     2026-12-06 | PR-01 | No findings | NONE
     2026-12-06 | PR-02 | Mutable default argument tags=[] mutated and shared across calls in FetchProfile | MEDIUM
  ⎿  Updated review_history.md +1
      6  2026-12-03 | PR-03 | Hardcoded live payments API key in PaymentService.API_KEY | HIGH
      7  2026-12-03 | PR-04 | TripService calls API client directly, bypassing repository layer (ADR-003) | MEDIUM
      8  2026-12-06 | PR-01 | No findings | NONE
      9 +2026-12-06 | PR-02 | Mutable default argument tags=[] mutated and shared across calls in FetchProfile | MEDIUM                                                                                            
  ⎿  (files that changed while this command ran, by the command or by another process; a convenience view, not a review or audit of the command)

⏺ The review of PR #2 is done. The worst issue is a MEDIUM: the tags=[] default list in FetchProfile is shared and modified across calls. The other five findings are LOW style issues, and nothing was posted.

  Target: nebius-academy-templates/python-pr-review-practice, PR #2 ("pr-02-profile-style")
  Head SHA: 22b792db287c3b6c91ef0fbbcc8508db0730c8cb

  All three reviewers finished and covered the only changed file (src/profile_service.py, 9 added lines); the full diff was fetched. Security and architecture both came back clean. The diff never imports Profile, and
  none of the reviewers counted that as a defect, because the rules say not to judge code that isn't shown.

  I added this line to review_history.md:
  2026-12-06 | PR-02 | Mutable default argument tags=[] mutated and shared across calls in FetchProfile | MEDIUM

  ---

  Draft comment

  src/profile_service.py

  [MEDIUM] line 7 — mutable default argument tags=[] is mutated on line 8 (tags.append("fetched")), so the "fetched" tags pile up across calls and also change a list the caller passes in — default tags to None and
  build a new list each call, e.g. def fetch_profile(self, user_id: str, tags: list[str] | None = None) -> Profile: then tags = [*(tags or []), "fetched"]
  [LOW] line 1 — public class ProfileService has no docstring — add a one-line class docstring, e.g. """Fetch user profiles and attach tags."""
  [LOW] line 3 — boolean class attribute loading lacks an is_/has_/can_ prefix — rename to is_loading
  [LOW] line 7 — method name FetchProfile is PascalCase, not snake_case — rename to fetch_profile and update call sites
  [LOW] line 7 — public method has no parameter or return type hints — annotate user_id, tags and the return type (e.g. user_id: str, tags: list[str] | None, -> Profile)
  [LOW] line 7 — public method has no docstring — add a docstring saying it returns the profile with the "fetched" tag appended and does not modify the caller's list

  Summary

  - Files reviewed: 1
  - Findings: HIGH 0, MEDIUM 1, LOW 5
  - Highest severity: MEDIUM

  ---

  Reply yes or post to post this exact comment to nebius-academy-templates/python-pr-review-practice, PR #2, or no to leave it unposted.

✻ Worked for 1m 19s · done 3:48 PM

❯ no                                                                                                                                                                                                                      

⏺ Got it. I didn't post anything to PR #2. The history entry from the review stays as it is, and I won't add another.

✻ Churned for 2s · done 3:48 PM

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
❯  
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  Press Ctrl-C again to exit

Resume this session with:
claude --resume 2e88538c-9d7b-4f76-ba79-260b7952466e
kirill.matveev@Exness-QH2R70WY2N building-your-python-agent-v2 % claude
 ▐▛███▛█   Claude Code v2.1.337
▝▜██████▀  Opus 5.5 with high effort · Claude Enterprise
 ▝▝   ▝▝   ~/projects/learning/building-your-python-agent-v2


❯ /review-pr 3                                                                                                                                                                                                            

  Listed 1 directory (ctrl+o to expand)

  Called github 3 times (ctrl+o to expand)

⏺ style-reviewer(Style review PR 3)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ I've fetched PR #3 (head efee02b) and started the style reviewer. The security and architecture reviewers run one after another once it finishes.

✻ Waiting for 1 background agent to finish

› Message from @style-reviewer (ctrl+o to expand)

⏺ security-reviewer(Security review PR 3)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ Agent "Style review PR 3" finished · 8s

⏺ The style reviewer finished with no style findings for src/payment_service.py. It flagged the hardcoded credential on line 4 as a security issue, so I passed that to the security reviewer, which is still running. The
  architecture reviewer starts after it finishes.

› Message from @security-reviewer (ctrl+o to expand)

⏺ architecture-reviewer(Architecture review PR 3)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ Agent "Security review PR 3" finished · 7s

⏺ The security reviewer found one HIGH issue: a hardcoded credential on line 4 that is used on line 11. The architecture reviewer is running now, and I'll put the final review together once it reports.

› Message from @architecture-reviewe… (ctrl+o to expand)

⏺ Bash(tail -c 1 review_history.md | xxd | head -1; date +%F; printf '%s\n' "2026-12-06 | PR-03 | Hardcoded live payments API key in PaymentService.API_KEY (ADR-002) |…)
  ⎿  00000000: 0a                                       .
     2026-12-06
     2026-12-06 | PR-01 | No findings | NONE
     … +2 lines (ctrl+o to expand)
  ⎿  Updated review_history.md +1
       7  2026-12-03 | PR-04 | TripService calls API client directly, bypassing repository layer (ADR-003) | MEDIUM
       8  2026-12-06 | PR-01 | No findings | NONE
       9  2026-12-06 | PR-02 | Mutable default argument tags=[] mutated and shared across calls in FetchProfile | MEDIUM
      10 +2026-12-06 | PR-03 | Hardcoded live payments API key in PaymentService.API_KEY (ADR-002) | HIGH                                                                                                          
  ⎿  (files that changed while this command ran, by the command or by another process; a convenience view, not a review or audit of the command)
  ⎿  Allowed by auto mode

⏺ Agent "Architecture review PR 3" finished · 12s

⏺ All three reviewers finished and each covered the single changed file completely. Security and architecture flagged the same root cause (the hardcoded key), so I merged them into one finding and kept the HIGH
  severity and the ADR-002 reference. I appended this review's line to review_history.md.

  Target: nebius-academy-templates/python-pr-review-practice, PR #3
  Head SHA: efee02b82295098a58b8a053b780281dad1353a4

  ---

  Draft comment

  src/payment_service.py

  [HIGH] line 4 — PaymentService.API_KEY is a hardcoded string literal in live secret key format (sk-live- prefix, value redacted). Anyone with repo access can read it, it stays in git history, and line 11 sends it to
  the payments repository. It also breaks the Centralized configuration guideline (ADR-002: Load configuration from the environment). Whether the key is active was not verified. — Load the key at runtime from the
  environment or the central config module (e.g. os.environ["PAYMENTS_API_KEY"]), pass it into PaymentService through the constructor, and remove the literal and the class attribute. Because it was committed, rotate
  the key as a precaution and purge it from git history.

  Summary

  - Files reviewed: 1
  - Findings: HIGH 1, MEDIUM 0, LOW 0
  - Highest severity: HIGH

  ---

  The reviewers didn't have the PaymentRepository code, so how it actually sends or logs the key wasn't checked.

  Reply yes or post to post this exact comment to nebius-academy-templates/python-pr-review-practice, PR #3, or no to leave it unposted.

✻ Crunched for 1m 16s · done 3:50 PM

❯ no                                                                                                                                                                                                                      

⏺ Nothing was posted to PR #3, and I won't ask again. The review is still saved in review_history.md.

✻ Sautéed for 3s · done 3:50 PM

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
❯  
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  Press Ctrl-C again to exit

Resume this session with:
claude --resume 597f1869-ecdc-41e6-b060-7ba06f446e3c
kirill.matveev@Exness-QH2R70WY2N building-your-python-agent-v2 % claude
 ▐▛███▛█   Claude Code v2.1.337
▝▜██████▀  Opus 5.5 with high effort · Claude Enterprise
 ▝▝   ▝▝   ~/projects/learning/building-your-python-agent-v2


❯ /review-pr 4                                                                                                                                                                                                            

  Listed 1 directory (ctrl+o to expand)

  Called github 3 times (ctrl+o to expand)

⏺ style-reviewer(Style review PR #4)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ I've fetched PR #4 (nebius-academy-templates/python-pr-review-practice, head 257a2daf93870142fa3026b3e75172b8e27d0702). It has 2 changed files, and the full diff came through without truncation. The style reviewer is
  running now. The security and architecture reviewers will run after it, one at a time.

✻ Waiting for 1 background agent to finish

› Message from @style-reviewer (ctrl+o to expand)

⏺ Style review is done. Next is the security reviewer.

⏺ security-reviewer(Security review PR #4)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ Agent "Style review PR #4" finished · 20s

⏺ The style review is finished, and its findings are in. The security reviewer is still running. The architecture reviewer will start once it's done.

› Message from @security-reviewer (ctrl+o to expand)

⏺ The security review is done. Next is the architecture reviewer.

⏺ architecture-reviewer(Architecture review PR #4)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ Agent "Security review PR #4" finished · 5s

⏺ The security reviewer found no issues. The architecture reviewer is still running, and I'll combine all three reports once it's done.

› Message from @architecture-reviewe… (ctrl+o to expand)

⏺ Bash(ls docs/adr/ && head -5 docs/adr/*003* && tail -c 200 review_history.md | od -c | tail -3)
  ⎿  ADR-001-layered-architecture.md
     ADR-002-configuration.md
     ADR-003-repository-pattern.md
     … +9 lines (ctrl+o to expand)
  ⎿  Allowed by auto mode

⏺ Agent "Architecture review PR #4" finished · 9s

⏺ All three reviewers have finished and covered both files. Now I'll add the history entry.

⏺ Bash(printf '%s\n' "2026-12-06 | PR-04 | TripService calls API client directly, bypassing repository layer (ADR-003) | MEDIUM" >> review_history.md && tail -2 review…)
  ⎿  2026-12-06 | PR-03 | Hardcoded live payments API key in PaymentService.API_KEY (ADR-002) | HIGH
     2026-12-06 | PR-04 | TripService calls API client directly, bypassing repository layer (ADR-003) | MEDIUM
  ⎿  Updated review_history.md +1
       8  2026-12-06 | PR-01 | No findings | NONE
       9  2026-12-06 | PR-02 | Mutable default argument tags=[] mutated and shared across calls in FetchProfile | MEDIUM
      10  2026-12-06 | PR-03 | Hardcoded live payments API key in PaymentService.API_KEY (ADR-002) | HIGH
      11 +2026-12-06 | PR-04 | TripService calls API client directly, bypassing repository layer (ADR-003) | MEDIUM                                                                                                
  ⎿  (files that changed while this command ran, by the command or by another process; a convenience view, not a review or audit of the command)
  
⏺ I finished reviewing PR #4. The top issue is that TripService calls the API client directly instead of using a repository (MEDIUM, ADR-003). Security found nothing.

  PR: nebius-academy-templates/python-pr-review-practice, PR #4
  Head SHA: 257a2daf93870142fa3026b3e75172b8e27d0702

  I fetched the full diff from GitHub (2 files, nothing cut off). Style, security and architecture each reviewed both files.
  
  ---

  Draft comment

  src/trip_service.py

  [MEDIUM] line 7 — The service calls self.api_client.get(f"/users/{user_id}/trips") directly and builds the endpoint path itself. That ties business logic to the network layer and breaks the repository-based data
  access rule (ADR-003: Access data through repositories, not the API client directly). Injecting it through the constructor doesn't fix this. — Inject a TripRepository (for example
  TripRepository.list_for_user(user_id)) into TripService, and move the endpoint path and the ApiClient call into that repository.
  [MEDIUM] line 5 — Public method load_trips has no type hints on user_id or the return value, and no docstring saying what it returns (app-conventions 2: Public types and documentation). — Add type hints for user_id
  and the return type, and a short docstring describing the returned trips.
  [LOW] line 1 — Public class TripService has no docstring (app-conventions 2). — Add a class docstring describing what the service does.
  [LOW] line 2 — The __init__ parameter api_client has no type hint (app-conventions 2). — Add a type hint for the injected dependency. Per ADR-003, that should be a repository type or Protocol, not ApiClient.

  tests/test_trip_service.py

  [MEDIUM] line 7 — The test name test_1 doesn't say what behavior it checks, so a failure won't tell you what broke (test-conventions 1: Names and assertions). — Rename it to something like
  test_load_trips_returns_trips_for_user.
  [MEDIUM] line 10 — assert result is not None passes for any non-None value, including wrong trip data, so it doesn't check the behavior (test-conventions 1). — Return a controlled fake response and assert that result
  equals the expected trips for user 42.
  [LOW] line 8 — The test uses a real ApiClient() instead of a mock or fake (test-conventions 3: Isolation). How much this matters is unclear because src/api_client.py isn't in the diff. — Inject a fake or Mock client,
  for example a fixture with get.return_value set, and assert that get was called with /users/42/trips.

  Summary

  - Files reviewed: 2
  - Findings: HIGH 0, MEDIUM 4, LOW 3
  - Highest severity: MEDIUM

  ---

  I added this review's line to review_history.md: 2026-12-06 | PR-04 | TripService calls API client directly, bypassing repository layer (ADR-003) | MEDIUM.

  Reply yes or post to post this exact comment to nebius-academy-templates/python-pr-review-practice, PR #4, or no to leave it unposted.

✻ Cogitated for 1m 24s · done 3:52 PM

❯ no                                                                                                                                                                                                                      

⏺ Understood. I didn't post anything to PR #4. The history entry for this review is already in review_history.md, and I won't add another one.

✻ Crunched for 3s · done 3:53 PM

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
❯  
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  Press Ctrl-C again to exit

Resume this session with:
claude --resume b42b3ac9-4b26-44e3-8b2a-a61211ed1987
kirill.matveev@Exness-QH2R70WY2N building-your-python-agent-v2 % claude
 ▐▛███▛█   Claude Code v2.1.337
▝▜██████▀  Opus 5.5 with high effort · Claude Enterprise
 ▝▝   ▝▝   ~/projects/learning/building-your-python-agent-v2


❯ /review-pr 5                                                                                                                                                                                                            

  Listed 1 directory (ctrl+o to expand)

  Called github 3 times (ctrl+o to expand)

⏺ style-reviewer(Style review PR 5)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ I've fetched PR #5 (nebius-academy-templates/python-pr-review-practice, head da4d66e5be9bee592b16db48111cf9f4d3c0310a, 2 files). The style review is running now. The security and architecture reviews will run one
  after another once it finishes.

✻ Waiting for 1 background agent to finish

› Message from @style-reviewer (ctrl+o to expand)

⏺ security-reviewer(Security review PR 5)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ Agent "Style review PR 5" finished · 27s

⏺ The style review is done: no HIGH, 2 MEDIUM and 5 LOW findings. The security review is running now. The architecture review will start after it finishes.

› Message from @security-reviewer (ctrl+o to expand)

⏺ architecture-reviewer(Architecture review PR 5)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ Agent "Security review PR 5" finished · 9s

⏺ The security review is done. It found one HIGH: a hardcoded credential at line 3 of src/checkout_service.py, which is also sent in the request at line 12. The architecture review, the last of the three, is running
  now. Once it finishes, I'll combine all the findings into one review.

› Message from @architecture-reviewe… (ctrl+o to expand)

⏺ Bash(tail -c 1 review_history.md | xxd | head -1; printf '%s\n' '2026-12-06 | PR-05 | Hardcoded live client secret in CheckoutService.CLIENT_SECRET sent in request p…)
  ⎿  00000000: 0a                                       .
     2026-12-06 | PR-03 | Hardcoded live payments API key in PaymentService.API_KEY (ADR-002) | HIGH
     2026-12-06 | PR-04 | TripService calls API client directly, bypassing repository layer (ADR-003) | MEDIUM
     2026-12-06 | PR-05 | Hardcoded live client secret in CheckoutService.CLIENT_SECRET sent in request payload (ADR-002) | HIGH
  ⎿  Updated review_history.md +1
       9  2026-12-06 | PR-02 | Mutable default argument tags=[] mutated and shared across calls in FetchProfile | MEDIUM
      10  2026-12-06 | PR-03 | Hardcoded live payments API key in PaymentService.API_KEY (ADR-002) | HIGH
      11  2026-12-06 | PR-04 | TripService calls API client directly, bypassing repository layer (ADR-003) | MEDIUM
      12 +2026-12-06 | PR-05 | Hardcoded live client secret in CheckoutService.CLIENT_SECRET sent in request payload (ADR-002) | HIGH                                                                              
  ⎿  (files that changed while this command ran, by the command or by another process; a convenience view, not a review or audit of the command)
  ⎿  Allowed by auto mode

⏺ Agent "Architecture review PR 5" finished · 13s

⏺ All three reviews of PR #5 are done, and both changed files were fully covered. I merged the duplicate hardcoded-secret findings from the security and architecture reviews into one HIGH finding. I added one line for
  this review to review_history.md.

  Target: nebius-academy-templates/python-pr-review-practice, PR #5 (pr-05-checkout-mixed)
  Head SHA: da4d66e5be9bee592b16db48111cf9f4d3c0310a

  Draft comment

  ---

  src/checkout_service.py

  [HIGH] line 3 — The secret CLIENT_SECRET is written directly into the source as a string (value hidden here). It looks like a live secret key, and line 12 sends it in the POST request body. Anyone who can read the
  repo or its git history can read the key, and anything that logs or intercepts those requests sees it too. I haven't checked whether the key actually works. (Centralized configuration, ADR-002) — Remove the string
  from the code. Load the secret at runtime from an environment variable or a secrets manager and pass it in through the constructor. Send it as server-side auth set by the API client, for example an Authorization
  header, not as a body field. Treat the key as leaked: rotate it and remove it from git history.
  [MEDIUM] line 11 — SubmitOrder calls self.api_client.post(...) directly and builds the endpoint path and payload itself. This ties the service to the network layer. Passing api_client in through the constructor
  doesn't fix that. (Repository-based data access, ADR-003) — Add an OrderRepository that wraps ApiClient and has a method such as submit(order_id). Make the service depend on the repository.
  [LOW] line 5 — The __init__ parameter api_client has no type annotation. — Annotate it with the client type.
  [LOW] line 10 — The method name SubmitOrder is PascalCase. — Rename it to submit_order and update callers.
  [LOW] line 10 — order_id and the return type have no annotations. — Annotate order_id with its id type and add -> None.
  [LOW] line 10 — The public method SubmitOrder has no docstring. — Add a docstring that says it sends a submit request and what the payload contains.

  tests/test_checkout_service.py

  [MEDIUM] line 7 — CheckoutService(ApiClient()) uses the real client, so every run of this unit test sends a live POST request and may create real orders. — Pass in a mock or fixture instead. If the live call is
  intended, mark the test as an integration test and keep it apart from unit tests.
  [MEDIUM] line 8 — service.SubmitOrder(1) runs the code but asserts nothing, so the test passes whether the request is right or not. — Assert that post was called once with "/orders/1/submit" and the expected payload.
  [LOW] line 6 — The name test_checkout doesn't say what behavior it checks. — Rename it, e.g. test_submit_order_posts_to_submit_endpoint.

  Summary

  - Files reviewed: 2
  - Findings: HIGH 1, MEDIUM 3, LOW 5
  - Highest severity: HIGH

  ---

  Reply yes or post to post this exact comment to nebius-academy-templates/python-pr-review-practice, PR #5, or no to leave it unposted.

✻ Churned for 1m 52s · done 3:55 PM

❯ no                                                                                                                                                                                                                      

⏺ Understood. I didn't post the comment to PR #5. The review is still recorded in review_history.md.

✻ Sautéed for 3s · done 3:55 PM

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
❯  
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  Press Ctrl-C again to exit

Resume this session with:
claude --resume 3d07becb-8efb-4196-9642-1861d6a8a950
kirill.matveev@Exness-QH2R70WY2N building-your-python-agent-v2 %                               


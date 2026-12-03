# Practice 4 — actual session evidence

Tool/model/version and date: Claude Code 2.1.333 / claude-sonnet-5-5 / 2026-12-03
Target, mode and head SHA when live: ?

## Recorded conversation and tool events
/review-pr 3                                                                                                                                                                                                            

  Listed 1 directory (ctrl+o to expand)

  Called github 2 times (ctrl+o to expand)

⏺ style-reviewer(Style review PR #3)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ Style reviewer is running; per the skill I'll wait for its result before starting the security reviewer.

✻ Waiting for 1 background agent to finish

› Message from @style-reviewer (ctrl+o to expand)

⏺ security-reviewer(Security review PR #3)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ Agent "Style review PR #3" finished · 12s

⏺ The style review finished with no findings. The security reviewer is running now. The architecture reviewer will start after it, since the skill runs them one at a time.

› Message from @security-reviewer (ctrl+o to expand)

⏺ architecture-reviewer(Architecture review PR #3)
  ⎿  Backgrounded agent (↓ to manage · ctrl+o to expand)

⏺ Agent "Security review PR #3" finished · 6s

⏺ The security reviewer found one HIGH issue: a hardcoded live API key at line 4. The architecture reviewer is running now. I'll put the review together once it finishes.

› Message from @architecture-reviewe… (ctrl+o to expand)

⏺ I reviewed nebius-academy-templates/python-pr-review-practice, PR #3 ("pr-03-payment-apikey"), head SHA efee02b82295098a58b8a053b780281dad1353a4. The full diff came from GitHub: one new file, 11 lines, nothing
  truncated. All three reviewers covered the file.

  The security and architecture reviewers both flagged line 4. It's one root cause, so I merged them into a single HIGH finding that cites both rules. The style reviewer found nothing. The credential value is left out
  of everything below.

  Draft comment:

  ---

  src/payment_service.py

  [HIGH] line 4 — Hardcoded credential: API_KEY is a string literal (value withheld) that looks like a live payment-provider secret key. It isn't loaded from the environment or a config module, so anyone with repo 
  access can read it and it stays in git history. Line 11 passes it to the repository through self.API_KEY. Rules: hardcoded credentials (security); Centralized configuration, ADR-002 (architecture). — Remove the class
  attribute. Load the key from secure runtime configuration (the central config module reading an environment variable, or a secrets manager). Pass it in through the constructor (e.g. api_key: str, stored as 
  self._api_key), or let the injected PaymentRepository own it. Treat the key as exposed: rotate or revoke it with the payment provider and purge it from git history where feasible. Whether the key is still active was 
  not tested.

  Summary
  
  - Files reviewed: 1
  - Findings: HIGH 1, MEDIUM 0, LOW 0
  - Highest severity: HIGH

  ---

  Reply yes or post to post this exact comment to nebius-academy-templates/python-pr-review-practice, PR #3, or no to leave it unposted.

⏺ Agent "Architecture review PR #3" finished · 12s
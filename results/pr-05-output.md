# PR-05 — final-configuration run

Tool/model/version, date, repository/PR/head and trace ID: Claude Code 2.1.333 / claude-sonnet-5-5 / 2026-12-06

## Complete recorded review and declined publication
/review-pr 5                                                                                                                                                                                                            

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

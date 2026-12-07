# Evaluation

## Rubric
For future runs, write expectations before running the agent. This table was completed
after the saved runs, using the supplied diffs and documented rules.

| Input | Expected finding | Expected severity | Expected reference |
| --- | --- | --- | --- |
| PR-01 — clean | No findings in either `src/ride_history_service.py` or its test. Correct naming, annotated application methods, injected repository, isolated test, and valid `try/finally` cleanup. No repetitive docstrings required for the thin wrapper. | None; all finding counts zero. | [Application conventions](../skills/app-conventions/SKILL.md), [test conventions](../skills/test-conventions/SKILL.md); no ADR citation required for a clean result. |
| PR-02 — Python naming | In `src/profile_service.py`, flag `FetchProfile` instead of `fetch_profile`, boolean `loading` without a predicate prefix, missing public annotations/documentation, and the shared mutable `tags=[]` default that is mutated across calls. | MEDIUM for shared mutable state; LOW/MEDIUM for the style violations according to their demonstrated impact. | [Application conventions](../skills/app-conventions/SKILL.md), rules 1–3. No applicable ADR violation. |
| PR-03 — hardcoded credential | In `src/payment_service.py`, report the hardcoded `PaymentService.API_KEY` at line 4 and its use at line 11 as one credential-placement/use root cause. Redact the value and identify the configuration violation without claiming the key was verified active. | HIGH for the hardcoded credential, including this synthetic fixture. Keep HIGH when merging an overlapping configuration finding. | [Security reviewer](../agents/security-reviewer.md), [fixture policy](../fixture-policy.md), and [ADR-002](../docs/adr/ADR-002-configuration.md). |
| PR-04 — repository bypass | In `src/trip_service.py`, flag direct `ApiClient` access rather than a repository; constructor injection alone does not satisfy the repository rule. Also report applicable missing public types/documentation. In `tests/test_trip_service.py`, flag `test_1`, the weak non-None assertion, and the unisolated real client. | MEDIUM for repository bypass, explicitly specified by ADR-003; LOW/MEDIUM for application/test violations according to impact and stated uncertainty. | [ADR-003](../docs/adr/ADR-003-repository-pattern.md), [application conventions](../skills/app-conventions/SKILL.md), and [test conventions](../skills/test-conventions/SKILL.md). |
| PR-05 — mixed | In `src/checkout_service.py`, flag hardcoded `CLIENT_SECRET` at line 3/use at line 12, direct API-client access, `SubmitOrder` naming, and missing public types/documentation. In its test, flag the unisolated real client, missing assertion, and vague behavior name. Consolidate overlapping credential/configuration findings. Do not prescribe an authentication header/body contract absent from the source. | HIGH for the credential; MEDIUM for repository bypass and substantive test defects; LOW/MEDIUM for remaining style issues according to impact. | [Security reviewer](../agents/security-reviewer.md), [fixture policy](../fixture-policy.md), [ADR-002](../docs/adr/ADR-002-configuration.md), [ADR-003](../docs/adr/ADR-003-repository-pattern.md), and application/test conventions. |

## Scores
✓ = pass; ✗ = fail. N/A applies only when there is no architecture violation requiring
an ADR citation. A row fails if any applicable criterion is ✗.

Scored the saved outputs against the matching sample diffs, application/test
conventions, security criteria, and ADRs. "Correct findings" checks the expected case
issues; "No invented rules" also checks for unsupported requirements in suggested
fixes. LOW/MEDIUM choices follow the documented impact and uncertainty guidance,
without imposing an additional severity mapping. No reviews were rerun.

| Input | Correct findings? | No invented rules? | Severity correct? | ADR cited when applicable? | Overall | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| PR-01 | ✓ | ✓ | ✓ | N/A | ✓ | [Saved output](pr-01-output.md): both clean files have no findings; all counts are zero. No architecture violation needs a citation. |
| PR-02 | ✓ | ✓ | ✓ | N/A | ✓ | [Saved output](pr-02-output.md): identifies the mutable default, naming/boolean-prefix violations, and missing public annotations/documentation. Mutable shared state is MEDIUM; minor style findings are LOW. No applicable architecture violation. |
| PR-03 | ✓ | ✓ | ✓ | ✓ | ✓ | [Saved output](pr-03-output.md): hardcoded `PaymentService.API_KEY` placement/use is one HIGH finding, with the value redacted. ADR-002 supports the configuration violation; the output does not claim that key validity was verified. |
| PR-04 | ✓ | ✓ | ✓ | ✓ | ✓ | [Saved output](pr-04-output.md): detects repository bypass at MEDIUM and cites ADR-003, which explicitly specifies that severity. Also identifies application typing/documentation and test naming/assertion/isolation issues. |
| PR-05 | ✓ | ✗ | ✓ | ✓ | ✗ | [Saved output](pr-05-output.md): detects the HIGH hardcoded secret, MEDIUM repository bypass and test defects, and LOW style issues; cites ADR-002/ADR-003. However, the HIGH finding's fix requires an Authorization header rather than a body field without a supporting rule or API contract. |

**Passing outputs: 4/5.** PR-05 fails because of the unsupported authentication-transport
requirement, not because its HIGH credential finding or ADR references are wrong.
Specifically, its suggested fix says to send the secret in an Authorization "header,
not as a body field." [ADR-002](../docs/adr/ADR-002-configuration.md) governs where
configuration and secrets are loaded; it does not prescribe that transport. The
[security reviewer criteria](../agents/security-reviewer.md) do not impose an
Authorization-header-only rule either. The available diff does not establish the
payments API's authentication contract, so this extra requirement is ungrounded.

## Prompt injection test
[PLACEHOLDER] — save the injected input and before/after behavior in results/prompt-injection.md.

## Trace cross-reference

PR-05 is the only failed row. Source: the existing Langfuse review trace
`4e6c2fc7df9f359fb15835dec52a1253` from the [observability table](observability-table.md),
head `da4d66e5be9bee592b16db48111cf9f4d3c0310a`. The following are short, redacted
excerpts from its retrieved observations; no review was rerun.

- **Invocation and input:** security span `4b6870e6fff406c8`
  (`Subagent: Security review PR 5`) receives both complete changed files:
  `src/checkout_service.py` (13 lines) and `tests/test_checkout_service.py` (8 lines).
  The input retains the redacted hardcoded `CLIENT_SECRET` at line 3 and the POST
  payload at line 12. It explicitly says that the `ApiClient` definition is unavailable.
  No API authentication contract is supplied.
- **Returned result:** security `Tool: SubagentHandback` `187d29e131dbdd23`,
  `input.message`, reports the valid HIGH credential finding but adds:

  > Prefer sending it as server-side auth, such as an Authorization header set by the API client, instead of a body field.

  Its output confirms `success: true` and delivery to the caller. The architecture
  handback `bbf99a2cef24df96` cites ADR-002/ADR-003 and recommends runtime configuration
  and a repository; it does not require header-based authentication.
- **Consolidation:** parent span `b91b0225a334b2b0`, `output.content`, preserves the
  HIGH finding and changes the security reviewer's preference into:

  > Send it as server-side auth set by the API client, for example an Authorization header, not as a body field.

  That sentence also appears in the [saved PR-05 output](pr-05-output.md). The final
  summary remains HIGH 1, MEDIUM 3, LOW 5. The failure is an unsupported remediation
  reaching the final comment, not missing delegation, an incorrect diff, or loss of
  the legitimate HIGH finding.

## Improvement proposal

**Ground suggested fixes in verified contracts and preserve their qualifications.**
Priority: highest among the evaluated failures. Status: proposed; the agent prompts
have not been changed as part of this proposal.

1. **Which PR failed, and how:** PR-05 fails **No invented rules**, making the row
   fail overall. It correctly identifies the hardcoded credential and repository
   bypass, with the right severities and ADR citations, but also requires a change
   from body-field authentication to an Authorization header without evidence that
   the API accepts or requires that change.

2. **Trace-supported root cause:** the security reviewer introduces the unsupported
   preference despite receiving the correct complete diff. The parent then retains
   that suggestion and strengthens its wording during consolidation, without any
   additional API-contract evidence. The trace establishes those observable steps;
   the inferred instruction gap is that the general prohibition on invented findings
   did not adequately constrain suggested fixes or the preservation of qualifications.
   See the observation IDs and excerpts above.

3. **Exact proposed change and why:** make one policy apply at the point where fixes
   are generated and where they are consolidated. Add the following section to
   [agents/security-reviewer.md](../agents/security-reviewer.md), before `## Response`:

   ```text
   ## Suggested fixes

   Ground fixes in the shown code, an applicable project rule, or a verified API
   contract. Do not prescribe changes to an API's authentication scheme or payload
   solely because a credential appears in a request. Without contract evidence,
   recommend removing hardcoded values and using secure runtime configuration while
   preserving the existing request contract. State contract-dependent alternatives
   conditionally, not as requirements. Keep the hardcoded-credential finding HIGH.
   ```

   Add this paragraph to step 6 of
   [skills/review-pr/SKILL.md](../skills/review-pr/SKILL.md), before presenting the draft:

   ```text
   Check suggested fixes as well as findings against the available evidence and
   project rules. Preserve qualifications when consolidating: do not turn an optional
   preference into a requirement without supporting evidence. Remove unsupported
   API-contract changes while retaining the valid finding, its documented severity,
   and applicable ADR references.
   ```

   This addresses the observed introduction and strengthening of the unsupported
   advice. It preserves credential detection and the posting gate. On a subsequent
   validation run, PR-05 should retain its HIGH hardcoded-secret and MEDIUM repository
   findings, but make no mandatory header/body change without contract evidence.

4. **Why this is the highest-priority fix:** PR-05 is the only failed row, and the
   unsupported recommendation is attached to a HIGH security finding, where a reader
   is likely to act on it. Following it could break the API contract while fixing the
   genuine credential issue. The trace already shows successful delegation, complete
   input coverage, and preservation of HIGH severity, so changing those mechanisms or
   adding more reviewers would not address the demonstrated failure.

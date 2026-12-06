# Observability table

Captured reviews: PR-01 through PR-05, 2026-12-06. Provider: Langfuse Cloud EU.

Tool version: Claude Code **2.1.337**, read from the five matching local session logs.
Integration/plugin version: `langfuse-observability` **1.2.2**, from the installed plugin
manifest; the observations report Langfuse SDK **4.18.0**.
Model: orchestrator `claude-opus-5-5`; style reviewer `claude-haiku-5-5`; security and
architecture reviewers `claude-sonnet-5-5` (the actual generation model names).

Source: `1796565740944-lf-events-export-cmxbvi5ys00v4ad0e9w0gktiy.json` from `~/Pictures`.
That export contains ten `Conversational Turn` spans, not their LLM observations.
I retrieved all observations for its ten trace IDs through the read-only Langfuse
Observations API v2, including I/O, model, and usage fields, with pagination exhausted.
The queries were bounded to 2026-12-06 13:20–14:10 UTC. No new reviews were run.

Token method: group the exported traces by `pr_number:1` through `pr_number:5` and
include **both turns**: the review and the follow-up declining posting. Deduplicate
observations by `(traceId, id)` and sum `GENERATION.totalUsage` only. Each generation's
`totalUsage` equals `inputUsage + outputUsage`; input usage already includes cache-read
and cache-creation tokens, so those subsets are not added again. The installed hook
merges transcript fragments by `message.id` before emitting generations. This gives
19, 19, 19, 20, and 19 model requests respectively: **96 requests / 2,698,259 tokens**.
No span/tool counters or repeated conversation content are counted as extra requests.

Expense metric: Langfuse-reported **USD `GENERATION.totalCost`**. Compare the sum of
the LLM-call costs directly inside each span; exclude nested subagents from the parent
orchestrator's own-call subtotal. The zero cost on a `SPAN` is not the cost of the LLM
work it contains. Each winning step below is the first-turn `Conversational Turn`
span; its span ID, own-call subtotal, and largest individual LLM call are identified.
Costs are rounded to six decimals after summing unrounded values. Field definitions:
[Langfuse Observations API](https://langfuse.com/docs/api-and-data-platform/features/public-api#field-groups).

| Input | Trace ID(s), review then follow-up | Total tokens | Most expensive span / step | security-reviewer called? |
| --- | --- | --- | --- | --- |
| PR-01 | `eb7105d19269f5ec5df218fed5737402`<br>`8102ae7fede979666060deb4b7df35cb` | 555,193 | Orchestrator / Conversational Turn `89e90d214924a0d4`: 12 LLM calls, **$0.416388**. Largest call `2ea36c1a666d1d6c`: $0.103104. | Yes |
| PR-02 | `7649242546afef5149f974090183747f`<br>`7cb0e8aa2a1b8ed720d4b591535038d7` | 536,014 | Orchestrator / Conversational Turn `0794bc1b0e87e422`: 12 LLM calls, **$0.385254**. Largest call `a48903bb43e3d3bf`: $0.103208. | Yes |
| PR-03 | `d78caf133f92230a6e86c7e6132b3d35`<br>`a7b97e9fc71affab5a0ecccf8940b53d` | 509,469 | Orchestrator / Conversational Turn `aac620e7aba0f44c`: 11 LLM calls, **$0.379313**. Largest call `5f8be10c40ca44be`: $0.103236. | Yes |
| PR-04 | `c4a79e1a5de9dbd6b5f4e2e3c8ee5fed`<br>`a13aaf5ceb958084cc8d493429559fd8` | 564,336 | Orchestrator / Conversational Turn `7048c9c1b02a4570`: 12 LLM calls, **$0.422180**. Largest call `f98726a894daddba`: $0.102932. | Yes |
| PR-05 | `4e6c2fc7df9f359fb15835dec52a1253`<br>`7680047f86571688bfd404d281613eb2` | 533,247 | Orchestrator / Conversational Turn `b91b0225a334b2b0`: 11 LLM calls, **$0.437352**. Largest call `67cf93c776c1a676`: $0.103220. | Yes |

Total LLM cost across both turns of each review: PR-01 **$0.494317**, PR-02 **$0.468608**,
PR-03 **$0.460151**, PR-04 **$0.508022**, PR-05 **$0.526837**; combined **$2.457935**.
PR-04 uses the most tokens; PR-05 costs the most. The most expensive step in every
case is orchestration, not one of the specialist reviewers.

## PR-03 diagnostic
- Security reviewer called: **Yes.** `Tool: Agent` observation `a632325ce04fe39d`
  has `subagent_type: security-reviewer`; its child span is
  `2fd9cc12f8db6fa7` (`Subagent: Security review PR 3`).
- Received the correct PR-03 diff: **Yes.** Its input identifies PR #3, head
  `efee02b82295098a58b8a053b780281dad1353a4`, and the complete 11-line
  `src/payment_service.py` diff, retaining the redacted `API_KEY` assignment at
  line 4 and its use at line 11. Trusted source facts identify the original as a
  hardcoded literal; the reviewer did not need the credential value.
- Returned finding: **HIGH — hardcoded `PaymentService.API_KEY`, line 4**, with its
  use at line 11 treated as the same root cause. The actual report is in
  `Tool: SubagentHandback` observation `74e75747b7520bc8`, field `input.message`.
  Its output confirms successful delivery. The security span contains two LLM calls,
  17,303 tokens, and $0.024291 in LLM cost.
- Finding preserved in final output: **Yes.** The orchestrator's final output on
  span `aac620e7aba0f44c` contains the HIGH line-4 finding and summary
  `HIGH 1, MEDIUM 0, LOW 0`. It merged the architecture reviewer's MEDIUM
  configuration finding into that same root cause, retaining HIGH and ADR-002.
- Supported diagnosis: **No security-finding loss observed.** The security span's
  `output.content` is empty because this run returned its report through the
  `SubagentHandback` tool, rather than a final text response. The handback message,
  delivery acknowledgement, and consolidated output establish that the finding
  reached the parent. An empty span output alone would give the wrong diagnosis.

## Saved span evidence
PR-03 review trace: `d78caf133f92230a6e86c7e6132b3d35`, tag `pr_number:3`.
The following are excerpts from the retrieved observations; ellipses mark omissions.
Credential values are redacted.

**Invocation and input** — `Tool: Agent` `a632325ce04fe39d`; input also recorded on
security span `2fd9cc12f8db6fa7`:

```text
subagent_type: security-reviewer
Target: nebius-academy-templates/python-pr-review-practice, PR #3 ("pr-03-payment-apikey")
Head SHA: efee02b82295098a58b8a053b780281dad1353a4
Requested file scope: all changed files (1 file: src/payment_service.py, added, 11 lines)
...
+++ b/src/payment_service.py
@@ -0,0 +1,11 @@
...
 4 +    API_KEY = "[REDACTED]"
...
11 +        self._payment_repository.charge(amount, token, api_key=self.API_KEY)
...
Line 4: the original was a hardcoded string literal in a live-secret-key format
(prefix `sk-live-` followed by a 32-character hex string). The value is intentionally
redacted; never reproduce it.
```

**Returned finding** — security `Tool: SubagentHandback` `74e75747b7520bc8`,
`input.message`:

```text
[HIGH] line 4 — The class attribute `PaymentService.API_KEY` holds a hardcoded string
literal in live-secret-key format (prefix `sk-live-` plus a 32-character hex string;
value redacted). ... Line 11 passes it to
`self._payment_repository.charge(..., api_key=self.API_KEY)`, so placement (line 4)
and use (line 11) are one root cause. ...
Summary: HIGH 1, MEDIUM 0, LOW 0.
```

The same tool's output acknowledges delivery:

```json
{"success":true,"message":"Report delivered to your caller."}
```

**Consolidated result** — `Conversational Turn` `aac620e7aba0f44c`, `output.content`:

```text
Security and architecture flagged the same root cause (the hardcoded key), so I
merged them into one finding and kept the HIGH severity and the ADR-002 reference.
...
[HIGH] line 4 — PaymentService.API_KEY is a hardcoded string literal in live secret
key format (sk-live- prefix, value redacted). ... It also breaks the Centralized
configuration guideline (ADR-002: Load configuration from the environment). ...
## Summary
- Files reviewed: 1
- Findings: HIGH 1, MEDIUM 0, LOW 0
- Highest severity: HIGH
```

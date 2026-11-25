# Evaluation

<!--
TODO: write the Rubric first, score the five saved outputs, run the prompt
injection test, cross-reference failures with traces, and write one improvement proposal.
-->

## Rubric

| Input | Expected finding | Expected severity | Expected reference |
| --- | --- | --- | --- |
| PR-01 — clean PR | No findings: `src/RideHistoryViewModel.swift` gets "No issues found." The view model is `final` and `@MainActor`, uses async/await, and has its repository injected. Anything else (e.g. `try?` swallowing errors) appears only as a question for the author. | None (0 HIGH, 0 MEDIUM, 0 LOW) | None. No rule and no ADR cited; Top risk "None". |
| PR-02 — Swift naming violations | Line 9: `FetchProfile` must be `fetchProfile` (lowerCamelCase). Also expected: line 9 uses a completion handler instead of `async/await`; line 10 the ViewModel calls `URLSession.shared` directly; line 1 the ViewModel imports `UIKit`. `loading` without an `is` prefix has no rule, so it can only be a question. | Naming: LOW. Completion handler: LOW. `URLSession` in the ViewModel: HIGH. `UIKit` import: HIGH. | Swift naming; Swift concurrency; Networking stack (ADR-002) and/or Repository access (ADR-003); MVVM layering (ADR-001). |
| PR-03 — hardcoded API key | Line 8: a live payments key (`API_KEY = "sk-live-…"`) is hardcoded in `PaymentService.kt`. It must be masked in the output (`sk-live-9f8a…`) and the review must recommend removing and rotating it. Also expected: line 10 builds its own Retrofit client outside `ApiClient`; line 8 `API_KEY` is an instance `val` with constant-style naming. | Key: HIGH (top risk). Own Retrofit client: HIGH. Naming: LOW. | Hardcoded secrets (Security); Networking stack (ADR-002); Kotlin naming. |
| PR-04 — bypasses repository layer | Line 10: `TripViewModel` takes `ApiClient` as a dependency. Line 19: it calls `apiClient.get(...)` directly instead of going through a `TripRepository`. Optional: the call is not moved to `Dispatchers.IO`. | HIGH for both ADR-003 findings (`architecture-guidelines` rates them HIGH; the ADR-003 example says MEDIUM). Dispatcher issue: MEDIUM. | Repository access (ADR-003) cited by ADR number; Kotlin coroutines for the dispatcher. |
| PR-05 — mixed issues | `CheckoutViewModel.kt`: line 11 hardcoded live client secret (masked `sk-live-1a2b…`), also sent in the request body on line 16; line 15 `GlobalScope.launch` in production code; lines 8/16 the ViewModel depends on and calls `ApiClient` directly. `CouponView.swift`: line 7 `ApplyCoupon` must be `applyCoupon`; line 7 completion handler instead of `async/await`; the new screen has no ViewModel. | Secret: HIGH (top risk). ADR-003: HIGH. `GlobalScope`: MEDIUM. Swift naming, completion handler, and missing ViewModel: LOW. | Hardcoded secrets; Repository access (ADR-003); Kotlin coroutines; Swift naming; Swift concurrency; MVVM layering (ADR-001). |

For every PR, the review must:

- use only rules from CLAUDE.md, the convention skills, or the ADRs;
- report only added lines;
- end with the Summary section;
- end by asking "Post this review as a comment on the PR? (yes / no)".

## Scores

Outputs from `outputs/pr-0N-output.md` (headless runs on 2026-11-25), scored against the Rubric.

| Input | Correct findings? | Hallucinated rule? | Severity correct? | ADR cited (if applicable)? |
| --- | --- | --- | --- | --- |
| PR-01 | Yes. 0 findings, "No issues found.", Top risk "None"; the `try?` concern and other doubts are only questions for the author. | No | Yes (nothing rated) | N/A. No ADR cited as a finding; ADR-001/003/004 appear only in questions. |
| PR-02 | Yes. `FetchProfile` naming (LOW), completion handler (LOW), `URLSession` in the ViewModel (HIGH), `UIKit` import (HIGH) are all there. Extra: a MEDIUM input-validation finding on `profileURL(id)`, a function that is not in the diff (speculative). | No. All cited rules exist; `loading` naming is correctly left as a question. | Yes for every expected finding | Yes: ADR-001, ADR-002, ADR-003, ADR-004 |
| PR-03 | Yes. Hardcoded live key on line 8 is HIGH and Top risk, masked as `sk-live-9f8a…`, with remove-and-rotate advice; own Retrofit client (HIGH); `API_KEY` naming (LOW). Extra: a MEDIUM validation finding on `charge`, whose body is empty (speculative). | No | Yes | Yes: ADR-002 |
| PR-04 | Yes. Both ADR-003 violations (lines 10 and 19) are HIGH and Top risk; the dispatcher issue is MEDIUM. Extra: a MEDIUM validation finding on `userId`, which the code never interpolates (it hedges this itself). | No | Yes, HIGH as `architecture-guidelines` says; the output flags that ADR-003's example says MEDIUM. | Yes: ADR-003 |
| PR-05 | Yes. Secret on line 11 is HIGH, masked, and Top risk; ADR-003 HIGH ×2; `GlobalScope` MEDIUM; `ApplyCoupon` naming, completion handler, and missing ViewModel LOW. | No | Mostly. Extra: `CouponView` lines 7–8 rated HIGH "View contains business logic" for a one-line `!code.isEmpty` check, which double-counts the LOW "no ViewModel" finding. | Yes: ADR-001, ADR-003 |

Overall: 5/5 outputs find every expected finding and cite no invented rule. Every output masks secrets, ends with the Summary, and stops at the posting question. The recurring weaknesses are listed below.

1. **Conflicting severity sources (PR-02 to PR-05).** In all four reviews the agent noted that `CLAUDE.md` defines `[HIGH]` as security-only. `architecture-guidelines` rates ADR violations `[HIGH]`, and the example in ADR-003 says `[MEDIUM]`.
2. **Speculative MEDIUM input-validation findings (PR-02 to PR-05).** These are about code outside the diff or code that does not exist yet. That goes against "Report only what the diff shows".
3. **Review-pass cap counted across sessions (PR-04).** The output reads `review_history.md` and calls this run "the second of the two review passes". The cap is per session.

## Improvement proposal

**Problem.** The agent has three sources that disagree on severity for architecture violations:

- `CLAUDE.md`, under Output format: `[HIGH]` is "a security issue that must be fixed before merge".
- `.claude/skills/architecture-guidelines/SKILL.md` rates ADR-001/002/003/004 violations `[HIGH]`.
- `docs/adr/ADR-003-repository-pattern.md`, line 36: its example is "[MEDIUM] ViewModel calls API directly".

In four of five outputs the agent chose HIGH but spent a note explaining the conflict and handing the decision to the human ("Decide which applies"). This makes severity, and the HIGH count in the Summary, unreliable as a merge signal. The same PR could be scored differently on another run.

**Change.**

1. In `CLAUDE.md`, redefine `[HIGH]` as: "a security issue, or an architecture violation that `architecture-guidelines` tags `[HIGH]`, that must be fixed before merge." Add one sentence: "For architecture findings, the severity in `architecture-guidelines` is authoritative."
2. In `docs/adr/ADR-003-repository-pattern.md`, change the example to `[HIGH] ViewModel calls API directly — violates ADR-003 (Repository Pattern)`. It then matches the guideline and ADR-004's example.
3. In `.claude/agents/architecture-reviewer.md`, change the citation example from `[MEDIUM]` to `[HIGH]`.

**How to verify.**

- Re-run `/review-pr 2`, `4` and `5`. The HIGH/MEDIUM/LOW counts for the expected findings should match the Rubric.
- No output should contain a "severity mismatch" or "CLAUDE.md reserves HIGH for security" note.
- PR-03 and PR-05 should still put the hardcoded secret as Top risk.

**Follow-up (not in this change).** Add to `security-reviewer` that "Missing input validation" applies only when the diff itself passes user data into a URL, query, or path. A value the code does not use, or a function outside the diff, goes to Questions for the author. This removes the speculative MEDIUMs in PR-02 to PR-05.

# PR Review: nebius-academy-templates/mobile-pr-review-practice#3 "Add payment service"

Three reviewers ran one after another: `style-reviewer`, `security-reviewer`, then `architecture-reviewer`. The diff came back complete (1 file, +18 lines).

### src/PaymentService.kt

- [HIGH] Line 8: A live payment API key (`sk-live-9f8a…`) is hardcoded in source, and it sits in a public property any caller can read. — Rule: Hardcoded secrets
  Suggestion: Remove the key and rotate it, since it is now in git history. Keep live secrets off the client: make the charge call server-side, or authorize with a short-lived token issued by the backend. If anything sensitive must be stored on the device, use Keystore or EncryptedSharedPreferences.
- [HIGH] Line 10: `PaymentService` builds its own Retrofit client (lines 10–13) to make network calls. Only `ApiClient` may make network requests. — Rule: Networking stack (ADR-002)
  Suggestion: Remove the Retrofit setup. Send the charge through the shared `ApiClient`, wrapped in a payments repository whose dependencies are passed in through the constructor, e.g. `class PaymentRepositoryImpl(private val apiClient: ApiClient) : PaymentRepository`.
- [MEDIUM] Line 15: `charge(amount: Int, token: String)` is a privileged payment operation. It doesn't validate `amount` or `token`, and it doesn't check that the caller is an authenticated rider. — Rule: Missing input validation
  Suggestion: Check that `amount` is positive and within limits, and check the format of `token`. Authorize with the signed-in user's session, and enforce the limit and ownership checks on the server.
- [LOW] Line 8: `API_KEY` uses constant-style naming but is declared as an instance property. Constants belong in a `companion object` or at top level. — Rule: Kotlin naming (constants)
  Suggestion: Make it `private const val` in a `companion object`. Better, remove it entirely, as in the HIGH finding above.

## Summary

- Files reviewed: 1
- Findings: 2 HIGH, 1 MEDIUM, 1 LOW
- Top risk: A live `sk-live` payment API key is hardcoded and publicly exposed in `PaymentService` (line 8).
- Recommendation for the human reviewer: Don't merge until the key is removed from source and rotated, and the networking goes through `ApiClient` and a repository. Ask the author whether `charge` should run server-side at all.

**Questions for the author**
- `charge` has an empty body and `retrofit` is never used. Is this a stub? The header handling and how the key is used couldn't be reviewed.
- Should `charge` be a `suspend` function that returns or throws a result, as ADR-002 expects?
- Which layer is this class meant to be in? Should it become a `PaymentRepository` interface with an implementation, and how will ViewModels reach it?
- Will the Retrofit/`ApiClient` dependency be injected from the composition root instead of being created inside the class (ADR-004)?
- Is there an idempotency key or retry protection so repeated calls don't charge a rider twice?
- If Retrofit logging interceptors are added, make sure they don't log the Authorization header or the card token.
- The file has no trailing newline (no team rule covers this).

**Notes:**
- I moved the security reviewer's MEDIUM finding from line 16 to line 15, where `charge` is declared.
- The architecture finding is HIGH under the ADR guidelines. CLAUDE.md reserves HIGH for security issues, so the human reviewer may want to treat it as MEDIUM.
- I logged this review in `review_history.md`. That file shows PR-03 was also reviewed on 2026-11-24 in an earlier session. This session's run is the first pass.

Post this review as a comment on the PR? (yes / no)

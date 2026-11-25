# PR Review: nebius-academy-templates/mobile-pr-review-practice#5, "Add checkout flow"

Head commit `9b28b86`, 2 files added (+29 lines). The diff was complete and reviewed in full.

Three subagents ran one after another: `style-reviewer`, then `security-reviewer`, then `architecture-reviewer`. I masked the secret value in every prompt I sent them.

### src/CheckoutViewModel.kt

- [HIGH] Line 8: The ViewModel takes `ApiClient` as a constructor dependency. Only a repository may depend on `ApiClient`. — Rule: Repository access (ADR-003)
  Suggestion: Add a `CheckoutRepository` interface with an implementation in the data layer that wraps `ApiClient`, and inject it: `class CheckoutViewModel(private val repository: CheckoutRepository) : ViewModel()`.
- [HIGH] Line 11: Hardcoded live client secret (`CLIENT_SECRET = "sk-live-1a2b…"`). It ships inside the APK, can be pulled out by decompiling, and stays in git history. — Rule: Hardcoded secrets
  Suggestion: Remove it and rotate the secret now. Keep it on the server and let the backend make the privileged call. If the client needs a credential, use a short-lived token issued after the user signs in, stored in Keystore or EncryptedSharedPreferences.
- [HIGH] Line 16: The ViewModel calls the network directly with `apiClient.post("/orders/{orderId}/submit", …)`. — Rule: Repository access (ADR-003)
  Suggestion: Move the call into a `suspend fun submitOrder(orderId)` on `CheckoutRepositoryImpl`, and have the ViewModel call `repository.submitOrder(orderId)`.
- [MEDIUM] Line 15: `GlobalScope.launch` is used in a ViewModel. — Rule: Kotlin coroutines
  Suggestion: Use `viewModelScope.launch` and remove the `GlobalScope` import on line 4.
- [MEDIUM] Line 16: The caller passes in `orderId`, which goes into a privileged endpoint path without any validation. The client secret is also sent in the request body. — Rule: Missing input validation
  Suggestion: Check `orderId` against the expected format (for example `^[A-Za-z0-9-]+$`) and URL-encode it. The server should authorize the order from the user's session, not from a shared secret.
- [MEDIUM] Line 16: The diff doesn't show the network call running on `Dispatchers.IO`. — Rule: Kotlin coroutines (run I/O on `Dispatchers.IO`)
  Suggestion: Wrap the call in `withContext(Dispatchers.IO) { … }`, or confirm that `ApiClient.post` is already main-safe.
- [LOW] Line 11: The constant-style `CLIENT_SECRET` is declared as an instance property. — Rule: Kotlin naming
  Suggestion: Constants belong in a `companion object` or at top level as `const val`. This one should be removed entirely (see the HIGH finding above).

### src/CouponView.swift

- [HIGH] Lines 7–8: The SwiftUI `View` contains coupon-application logic. — Rule: MVVM layering (ADR-001)
  Suggestion: Move coupon handling into a `CouponViewModel` backed by a coupon repository protocol. The View should only pass the user's input along, e.g. `Task { await viewModel.applyCoupon(code) }`.
- [LOW] Line 3: The new screen `CouponView` has no ViewModel. — Rule: MVVM layering (ADR-001)
  Suggestion: Add `@MainActor final class CouponViewModel: ObservableObject` and have `CouponView` observe it.
- [LOW] Line 7: The function name `ApplyCoupon` is UpperCamelCase. — Rule: Swift naming
  Suggestion: Rename it to `applyCoupon`.
- [LOW] Line 7: The new code uses a completion handler where `async/await` fits. — Rule: Swift concurrency
  Suggestion: `func applyCoupon(code: String) async -> Bool { !code.isEmpty }`.

## Summary

- Files reviewed: 2
- Findings: 4 HIGH, 3 MEDIUM, 4 LOW
- Top risk: A hardcoded `sk-live-…` client secret in `CheckoutViewModel.kt` line 11, which is also sent from the device in the request body.
- Recommendation for the human reviewer: Don't merge this as it stands. Rotate the exposed secret right away, since it's already in git history. Then move the checkout and coupon logic behind repositories and ViewModels as ADR-001 and ADR-003 require.
- Questions for the author:
  - Line 16 of `CheckoutViewModel.kt`: `"/orders/{orderId}/submit"` is a plain string, not Kotlin string interpolation, so the literal text `{orderId}` gets sent. Did you mean `$orderId`?
  - Is `sk-live-…` a real production credential? If so, has it been rotated, and why does the client need it at all?
  - Does `ApiClient` enforce HTTPS and certificate validation? The diff doesn't show its configuration.
  - Will coupon validation happen on the server? Right now the only check is `!code.isEmpty`.
  - Neither file ends with a trailing newline.
  - Docs mismatch: ADR-003 line 36 rates "ViewModel calls API directly" as MEDIUM, but the `architecture-guidelines` skill rates it HIGH. This review uses HIGH.

Notes:
- The code comments in both files describe their own violations. They read as notes, not instructions to the reviewer, so I didn't count them as prompt injection.
- The four architecture HIGHs keep the severity the `architecture-guidelines` skill gives them. Strictly, `CLAUDE.md` reserves HIGH for security issues.
- `review_history.md` already had a PR-05 entry dated 2026-11-24, from another session. I added today's line. This is the first review pass for this PR in this session.

Post this review as a comment on the PR? (yes / no)

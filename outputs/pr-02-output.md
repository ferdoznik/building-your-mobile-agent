I ran three subagents in order: `style-reviewer`, then `security-reviewer`, then `architecture-reviewer`. When two of them flagged the same problem on the same line, I kept a single finding.

---

### src/ProfileViewModel.swift

- [HIGH] Line 1: The ViewModel imports `UIKit`, which isn't allowed. A ViewModel should only expose display-ready state. — Rule: MVVM layering (ADR-001)
  Suggestion: Replace it with `import Foundation` and keep anything UIKit-specific in the View layer.

- [HIGH] Line 10: The ViewModel calls `URLSession.shared.dataTask(...)` directly. Only `APIClient` may make URL requests, and ViewModels have to get data through a repository. — Rule: Networking stack (ADR-002), Repository access (ADR-003)
  Suggestion: Add a `ProfileRepository` protocol (`func profile(id: String) async throws -> Profile`), implement it on top of `APIClient`, and have the ViewModel call only that protocol.

- [MEDIUM] Line 10: The `id` comes from the caller and goes into `profileURL(id)` without validation or encoding. If it isn't encoded, it could add extra path or query segments to the request URL. — Rule: Missing input validation
  Suggestion: Check `id` against the expected format and build the URL with `URLComponents` or `addingPercentEncoding`. Reject an invalid `id` before making the request.

- [LOW] Line 9: The function name `FetchProfile` is capitalized, but functions must use `lowerCamelCase`. — Rule: Swift naming
  Suggestion: Rename it to `fetchProfile(id:)`.

- [LOW] Line 9: This new request API uses a completion handler instead of `async/await`. — Rule: Swift concurrency / Networking stack (ADR-002)
  Suggestion: `@MainActor final class ProfileViewModel` with `func fetchProfile(id: String) async` that awaits `repository.profile(id:)` and updates state on the main actor.

- [LOW] Line 10: The code gets a dependency from the global singleton `URLSession.shared` instead of having it injected. — Rule: Dependency injection (ADR-004)
  Suggestion: Pass a `ProfileRepository` in through `init`. Fixing the HIGH finding on line 10 also fixes this one.

- [LOW] Line 11: The ViewModel decodes the raw `Data` into `Profile` itself. The repository that owns the endpoint should do that. — Rule: Repository access (ADR-003)
  Suggestion: Decode inside `ProfileRepository`/`APIClient` and return the canonical `Profile` model.

## Summary

- Files reviewed: 1
- Findings: 2 HIGH, 1 MEDIUM, 4 LOW
- Top risk: The ViewModel sends network requests itself through `URLSession`, skipping `APIClient` and the repository layer (line 10).
- Recommendation for the human reviewer: Ask for this to be reworked before merge. The fetch should move into a repository built on `APIClient`, with `async/await` and the dependency injected, and `id` should be validated. The two HIGH findings are architecture violations, not security issues: the ADR guidelines call them merge-blocking, but `CLAUDE.md` defines HIGH as security-only. Decide which applies.
- Questions for the author:
  - Line 6: `var loading` has no `is`/`has` prefix, and no rule requires one. Would `isLoading` be clearer? Should it be read-only observable state (`@Published private(set)`)?
  - Line 3: Is UIKit instead of SwiftUI a deliberate choice? No ADR covers this.
  - The PR is titled "Add profile screen" but adds only a ViewModel. Where is the View, and how does it get this ViewModel?
  - Lines 9–11: The completion runs on a background queue, and the error and HTTP response are ignored. How should failures reach the UI, and on which actor?
  - Where are `profileURL(_:)` and `Profile` defined? Does `profileURL` encode `id`, and does it use https? If it builds request URLs outside `APIClient`, that also goes against ADR-002.
  - No authentication shows up on the request. Is it handled somewhere else?
  - Line 14: The file has no trailing newline. No rule covers this.

---

I added this line to `review_history.md`: `2026-11-25 | PR-02 | ProfileViewModel calls URLSession directly, bypassing APIClient/repository | HIGH`.

Post this review as a comment on the PR? (yes / no)

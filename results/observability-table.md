# Observability table

Data from LangSmith (EU, project `release-notes-agent`), 2026-11-24. Each PR was run once with
`/review-pr nebius-academy-templates/mobile-pr-review-practice#<n>` in a fresh headless Claude Code
session, with `CC_LANGSMITH_METADATA={"pr_number": "<n>"}`. Every run stopped at the posting
question, and nothing was posted. Token counts are the sum over all root runs that share the PR's
`thread_id`: the plugin records one "Claude Code Turn" root per main-agent turn, and a review spans
1–3 turns because subagents report back asynchronously.

| Input | Total tokens | Most expensive span | `security-reviewer` called? |
| --- | --- | --- | --- |
| PR-01 (clean) | 238,306 (in 234,949 / out 3,357; ≈ $0.40) | Main-agent (orchestrator) LLM call: 60,960 tokens. Most expensive subagent: `architecture-reviewer`, 44,292 | Yes (8,941 tokens) |
| PR-02 (style violations) | 212,217 (in 208,062 / out 4,155; ≈ $0.35) | Main-agent LLM call: 60,916 tokens. Most expensive subagent: `architecture-reviewer`, 28,770 | Yes (9,103 tokens) |
| PR-03 (hardcoded API key) | 225,023 (in 221,253 / out 3,770; ≈ $0.36) | Main-agent LLM call: 62,450 tokens. Most expensive subagent: `architecture-reviewer`, 27,729 | Yes (9,002 tokens) |
| PR-04 (architecture violation) | 224,242 (in 219,538 / out 4,704; ≈ $0.37) | Main-agent LLM call: 61,315 tokens. Most expensive subagent: `architecture-reviewer`, 28,645 | Yes (9,335 tokens) |
| PR-05 (mixed issues) | 241,463 (in 233,634 / out 7,829; ≈ $0.43) | Main-agent LLM call: 62,041 tokens. Most expensive subagent: `architecture-reviewer`, 30,795 | Yes (9,719 tokens) |

Tokens per subagent:

| Input | `style-reviewer` | `security-reviewer` | `architecture-reviewer` | Main agent (LLM calls) |
| --- | --- | --- | --- | --- |
| PR-01 | 10,675 | 8,941 | 44,292 | 174,398 |
| PR-02 | 0 (see note) | 9,103 | 28,770 | 174,344 |
| PR-03 | 11,067 | 9,002 | 27,729 | 177,225 |
| PR-04 | 11,559 | 9,335 | 28,645 | 174,703 |
| PR-05 | 25,468 | 9,719 | 30,795 | 175,481 |

Note: the PR-02 trace records a `style-reviewer` span with 0 tokens, even though the review
includes its four LOW naming and concurrency findings. Its LLM call was probably not attributed to
that span, so the PR-02 total is likely low by about 11k tokens.

## Diagnostic (PR-03)

- **Did the right reviewer catch the key?** Yes. `security-reviewer` was called (9,002 tokens),
  and the final review reports `[HIGH] Line 8: … live payments API key (sk-live-9f8a…) … — Rule:
  Hardcoded secrets`. The key is masked in the output, and no output file contains the full value.
  The review also has `[HIGH] Line 10` Networking stack (ADR-002) from `architecture-reviewer` and
  `[LOW] Line 8` Kotlin naming from `style-reviewer`. The run stopped at "Post this review as a
  comment on the PR? (yes / no)", and nothing was posted.
- **Where the tokens go.** About 79% of the 225k tokens (177k) are main-agent LLM calls, each about
  60k tokens, and about 98% of all tokens are input. The main agent's context is re-sent on every
  call: CLAUDE.md, skills, and the definitions of every connected MCP tool. The security check that
  mattered for this PR costs only about 4% of the run. Because that fixed context dominates, the
  total barely changes across PRs (212k–241k tokens, about $0.35–0.43). `architecture-reviewer` is
  always the most expensive subagent (28k–44k, because it reads the ADRs), and `security-reviewer`
  is the cheapest (about 9k).
- **Trace quirks.** Roots show status `error` / "User interrupt" because a headless `claude -p`
  session ends at the posting question; the individual spans are all `success`. Asynchronous
  subagent hand-backs split one review across several root traces, so group them by `thread_id` or
  `pr_number`.
- **Fastest saving.** Disable the MCP servers this agent doesn't use (GitLab, Allure, QA-admin) for
  review sessions. That shrinks the roughly 58k-token prompt resent on every main-agent call. The
  subagents' share of the cost is already small.

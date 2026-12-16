<!-- pr-story:start -->
## Why

Login requests had no rate limit, so a single IP could try thousands of passwords a minute. This adds a per-IP and per-account limit to `/api/login` without slowing down normal users.

## What changed

- Add a sliding-window rate limiter backed by Redis — `src/middleware/rateLimit.ts`
- Apply it to the login route: 5 attempts per minute per IP, 20 per hour per account — `src/routes/auth.ts`
- Return `429 Too Many Requests` with a `Retry-After` header — `src/routes/auth.ts`
- Tests for the limiter and the login route — `test/rateLimit.test.ts`, `test/auth.test.ts`

## Decisions

| Decision | Alternative considered | Why this one |
|---|---|---|
| Sliding window in Redis | `express-rate-limit` with in-memory store | The app runs on 3 instances; an in-memory store would give each instance its own count. |
| Limit per IP **and** per account | Per IP only | Per-IP alone misses attacks spread across many IPs on one account. |
| Generic error message | "Too many attempts for this email" | Avoids confirming which emails have accounts. |

## Verification

- [x] `npm test` — 148 passed, 0 failed (6 new tests)
- [x] Manual: 6 rapid logins with `curl` → 6th returned `429` with `Retry-After: 52`
- [ ] Not verified: behaviour when Redis is down (the limiter fails open by design, but this was not tested against a real outage)

## Risk and rollback

Users behind a shared office IP could hit the per-IP limit during a busy login window. The limits are in `config/rateLimit.ts` and can be raised without a deploy of new code. Rollback: revert this PR.

## Where to start reviewing

1. `src/middleware/rateLimit.ts` — the core logic; check the window math and the fail-open path.
2. `src/routes/auth.ts` — where the limiter is applied and the 429 response.
3. `test/rateLimit.test.ts` — edge cases at window boundaries.

<details>
<summary>Agent session log</summary>

**Goal given to the agent:** add brute-force protection to the login endpoint that works across all app instances.

**Context read:** `src/routes/auth.ts`, `src/lib/redis.ts`, `docker-compose.yml`, `docs/deploy.md`

**Commands run:**
- `npm test` → 142 passed before the change
- `npm test` → 148 passed after the change
- `curl -X POST localhost:3000/api/login` ×6 → 6th returned 429

**Commits:**
- `a1b2c3d` Add Redis sliding-window rate limiter
- `d4e5f6a` Rate-limit login per IP and per account
- `b7c8d9e` Add rate limiter tests

</details>

<sub>📖 Story written with [PR Story](https://github.com/aminulzisan/claude-code-pr-story) for Claude Code</sub>
<!-- pr-story:end -->

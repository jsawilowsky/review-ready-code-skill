# Edge-Case Checklist

A question bank, not a form. Skip categories that don't apply; a CSS change doesn't
need a concurrency analysis. For each question that *does* apply, the answer should end
up in code (handled), in a test (proven), and, if it isn't obvious, in an annotation
or the Review Guide (explained).

## Contents
1. Inputs and boundaries
2. Defaults and initial state
3. Repetition and idempotency
4. Concurrency and multiple actors
5. Partial failure and recovery
6. Permissions, roles and tenants
7. Time
8. Data evolution and rollout
9. Scale and performance
10. Security and privacy
11. External dependencies
12. Observability
13. Fit with the codebase and mission

---

## 1. Inputs and boundaries
- What's the **minimum** and **maximum** value each input can take? What enforces it
  (type, validation, DB constraint), or is it just hoped for?
- What happens at **zero, empty string, empty list, null/None/undefined, negative**?
- What happens at the max: very long strings, huge lists, numeric overflow, float
  precision, files at the size limit?
- Malformed input: wrong type, bad encoding, unicode/emoji, leading/trailing
  whitespace, mixed case, duplicates in a list?
- Is validation done at the boundary (API/UI) *and* trusted internally, or repeated
  unnecessarily?

## 2. Defaults and initial state
- What is the **starting value** of each new field, flag, counter or setting?
- What does a **brand-new user/account/record** see before any data exists?
- What happens on first run, with an empty database, cold cache, or missing config?
- Is the default safe? (e.g. a new permission flag should default to *deny*.)

## 3. Repetition and idempotency
- **What happens if this runs twice?** With the same input? A second later? A day later?
- Retried HTTP requests, double-submitted forms, double-clicked buttons.
- Message queues delivering at-least-once; webhooks re-sent by the provider.
- Re-running a cron job, backfill, or migration that partially succeeded before.
- Does anything accumulate (duplicate rows, double charges, repeated emails,
  incremented counters)? What's the idempotency key?

## 4. Concurrency and multiple actors
- **Two users act on the same record at the same time.** Who wins? Is the loser told?
- One user does it one way while another does it differently (e.g. one edits while
  another deletes; one uses the mobile app on an old version, one uses the web).
- Read-modify-write races: is there a lock, transaction, optimistic version check, or
  atomic operation?
- Ordering: can events arrive out of order? Does the code assume they won't?
- Same user in two tabs/devices/sessions.

## 5. Partial failure and recovery
- If this **crashes halfway**, what state is left? Half-written rows, a charge without an
  order, a file without its DB record?
- Is the multi-step operation in a transaction? If it spans systems (DB + queue + API),
  what's the compensation or outbox strategy?
- Timeouts: what's the timeout, and what happens after it? Could the operation have
  succeeded on the other side anyway?
- Does a retry after partial failure fix things or make them worse?
- Are errors surfaced to the user/caller, or swallowed?

## 6. Permissions, roles and tenants
- What does each role see and do: anonymous, regular user, admin, service account?
- Can user A read or modify user B's data by changing an ID?
- Multi-tenant: is every query scoped to the tenant?
- What about deactivated, deleted, suspended or not-yet-verified users?

## 7. Time
- Time zones: stored in UTC? Displayed in local time? Does "today" mean the user's
  today or the server's?
- DST transitions, month ends, leap years, Feb 29, year boundaries.
- Expiry and TTLs: what happens exactly at the boundary (`<` vs `<=`)?
- Clock skew between servers; using wall-clock time for ordering.

## 8. Data evolution and rollout
- **Existing records** created before this change: do they have the new field? What's
  their value? Is a backfill needed?
- During deploy, old and new code run side by side. Is the change compatible both ways?
- Can this be **rolled back** safely? Does the migration have a down path, or is it
  intentionally irreversible (and is that called out)?
- Feature flags: behavior with the flag on, off, and flipped mid-session.
- API consumers: is any response shape, status code or error format changing?

## 9. Scale and performance
- What's N in production: 10 rows or 10 million? Does the code assume small N?
- N+1 queries, unbounded `SELECT *`, missing pagination, missing indexes.
- Memory: loading a whole file/table into memory?
- Hot paths: is this called per request, per row, in a loop?

## 10. Security and privacy
- Injection: SQL, shell, HTML/XSS, path traversal, template injection.
- Are secrets, tokens or PII written to logs, errors, analytics or URLs?
- Is user input used in redirects, file paths, or regexes (ReDoS)?
- Authorization checked on the server, not just hidden in the UI?

## 11. External dependencies
- What if the third-party API is down, slow, rate-limited, or returns something
  unexpected?
- Are we relying on undocumented behavior? (Mark it `ASSUMPTION:`.)
- Version pinning; new dependencies added (license, maintenance, size)?

## 12. Observability
- If this breaks in production at 3am, how will someone know? Log, metric, alert?
- Do error messages contain enough context to debug without leaking secrets?

## 13. Fit with the codebase and mission
- Does this change serve the stated goal of the ticket, and nothing beyond it?
- Does it follow existing patterns for errors, data access, naming, config, logging?
  If not, why, and is that called out?
- Does it duplicate something that already exists in the codebase?
- Does it move the architecture toward or away from where the team says it's going?
- Would a reviewer from another team understand *why* this exists from the PR alone?

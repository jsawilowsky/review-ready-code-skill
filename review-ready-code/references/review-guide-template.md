# Review Guide Template

Put this in the PR description. Scale it to the risk: drop sections that don't apply,
and for trivial changes keep only **Summary** and **How to verify**. An empty section
like "Concurrency: N/A" is fine when the reviewer would otherwise wonder.

---

## Template

```markdown
## Summary
<1–3 sentences: what changed and why. Link the ticket.>

## How this fits
<Which goal / product area / architectural direction this serves.
Patterns followed. Any pattern deliberately broken, and why.>

## Risk
**Level:** low | medium | high
**Blast radius:** <who or what is affected if this is wrong>
**Rollback:** <revert is safe | needs X first | irreversible because Y>

## Suggested reading order
1. `path/to/core_file` — <the heart of the change; check X>
2. `path/to/other_file` — <supporting change; skim>
3. `tests/...` — <what's covered>
<Files not listed are mechanical (renames, generated code, imports).>

## Edge cases
| Scenario | Behavior | Handled in | Test |
|---|---|---|---|
| <e.g. request retried> | <e.g. returns existing record, no duplicate> | `file:line` | `test_name` |
| <...> | <...> | <...> | <test name, or **untested**> |

## Limits and defaults
| Value | Min | Max | Default | Enforced by |
|---|---|---|---|---|
| <name> | <...> | <...> | <...> | <validation / DB constraint / type> |

## Not in this PR
- <deliberately excluded item and why / follow-up ticket>

## Where I'm least confident
- <honest list: assumptions not verified, trade-offs, unclear requirements.
  Mirrors the ASSUMPTION: and REVIEW: tags in the code.>

## How to verify
<exact commands, URLs, or click-steps>
```

---

## Filled-in example

```markdown
## Summary
Adds per-user daily export limits (default 10/day) to stop the bulk-export abuse in
OPS-812. Exceeding the limit returns 429 with a `Retry-After` header.

## How this fits
Part of the Q4 "abuse hardening" goal. Uses the existing `RateLimiter` in
`core/limits.py` (same as login throttling) rather than a new mechanism. One
deviation: limits reset at UTC midnight instead of a rolling window, because Support
needs to tell customers a fixed reset time. Flagged with REVIEW: in the code.

## Risk
**Level:** medium. Could block legitimate heavy users.
**Blast radius:** export endpoint only; no other endpoints touched.
**Rollback:** safe to revert; the counter table is additive and unused after revert.

## Suggested reading order
1. `exports/views.py` — the 429 path and header; check the limit is checked *before*
   the export job is queued.
2. `core/limits.py` — new `daily_bucket()` helper; check the UTC boundary math.
3. `tests/test_export_limits.py` — 7 cases listed below.
`migrations/0091_*` is generated.

## Edge cases
| Scenario | Behavior | Handled in | Test |
|---|---|---|---|
| 10th export | allowed | `views.py:48` | `test_tenth_allowed` |
| 11th export | 429, Retry-After = seconds to UTC midnight | `views.py:52` | `test_eleventh_blocked` |
| Two exports at once at count=9 | exactly one succeeds (atomic `UPDATE ... WHERE count < limit`) | `limits.py:71` | `test_concurrent_at_limit` |
| Export job fails after counting | count is **not** refunded | `views.py:60` | **untested** |
| Admin user | exempt | `views.py:44` | `test_admin_exempt` |
| User exports across UTC midnight | new day's bucket | `limits.py:30` | `test_midnight_rollover` |
| Existing users (no counter row) | treated as 0 | `limits.py:65` | `test_no_row_is_zero` |

## Limits and defaults
| Value | Min | Max | Default | Enforced by |
|---|---|---|---|---|
| `EXPORT_DAILY_LIMIT` | 1 | 1000 | 10 | settings validator |
| per-user count | 0 | limit | 0 | DB CHECK + atomic update |

## Not in this PR
- Per-organization limits (OPS-815).
- UI messaging; the frontend shows the generic 429 toast for now.

## Where I'm least confident
- Failed jobs still use up a slot. Simpler, but a flaky export backend could lock
  users out. Want a second opinion.
- ASSUMPTION: no service accounts use this endpoint. I grepped and found none, but
  couldn't check external integrations.

## How to verify
`pytest tests/test_export_limits.py -v`
Manual: set `EXPORT_DAILY_LIMIT=2`, export three times from the UI, expect a 429 on
the third.
```

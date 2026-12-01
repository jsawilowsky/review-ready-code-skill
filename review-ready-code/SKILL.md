---
name: review-ready-code
description: Write code that a busy senior reviewer can verify quickly. Adds targeted, scannable comments on edge cases, invariants, limits, idempotency and concurrency, writes a structured Review Guide for the PR description, and checks that the change fits the project's goals and architecture. Use this whenever writing or changing code in a team or enterprise codebase that a human will review — features, bug fixes, refactors, migrations, PRs, commits — even if the user only says "implement X", "fix this bug", "open a PR" or "get this ready for review" and never mentions reviewers or comments.
---

# Review-Ready Code

## Why this skill exists

AI lets engineers produce far more code than before, but every change still needs a
human reviewer, usually a senior engineer. Reviewer attention is now the bottleneck.
Reviewers get tired because for each change they must *rebuild* the author's thinking:
what is this for, what could go wrong, what happens if it runs twice, what did the
author consider and what did they skip.

You already did that thinking while writing the code. This skill is about **handing it
over** so the reviewer can *check* your reasoning instead of rebuilding it.

The guiding rule: **the reviewer should be verifying, not reconstructing.**

Two traps to avoid:

- **Volume is not clarity.** A comment on every line hides the three that matter.
  Put explanation where the risk is and leave simple code alone.
- **Reassurance is not evidence.** "This handles all edge cases" is worthless, and
  dangerous if it's wrong: it trains reviewers to trust AI comments they shouldn't.
  Every claim should be specific and checkable, ideally pointing to a test.

## Workflow

### 1. Understand the mission before writing code

Before changing anything, find out why the change exists and how it fits in:

- Read the ticket or request, plus the project's `CLAUDE.md` / `AGENTS.md` / `README`,
  architecture notes or ADRs, and the code next to what you'll change.
- Write the intent in one sentence: *"This change lets X do Y so that Z."*
- Note which existing patterns you're following (error handling, naming, data access,
  logging). If you have to break one, that's a decision the reviewer needs to see. Say
  so explicitly; don't let them find it.
- If you can't connect the change to a goal, or it seems to work against the project's
  direction, ask before building. Catching a misfit now costs much less than catching it
  in review.

### 2. Interrogate the change for edge cases

Go through `references/edge-case-checklist.md` and answer the questions that apply.
The core ones:

- **Run twice?** Retries, double-clicks, replayed messages, a re-run job or migration.
- **Two actors at once?** Two users on the same record, different roles or tenants,
  one user doing it one way while another does it differently.
- **Limits?** The smallest and largest value this can take, what the default or
  starting value is, and what happens at zero, empty, null, negative or huge values.
- **Fails halfway?** A crash between step 2 and step 3, a timeout, a partial write.
  What state is left behind, and does a retry fix it or make it worse?
- **Old data and rollout?** Existing records missing the new field, mixed versions
  during deploy, rollback.

For each relevant case, **handle it in code, test it, and only then explain it**, in
that order. A comment is not a substitute for handling a case.

### 3. Add targeted in-code annotations

Use a small fixed set of tags so reviewers can scan or grep for them. Consistency
matters more than coverage: a reviewer who knows `ASSUMPTION:` always means "check
this" can jump straight to the risky parts.

| Tag | Use it for |
|---|---|
| `EDGE:` | A specific edge case and how this code handles it |
| `INVARIANT:` | Something that must always be true here, and what enforces it |
| `RANGE:` | Min / max / default of a value and why those bounds hold |
| `IDEMPOTENT:` | What happens if this runs more than once |
| `CONCURRENCY:` | What happens with simultaneous callers, and what prevents races |
| `FAILURE:` | What state is left if this fails partway, and how it recovers |
| `ASSUMPTION:` | Something you believe but did not verify. **The reviewer should check these.** |
| `REVIEW:` | An explicit request for human judgment (trade-off, unclear requirement) |

`ASSUMPTION:` and `REVIEW:` are the most valuable tags because they show exactly where
your confidence is low. Use them honestly. A reviewer who sees two `ASSUMPTION:` tags
knows where to spend five minutes. One who sees none has to treat everything as
suspect.

**Where to annotate:** money, auth/permissions, data deletion or mutation, migrations,
concurrency, external calls, caching, anything with retries, and any code where the
obvious reading is wrong. **Where not to:** simple getters, plain mapping code, or
anything a competent engineer understands at a glance.

**How to write them:** explain the *why* and the *what-if*, not the *what*. The code
already says what it does.

```python
# Bad: narrates the code, tells the reviewer nothing new
# Loop over orders and add up totals
total = sum(o.amount_cents for o in orders)

# Good: answers the questions the reviewer would otherwise stop and ask
# RANGE: amount_cents is int >= 0 (DB CHECK constraint, migrations/0042).
#   Max realistic total ~10^9 cents; Python int can't overflow. JS clients
#   receive it as a string (see serializers.py) to avoid 2^53 precision loss.
# EDGE: empty `orders` -> 0, which callers treat as "nothing owed" (test_totals_empty).
total = sum(o.amount_cents for o in orders)
```

```ts
// IDEMPOTENT: keyed on (userId, invoiceId) with a unique index, so a retried
//   webhook hits the conflict path and returns the existing charge instead
//   of charging twice. Covered by charge.test.ts "duplicate webhook".
// CONCURRENCY: two simultaneous deliveries -> one INSERT wins, the other
//   gets the unique violation and takes the same conflict path.
// ASSUMPTION: Stripe never reuses an event id across accounts. Not verified;
//   if false, the key needs accountId too.
```

Point to the test that proves each claim wherever you can. A claim with a test
reference takes seconds to verify; a claim without one takes minutes.

### 4. Write a Review Guide for the PR description

The PR description is where reviewers start, so put the big picture there. Use the
template in `references/review-guide-template.md`. Its key parts:

- **Intent and fit:** what the change does, why, and how it fits the project's goals and
  existing architecture (including any pattern you broke and why).
- **Risk and blast radius:** what breaks, and for whom, if this is wrong.
- **Suggested reading order:** which files to read first and what to look for in each.
  This alone cuts a lot of the cost of switching between projects.
- **Edge-case table:** scenario → behavior → where handled → test.
- **Limits and defaults:** key values with min / max / default.
- **Not done / out of scope:** what you deliberately left out, so the reviewer doesn't
  wonder whether you forgot it.
- **Where I'm least confident:** the honest short list. This tells the reviewer where to
  spend their attention.
- **How to verify:** exact commands or steps.

**Match the guide to the risk.** A one-line typo fix gets a one-line summary. A payment
flow change gets the full template. A long guide on a trivial change wastes the time
this skill is meant to save.

If you're not opening a PR (e.g. the user just wants code), put a short version of the
guide in your reply instead, and offer the full one when they commit.

### 5. Self-review as the reviewer before handing off

Re-read the whole diff as a tired senior engineer seeing it cold:

- Is every annotation **true** for the code as it stands now? Comments written early
  often go stale during later edits. Fix or delete them.
- Does every "handled" claim have a test, or is it marked untested?
  Never say a case is handled or tested if it isn't. Write `ASSUMPTION:` or
  "untested" instead.
- Is there anything a reviewer would stop and ask about that the guide doesn't answer?
- Is the diff reviewable in one sitting? If it's well over ~400 changed lines or mixes
  unrelated concerns (refactor + feature + formatting), propose splitting it. Small,
  single-purpose changes are the biggest reviewer-time saver there is.
- Is there unrelated churn (reformatting, renames, drive-by changes) that inflates the
  diff? Remove it or move it to its own change.

## Respect the team's conventions

If the repository already has a PR template, comment style, or annotation tags,
use those and fit this skill's content into them. Don't impose a second format.
If the team's config (`CLAUDE.md`, `AGENTS.md`, etc.) changes the tag names or
template, theirs wins.

## Reference files

- `references/edge-case-checklist.md`: the full question bank, by category. Read it
  during step 2 for any non-trivial change.
- `references/review-guide-template.md`: the PR Review Guide template with a filled-in
  example. Read it during step 4.

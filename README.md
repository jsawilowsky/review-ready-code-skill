# review-ready-code-skill

Better code commits to help reviewers survive the tidal wave of AI code pushes.


An AI coding skill that makes AI-generated code **faster for senior engineers to review**.

## The problem

AI lets teams write code much faster than before, but every change still needs a human
reviewer (in 2026 Q4), and that's usually the same few senior engineers. They spend their days
switching between projects, rebuilding each author's reasoning from scratch: *What is
this for? What if it runs twice? What if two users hit it at once? What's the max
value? What did they consider and what did they miss?* It's exhausting, and it leaves
no time for deeper work.

## The idea

The AI already did that thinking when it wrote the code. This skill makes it **hand the
thinking over** in a form reviewers can check quickly:

- **Mission first:** states the intent and how the change fits the project's goals and
  architecture before writing code.
- **Edge-case interrogation:** runs through a checklist covering run-twice /
  idempotency, concurrency, multiple users and roles, min/max/default values, partial
  failure, time zones, old data, rollout and rollback, security.
- **Scannable in-code tags** (`EDGE:`, `RANGE:`, `IDEMPOTENT:`, `CONCURRENCY:`,
  `FAILURE:`, `INVARIANT:`, `ASSUMPTION:`, `REVIEW:`), only on risky code, each pointing
  to the test that proves it. Reviewers can jump straight to the `ASSUMPTION:` and
  `REVIEW:` tags.
- **A Review Guide in every PR:** risk and blast radius, suggested file reading order,
  an edge-case table, limits and defaults, what's out of scope, and **where the AI is
  least confident**.
- **Honesty rules:** no "handles all edge cases" reassurance. Anything untested gets
  marked untested.
- **Right-sized:** a typo fix gets one line; a payments change gets the full guide.
  Large mixed diffs get a suggestion to split them.

## What's in this repo

```
review-ready-code/              <- the skill (upload or copy this folder)
  SKILL.md
  references/
    edge-case-checklist.md
    review-guide-template.md
extras/
  pull_request_template.md      <- drop into .github/ so humans use the same format
  AGENTS-snippet.md             <- condensed rules for non-Claude AI tools
```

## Install

**Claude Code, for one repo (recommended for teams):** commit the skill into the repo
so everyone gets it:
```bash
mkdir -p .claude/skills && cp -r review-ready-code .claude/skills/
```

**Claude Code, for just you:**
```bash
mkdir -p ~/.claude/skills && cp -r review-ready-code ~/.claude/skills/
```

**Claude.ai / Claude apps:** zip the `review-ready-code` folder and upload it in your
Skills settings. Org admins can share it with the whole organization.

**Other AI tools (Cursor, Copilot, Codex, etc.):** paste `extras/AGENTS-snippet.md` into
`AGENTS.md`, `.cursor/rules`, or `.github/copilot-instructions.md`.

**PR template:** copy `extras/pull_request_template.md` to
`.github/pull_request_template.md` so human-written PRs use the same structure and
reviewers see one consistent format.

## Customizing

Teams should adapt it:

- Rename tags to match existing conventions (the skill defers to repo conventions).
- Add domain-specific checks to `edge-case-checklist.md` (e.g. HIPAA fields, currency
  rounding rules, multi-region data residency).
- Point the "mission" step at your real sources of truth: ADRs, product docs, an
  `ARCHITECTURE.md`.

## What it doesn't replace

It doesn't replace human review. It makes review faster. It also works best alongside
small, single-purpose PRs, clear ownership, and good test coverage. Encourage reviewers
to spot-check a few claims each time: if the AI's claims stay accurate, trust grows;
if not, you'll catch it early.

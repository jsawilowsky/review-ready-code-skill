# Review-ready code (paste into AGENTS.md, CLAUDE.md, .cursor/rules, or .github/copilot-instructions.md)

For AI tools that don't support skills. This is the condensed version of the
`review-ready-code` skill.

---

## Writing review-ready code

Reviewer time is our bottleneck. Write code so a senior reviewer can **verify** your
reasoning instead of **reconstructing** it.

1. **Start from the mission.** Before coding, state the change's intent in one sentence
   and how it fits the project's goals and existing patterns. Call out any pattern you
   deliberately break.
2. **Interrogate edge cases.** What if it runs twice? Two users at once? Fails halfway?
   What are the min / max / default values? What about existing data, rollout and
   rollback? Handle each case in code, test it, then explain it.
3. **Annotate risky code with these tags** (and leave simple code alone):
   `EDGE:` `INVARIANT:` `RANGE:` `IDEMPOTENT:` `CONCURRENCY:` `FAILURE:`
   `ASSUMPTION:` (unverified, reviewer should check) `REVIEW:` (needs human judgment).
   Explain why and what-if, not what. Point to the test that proves the claim.
4. **Write a Review Guide in the PR description:** summary, how it fits, risk and
   rollback, suggested file reading order, an edge-case table (scenario → behavior →
   where → test), limits and defaults, what's out of scope, where you're least
   confident, how to verify. Scale it to the risk.
5. **Self-review cold before handoff.** Every comment still true? Every "handled" claim
   tested or marked untested? Diff small and single-purpose (split if > ~400 lines)?

Never claim something is handled or tested when it isn't. Honest `ASSUMPTION:` tags are
worth more than confident prose.

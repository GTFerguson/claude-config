---
name: airplai-review-extended
description: "Gary's default for AirPLAi code and PR reviews, repeat or dry clean passes and pre-PR self-review. Skip explicit foundation-only reviews."
---

# Extended AirPLAi review

Follow the workspace `.agents/skills/airplai-review-foundation/SKILL.md` and its
links, giving the target repository contract precedence. If unavailable, report
the gap. Apply [airplai-cv-perception](../airplai-cv-perception/SKILL.md) once
for affected perception paths. Stay read-only unless assigned implementation.
A review or repeat pass Gary asks for on his own open PR or uncommitted work
is an implementation assignment: fix the material findings, verify them and
push to that PR.

## Challenge the change

Choose relevant questions and fold the evidence into the foundation review.

- Does the original failure still occur for another caller, saved configuration
  or retry? Check the user's intended outcome and remaining manual steps.
- What happens without an optional input or if a dependency changes between
  validation and use? Can valid work resume after rejection?
- Could the existing owner do this more simply? Challenge new dependencies,
  abstractions, speculative compatibility, dead branches, misleading comments
  and duplicated configuration. Identify concrete costs and respect agreed tradeoffs.
- Which tests would pass with broken code because a fixture supplies the answer,
  hides missing evidence or bypasses the producer?
- What becomes active after an ordinary rollout and the next rebuild? Check
  registration, defaults, recovery and recurring compute or latency costs.

## Independent challenge

For substantial changes spanning contracts, choose one high-risk assumption.
Prefer the invariant that, if wrong, exceeds a limit, loses work or corrupts
data. On repeat passes prefer an overlooked boundary. When authorized and available,
give one fresh-context, read-only reviewer the question, constraints and relevant
artifacts. For PRs supply pinned base and head revisions. For uncommitted work
supply the worktree, HEAD, scoped staged and unstaged diffs and relevant untracked
file contents. Exclude unrelated edits and prior conclusions. Ask for a concrete
counterexample or supporting evidence only. Exclude further delegation and a
second full review. Otherwise test the assumption yourself and disclose the
lack of independence.

The primary reviewer owns the complete review, checks the evidence and reconciles
prior findings in one report.

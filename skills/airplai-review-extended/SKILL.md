---
name: airplai-review-extended
description: "Gary's personal default for AirPLAi code and PR reviews, another pass, dry clean passes and pre-PR self-review. Extends the company foundation with independent challenges to scope, evidence, complexity and rollout. Skip for explicit foundation-only reviews."
---

# Extended AirPLAi review

Read the AirPLAi workspace `.agents/skills/airplai-review-foundation/SKILL.md`
and follow its linked instructions, applying the target repository contract first.
If unavailable, identify the missing dependency and limit claims accordingly.
Use [airplai-cv-perception](../airplai-cv-perception/SKILL.md) once for affected
perception paths. Keep review-only work read-only. Self-review does not expand
the implementation assignment.

## Challenge the change

Scale these checks to the risk. Use the existing verification matrix and findings
format. Keep one evidence record across the review.

1. Derive success from the request, handoff, ticket and accepted tradeoffs before
   relying on the PR narrative. Replay the original failure through to the actual
   user or operator outcome. Identify any remaining manual step.
2. Try to break the same invariant through another caller, saved state, retry or
   configuration. Remove an optional input. Change a dependency between validation
   and use. Check both rejection and recovery with valid inputs.
3. Try removing each substantial new dependency, special case, abstraction or
   duplicated mechanism. Find the existing owner and compare the simpler path.
   Look for unused branches, misleading commentary, speculative compatibility
   and duplicated configuration. Identify the concrete cost or defect before
   raising a finding. Preserve required compatibility and accepted scope.
4. Challenge the tests. Identify what would still pass with broken code. Check
   whether fixtures supply the answer, bypass a producer or conceal missing
   inputs. Seek a failing-before and passing-after example at the consumer.
5. Follow an ordinary rollout and the next rebuild. Check effective defaults,
   existing data, version skew, registration, activation, recovery and recurring
   compute or latency. Distinguish observed costs from estimates and unknowns.

## Fresh scrutiny and synthesis

For substantial changes crossing contracts, use an independent read-only reviewer
with fresh context when delegation is authorized and available. Supply the request,
scope, constraints, pinned revisions and primary artifacts. Withhold earlier
conclusions until reconciliation. Ask for counterexamples and evidence. The
independent reviewer must not delegate further. Otherwise perform a separate
counterexample pass yourself and disclose the limit on independence.

Reconcile against earlier findings and the combined diff. On repeat passes choose
a neglected failure class or integration boundary. Verify counterevidence before
reporting. Consolidate by root cause under repository severities. Lead with material
findings, then briefly cover previous findings, verified outcomes, checks and gaps.
Keep speculative questions separate. Avoid scores, quotas and empty checklist rows.

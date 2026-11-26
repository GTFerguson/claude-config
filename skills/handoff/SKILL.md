---
name: handoff
description: Maintain the existing workstream handoff, or create one for independently executable unfinished work, so a later session can resume without duplicating owners. Use when asked to hand off, resume later or prepare a resumption prompt.
---

# Session Handoff

Read and follow `~/.claude/rules/handoff-maintenance.md` and the project's board/index contract. The maintained shared rule owns discovery, updates, consolidation and retirement; do not copy it into the brief.

## Find and refresh the execution owner

Search the board/index and existing handoffs by ticket, capability and checkout before choosing a filename. Update the existing owner across review, implementation and rollout sessions. Create `docs/plans/handoff/<workstream>.md` only for independent remaining work, and register it in the index/board in the same change. Use the project's equivalent location or metadata when specified.

Write from evidence established in the session. Check current local changes, branch/head and board before writing; refresh external state only when needed for a current claim and allowed. Never infer provider liveness or acceptance from old receipts. Reread changed files before replacement so another session's work survives.

## Keep the brief useful for the next action

Use the sections that apply, scaled to the work:

```markdown
---
title: <Remaining workstream goal>
created: <Original creation date>
updated: <Date current execution state changed>
status: <Project's current execution state>
---

# <Remaining workstream goal>

## Where we are

<Current implementation, merge/rollout and acceptance boundaries, each dated where needed. Link governing plan and result owners.>

## Checkout and evidence

<Exact worktree, branch/head/PR and source locations; distinguish local source from remote readback. Link immutable experiment/results receipts rather than copying their tables.>

## Next actions

<Ordered concrete steps, current blockers and existing scoped authority. Apply current project permissions; a handoff is not a new grant or revocation.>

## Recovery and pending approvals

<Only exact operation/artifact identities, commands and constraints needed to recover safely. Preserve pending draft wording, destination, metadata, shown time and approval state.>

## Completed context

<Optional compact stub of shipped decisions needed for remaining work, with source/contracts/evidence links. No session-by-session history.>
```

Keep current summary/next steps authoritative throughout the file. Remove superseded tasks and closed drafts when resolving them; do not append a newer banner above contradictory instructions. Do not paste shared rules, full published draft prose, generic tool warnings, unrelated dirty-file lists or copied architecture into the handoff. Keep unique unresolved obligations and recovery details even when brevity needs to give way to correctness.

Before ending, reconcile the affected board/index and incoming links, run the project's lifecycle checker, and commit the completed increment when project rules require it. When a subtask finishes, transfer remaining obligations to the canonical owner and retire its duplicate handoff; do not wait for the entire parent feature to ship.

## Direct handoff response

When the user's requested deliverable is only a resumption brief, return its absolute path in a fenced block. When handoff maintenance is part of a wider task, report the task outcome, validation and commit normally.

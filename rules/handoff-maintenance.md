# Maintain One Handoff Per Workstream

Handoffs hold current execution and recovery state, not session transcripts. During ordinary work, update the existing owner when a next action, branch/PR state, acceptance gap or pending draft changes; do not wait for a handoff command or a periodic plan audit.

## Choose the owner before writing

Read the project's board/index and search existing handoffs by ticket, capability and checkout. Reuse the canonical owner, including when a new session does review, debugging, benchmarking or rollout for that stream. A different session, phase, model or PR review is not by itself a new workstream. Create a separate handoff only for independently executable remaining scope; record the boundary and owner in the index/board. Follow the project's metadata and validation contract when present.

## Distinguish active execution from retained scope

An unfinished acceptance item, backlog ticket or built-but-undelivered document is not evidence of active work. Keep a handoff for explicitly resumed execution or a concrete delivery gate currently being pursued; identify external waits honestly. Put dormant resumption/recovery notes in the existing plan, result or deliverable owner and link that destination from the board. Do not create an archive of renamed handoffs. On resumption, use that owner and transfer execution ownership if a new active handoff is justified, so the same ticket never acquires two competing records. A source audit or document rewrite must not make a stream appear active.

## Replace current state instead of appending history

Keep one current summary and next-action list. A merge, accepted result, completed review or changed decision replaces every superseded operative instruction in that file, including old pending-draft claims. Compress useful shipped context to a short stub linked to actual source/contracts/evidence. Retain rejected approaches only when they prevent a concrete repeated mistake. Do not accumulate per-session diaries, full published draft text, copied rules or old inventories of unrelated dirty files.

Use evidence already established during the task; refresh volatile checkout/PR/operation state before asserting it is current. Label verification scope and dates separately: source checked, ticket read back, provider observed and consumer accepted are different claims. A historical PID, queued job or successful build does not establish current liveness or product acceptance.

## Retire duplicate execution records without losing work

A completed review or implementation slice does not need its own handoff until every parent acceptance item finishes. Move its unique open obligations, pending approvals and recovery/evidence pointers into the remaining execution owner, then remove the duplicate and rewrite active incoming links and board/index entries in the same change. Preserve exact pending publication wording, destinations, metadata and approval state; moving it does not authorize publication. Inspect current files immediately before replacement to preserve concurrent updates.

Retire a whole stream only when remaining work and durable knowledge are accounted for. Source implementation, merge, rollout and quality acceptance are separate states; never erase an unfinished gate by marking it shipped. Existing architecture/reference/plan owners stay canonical; follow the invoked plan audit's graduation policy rather than creating overlapping documentation.

## Before returning completed work

Reconcile the affected handoff, board/index and active links; run any project lifecycle checker. Each remaining action has one execution owner, and each pending draft has one current location. Apply established commit and publication authority. Link this rule from a handoff skill or project entrypoint when needed; never paste an operating contract into each handoff.

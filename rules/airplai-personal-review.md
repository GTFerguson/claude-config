# Gary's personal AirPLAi defaults

Within AirPLAi, use [airplai-review-extended](../skills/airplai-review-extended/SKILL.md)
for code or PR review, including “review this”, “another pass”, dry or clean passes
and pre-PR self-review. Resolve short requests from the active task. An explicit
`$airplai-review-foundation` alone selects the original review without personal additions.

Unless Gary asks for a dry or read-only pass, treat review of his own open PR
or uncommitted work as an implementation assignment. Fix and verify material
findings. Push verified fixes only to the existing PR when authorized.

When AirPLAi CV design, debugging, implementation or review affects perception
components, evidence, graph integration or Scene consumers, load
[airplai-cv-perception](../skills/airplai-cv-perception/SKILL.md) once before
choosing an approach. Skip it for unrelated admin, styling and deployment-only
changes. Respect explicit skill choices. Ordinary coding does not start a review.

Read every changed source file in full. When a diff is too large to hold at once
(roughly 1,500 changed source lines or more), review it in increments:

1. Before reading, list the changed files and group them into chunks by subsystem,
   in the order the repository's review contract gives (contracts first, then logic,
   persistence, tools, tests, documentation). Write the chunk list to a findings
   file in the session scratchpad, with the base and head revisions.
2. Review one chunk at a time. Read its files completely, with the callers and
   tests needed to trace its behavior. Record each finding in the file when it is
   verified, with its priority, location, trigger and evidence, then mark the chunk
   done. Record clean areas and open questions too.
   Then post a short checkpoint in chat: the chunk just finished, its findings in a
   line each, what it cleared, and how many chunks remain. Keep working without
   waiting for a reply; if Gary responds, fold his direction into the remaining
   chunks and the findings file.
3. Continue until every chunk is marked done. Independent chunks may go to read-only
   reviewers in parallel; verify what they report before recording it.
4. Build the report from the findings file, re-ranked across chunks. Unread changed
   source is not a reportable limit; only Gary can scope a file out.

These AirPLAi skills link sibling skills by relative path (`../code-review/SKILL.md`,
`../airplai-cv/SKILL.md`). Here they are installed alone, so resolve those links
against `/home/gary/.codex/skills/`, not the loaded skill's base directory. That
folder holds every installed AirPLAi skill, and its `code-review` and
`airplai-coding-standards` carry the personal PR verification step that the
Agent OS copies omit. `code-review` there is the skill Claude lists as
`airplai-review-foundation`; never substitute Claude Code's built-in `/code-review`.

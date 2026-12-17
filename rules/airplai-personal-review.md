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
(roughly 1,500 changed source lines or more), review it in increments, kept in a
markdown review file: `/home/gary/projects/airplai/.local/reviews/<target>.md`
(for example `pr-1801.md`). It is Gary's window on the review while it runs and
the record to work from, instead of recalling details from the conversation.

1. Before reading, create the file and give Gary its full path once. Record the
   target, base and head revisions, and the changed files grouped into chunks by
   subsystem, in the order the repository's review contract gives (contracts
   first, then logic, persistence, tools, tests, documentation).
2. Review one chunk at a time. Read its files completely, with the callers and
   tests needed to trace its behavior. Record each finding in the file as soon as
   it is verified, with its priority, location, trigger and evidence. When the
   chunk is finished, record what it cleared and its open questions, and mark it
   done. Keep working; if Gary comments, apply his direction to the remaining
   chunks and note it in the file.
3. Before each chunk and before reporting, reread the file rather than relying on
   memory of earlier chunks. Independent chunks may go to read-only reviewers in
   parallel; verify what they report before recording it.
4. When every chunk is done, build the report from the file, re-ranked across
   chunks. Unread changed source is not a reportable limit; only Gary can scope a
   file out.
5. The file is untracked scratch, never committed. Deleting it is part of finishing
   the review: once the review comment is posted (or, for Gary's own work, the
   fixes are pushed) and nothing in it is still open, remove it and say so.

These AirPLAi skills link sibling skills by relative path (`../code-review/SKILL.md`,
`../airplai-cv/SKILL.md`). Here they are installed alone, so resolve those links
against `/home/gary/.codex/skills/`, not the loaded skill's base directory. That
folder holds every installed AirPLAi skill, and its `code-review` and
`airplai-coding-standards` carry the personal PR verification step that the
Agent OS copies omit. `code-review` there is the skill Claude lists as
`airplai-review-foundation`; never substitute Claude Code's built-in `/code-review`.

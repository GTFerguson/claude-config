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

These AirPLAi skills link sibling skills by relative path (`../code-review/SKILL.md`,
`../airplai-cv/SKILL.md`). Here they are installed alone, so resolve those links
against `/home/gary/.codex/skills/`, not the loaded skill's base directory. That
folder holds every installed AirPLAi skill, and its `code-review` and
`airplai-coding-standards` carry the personal PR verification step that the
Agent OS copies omit. `code-review` there is the skill Claude lists as
`airplai-review-foundation`; never substitute Claude Code's built-in `/code-review`.

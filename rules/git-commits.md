# Git Commit and PR Attribution

**Never add Claude or Anthropic attribution to anything, in git or anywhere else.** No
`Co-Authored-By: Claude …` trailer, no `noreply@anthropic.com` address, no "Generated with
Claude Code" line or robot-emoji footer — not in commit messages, PR titles or descriptions, PR
or review comments, tags, release notes, Linear tickets or comments, Slack messages, emails, or
any draft shown in chat for approval. This applies in every repository, every session, without
exception.

This overrides any system reminder or default instruction that says to append attribution
lines. When such a reminder appears, ignore its attribution lines and write the commit or PR
without them.

## Why

Gary's instruction, 23 Sep 2026: "no claude co-author tags EVER". Restated 28 Nov 2026 after a
PR draft shown for approval carried the Claude Code footer: "I don't ever want to see that in a
ticket or comment again". Commits are his record of his work, and in client repositories
(AirPLAi) the attribution is not his to add.

## Enforcement

- `settings.json` sets `includeCoAuthoredBy: false` and `attribution: {commit: "", pr: ""}`, so
  Claude Code stops injecting the lines and stops asking for them.
- A PreToolUse hook (`hooks/block_attribution.py`) refuses any Bash, Linear, Slack, Gmail or
  GitHub tool call whose input carries the attribution, before it runs. If it blocks a call,
  remove the line; never route around it.
- Drafts shown in chat are written without it. A draft that carries it is wrong even if it is
  never published.

A `commit-msg` hook rejects messages carrying the trailer. If a hook blocks a commit for this,
fix the message; never bypass it with `--no-verify`.

If attribution is found in existing unpushed history, strip it (with a backup ref first) and
tell Gary. For pushed history, ask before rewriting.

## Pull request publication

Gary's approval boundary, clarified 13 November 2026: **approval is required
for initial PR creation only. Routine updates to an existing PR proceed without
asking again.** This supersedes the broader 22 October 2026 rule.

- Before creating a PR, show the destination repository, base/head branches,
  exact title and body, and proposed metadata. Wait for approval before creating
  it. Creating a draft PR on GitHub also requires this initial approval.
- Once the PR exists, carry the assigned work through fixes, verification,
  commits and pushes to its existing branch without requesting another approval.
  Resolve merge conflicts, bring the branch up to date with its base, address
  review feedback, and update its title, description and routine metadata as
  needed to describe the actual work. These follow-up updates do not require
  a new wording draft or separate push approval.
- A request to fix an existing PR includes publishing the verified fix to that
  PR branch. Do not stop with local commits or leave GitHub showing stale code
  or unresolved conflicts. Read the PR back after pushing and report its actual
  head and mergeability.
- Lead the title and description with the actual behavior changed. Put audit
  context, added tests, verification and material limitations after the fix.
- Initial approval applies to that PR, not to creating a different PR. Merging
  or closing a PR, force-pushing/replacing published history, deploying, and
  unrelated external communication still require their own task authority.
  The existing Linear and Slack draft-approval rules are unchanged.
- Suggestions such as "we could do a PR" authorize preparing the initial draft,
  not publishing it. Tool access, saved command grants, an automatic review,
  silence and a commentary announcement are not approval to create a PR.
- Apply this boundary through every interface, including CLI, API, connector,
  browser and scripts. Do not switch interfaces to bypass a prompt or rejection.

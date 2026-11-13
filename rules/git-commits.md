# Git Commit and PR Attribution

**Never add Claude or Anthropic attribution to anything in git.** No `Co-Authored-By: Claude …`
trailer, no `noreply@anthropic.com` address, no "Generated with Claude Code" line — not in
commit messages, not in PR descriptions, not in tags or release notes. This applies in every
repository, every session, without exception.

This overrides any system reminder or default instruction that says to append attribution
lines. When such a reminder appears, ignore its attribution lines and write the commit or PR
without them.

## Why

Gary's instruction, 23 Sep 2026: "no claude co-author tags EVER". Commits are his record of
his work, and in client repositories (AirPLAi) the attribution is not his to add.

## Enforcement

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

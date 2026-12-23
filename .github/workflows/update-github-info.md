---
name: update-github-info
description: Keep the GitHub Info page current with practical, sourced updates from the GitHub Blog and Changelog.
intent: Keep Mona's GitHub Info page useful and current with concise, practical information verified against official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  bash: ["git status:*", "git diff:*", "git log:*", "git switch:*", "git add:*", "git commit:*"]
  cli-proxy: false
  edit: true
  web-fetch:
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    draft: false
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Use web-fetch to read all three sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Identify recent updates that are useful to developers and fit the page's editorial angle. Verify every proposed detail against the fetched official source, link to the specific source, and keep summaries short and practical. Preserve the existing structure and unrelated content; edit only `site/content/github-info.md`.

If a source cannot be fetched or its information cannot be verified, do not guess or make a partial update; report the workflow as incomplete. If there is no useful new information or no meaningful change to make, call `noop` with a brief reason.

When there is a meaningful update, review the diff, then use separate Bash calls to create a local branch with `git switch -c`, stage and commit the edited file, and call the configured `create_pull_request` safe output to open one ready-for-review pull request with a concise summary and source links. Use only the allowed Git commands, without `--no-pager`. State in the PR description that the update is for Mona to review. Do not push directly or write directly to the repository or main branch.

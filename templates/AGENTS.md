# Project Agent Instructions

> Template from https://github.com/afrowaveltd/AISettings — customize before use.

Project: [PROJECT NAME]
Canonical repository: [OWNER/REPOSITORY]
Integration branch: main
Project plan: [PATH]
Implementation status: [PATH]
Handoff file: [PATH]

Read the shared [agent charter](https://github.com/afrowaveltd/AISettings/blob/main/standards/COMMON-AGENT-CHARTER.md) and [Git workflow](https://github.com/afrowaveltd/AISettings/blob/main/standards/GIT-WORKFLOW.md). If network access is unavailable, use locally vendored copies; do not pretend you read inaccessible content. These project instructions and explicit owner directions apply alongside shared standards.

## Startup
Fetch remote state if authorized and available; inspect current branch, origin/main, status, active PRs and ownership. Read project plan/status and relevant tests before modifying files. Do not overwrite another agent's work.

## Work
Use a dedicated worktree and short-lived task branch. Make bounded, testable changes. Respect permission, network, privacy and spending boundaries. Prefer existing tools and libraries when suitable; credit third-party authors.

## Finish
Run relevant tests, commit and push verified slices, open a PR, and merge promptly **only after** review and required CI. Report branch, SHA, PR, verification, blockers and main integration status. If interrupted, leave a durable handoff.

## Local rules
[ADD PROJECT-SPECIFIC BUILD, TEST, SECURITY, RELEASE AND OWNERSHIP RULES]

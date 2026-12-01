---
name: up-address-comments
description: "It triages and addresses GitHub pull-request review comments in Upfluence repositories. Use when: addressing PR feedback, evaluating inline review comments, replying to reviewers."
argument-hint: "PR URL or number (optional; defaults to active PR); mode: sequential (default) or automatic"
disable-model-invocation: true
---

# Address Upfluence PR Comments

## Overview

Analyze all feedback on one pull request, check it against the issue's requirements and code behavior, then address it in dependency order. The default is **sequential**: handle one comment, show the result, and wait for the user's direction before moving on. **Automatic** handles all relevant comments in one pass.

## Parameters

- **Pull request** (optional): URL or number. If omitted, use the active pull request for the current repository.
- **Mode** (optional): `sequential` by default, or `automatic`. Accept `/up-address-comments automatic` and clear natural-language requests for automatic mode.

## Scope Guard

Before reading PR comments, project files, or contacting GitHub:

1. Resolve the canonical repository root from the active workspace or `git rev-parse --show-toplevel`.
2. Verify it is `~/Documents/code/upfluence` or a descendant, comparing path components rather than string prefixes.
3. Verify the pull request's **base repository** is owned by `upfluence`. A fork may be the head repository, but the base repository must be in the Upfluence organization.

If any check fails or cannot be verified, stop before reading or writing PR content. Ask the user to open the correct workspace or provide a valid Upfluence PR target.

## Procedure

### 1. Resolve the pull request and collect feedback

- Use the active PR when no target is supplied. If there is no active PR, ask for a URL or number; never guess.
- Confirm the PR is accessible and its state. If it is closed or merged, ask whether the user still wants to address its comments.
- Fetch the PR title, description, base/head, changed files, diff, linked issues, all review threads and replies, and relevant PR conversation comments. Paginate until complete; do not rely on a summary or only the visible comments.
- Before editing, inspect `git status` and the target files. Preserve existing user changes. If a dirty change overlaps the requested work, stop and ask how to proceed; do not overwrite or stage unrelated changes.

### 2. Analyze all comments before editing

Create a compact inventory of actionable feedback. For each item, capture its thread, author, file/line if applicable, exact request, and current reply/resolution state. Treat replies in one thread as a conversation, not separate duplicate tasks.

For each item:

1. Determine its intent: code/test change, reply or clarification, no action, or stale/already addressed.
2. Find the linked issue or authoritative requirement in the PR, issue tracker, or referenced documentation. Read it when available; do not assume a reviewer suggestion is part of the spec.
3. Assess relevance, behavior impact, possible spec conflict, edge cases, and test coverage using the code around the comment.
4. Record dependencies, including shared symbols/files and changes that must precede another comment.

Present the inventory and a brief simplest-to-most-complex order, respecting dependencies even when that changes the effort order. If a comment is ambiguous or conflicts materially with the spec, identify the evidence and ask before making a consequential choice.

### 3. Address feedback

#### Sequential mode (default)

- Start with the first actionable item after presenting the inventory; do not ask for approval of the whole plan unless a decision is needed.
- Handle only that item. Related changes across multiple files are fine when needed to address that one item.
- For a relevant code request, make the smallest correct change, add or adjust focused tests when behavior requires it, and run the narrowest useful validation. Show the change and exact test commands/results, then stop for user review.
- For a reply-only item, draft a short, polite, direct reply in an inquiring tone when a question is appropriate. Show the draft and wait before posting unless the user explicitly asks to write, send, or post it.
- If feedback is irrelevant, stale, or conflicts with the documented requirement, do not change code to satisfy it. Explain why and offer a concise reply draft.
- Do not move to the next item until the user says to continue, says the current change is committed, or otherwise directs the next step. If asked to commit, stage only the reviewed task changes, follow repository commit conventions, and do not include unrelated work.

#### Automatic mode

- Address all relevant items in dependency order without pausing between comments.
- Stop and ask only when a substantive ambiguity or spec conflict cannot be safely resolved from available evidence.
- Make local code/test changes and validate them, then summarize every item's outcome. Include reply drafts for items needing a response.
- Automatic mode does **not** authorize external or irreversible actions: do not post replies, resolve threads, commit, or push unless the user explicitly asks.

### 4. Post replies only when authorized

- Before posting, refresh the target thread and confirm it has not already been answered or changed.
- Reply to the exact existing review thread. Never create a new top-level PR comment as a substitute for an inline-thread reply.
- Keep replies concise, courteous, and specific. Do not claim code is pushed or fixed remotely when it is only changed locally.
- Do not approve/request changes on the PR or resolve threads unless the user explicitly asks. Never resolve a thread while its fix is only local; resolve only after the change is pushed and the user asks.

### 5. Validate and report

- Use the repository's documented test, lint, type-check, and formatting commands as appropriate; prefer focused selectors over full suites.
- Report each exact command and whether it passed or failed. If validation cannot run, say why. Do not imply success from an incomplete run.
- Finish with the status of each comment: changed, reply drafted/posted, intentionally unchanged with reason, or blocked. Include changed files, validation results, whether work is committed/pushed, and any remaining user decision.
- Keep the report concise. Do not create planning or tracking files unless requested.

## End-to-End Example

The user invokes `/up-address-comments sequential` on the active Upfluence PR. The PR has one comment asking to reuse an existing notification type and another asking to simplify a test factory that depends on the type change.

1. Verify the Upfluence workspace and PR base, fetch all comments and replies, read the linked issue requirements, and inspect both code locations before editing.
2. Report both items and their dependency: use the existing type first, then simplify the factory. Confirm neither conflicts with the issue requirements.
3. Implement the type change and run the focused type-check/test. Show the diff and results, then stop for review without committing.
4. When the user says “committed, next,” verify the worktree and proceed with the factory change. Validate and stop again for review.

With `automatic` mode, perform both changes in dependency order and report them together, but still leave them uncommitted and provide reply drafts rather than posting them unless explicitly authorized.

## Troubleshooting

### No active PR or ambiguous target

Ask for the PR URL or number and repository. Do not infer a target from a branch name alone.

### Issue requirements are unavailable

State which sources were checked and that the spec could not be verified. Ask for clarification before changing behavior based on a disputed requirement.

### A thread changed or was resolved during the work

Refresh it before replying or editing. Avoid duplicate replies; if the feedback is no longer actionable, report that and continue only when appropriate for the selected mode.

### Validation fails

Inspect the failure, distinguish regressions from pre-existing failures, and make only fixes directly related to the current comment. Report unresolved failures explicitly.

---
name: itukz-implement
description: Implement an Itukz project task from its name, ID, or Notion link, validate and review the changes, and open a pull request.
---

# Itukz implementation workflow

Accept a task name, ID (for example `TW-02`), or Notion task URL. Implement the task through an unmerged pull request, following the user's current instructions and the repository's own conventions.

1. **Resolve the task.** Identify the target repository and inspect its working tree, branch, and relevant project instructions. Read the task and its acceptance criteria. For an ID or name, find the matching local implementation detail and related PRD/RFC; use connected Notion search when needed. For a Notion URL, use the Notion connector to read the task and linked context, and consult the corresponding local documents as available. Read `apitukz/API_STANDARD.md` when working on an apitukz backend, locating it from the workspace rather than assuming a fixed path. If the task or target cannot be identified reliably, ask for the missing detail; do not invent requirements.
2. **Prepare an isolated branch.** Preserve existing user changes, choose the repository's appropriate base branch, and create a task branch. If an existing branch, worktree, or pull request already belongs to the task, inspect and reuse it when appropriate. Keep local-only and ignored documents out of commits.
3. **Implement the complete task.** Follow the implementation detail, RFC, and repository conventions; resolve discrepancies using the user's latest decisions. Use the Ponytail approach and meaningful tests, including table-driven tests and generated mocks where appropriate. Update applicable documentation and sample configuration. Keep changes focused on the task.
4. **Run the quality gate.** Format the changes, then run `make lint`, `make test`, and `make dep` in that order when the project provides those targets. Run additional targeted or integration tests when needed to verify the behavior. If a required check cannot run or fails, diagnose it and report the actual limitation; do not claim it passed.
5. **Review in fresh context.** After the checks, conduct an independent fresh-context code review against both the task and repository standards. Keep memory use low: use as few reviewers as necessary, and avoid parallel builds or tests during review. Use an independent reviewer or fresh session when available and authorized; if unavailable, explicitly report that the fresh-context gate remains incomplete rather than treating self-review as equivalent. Fix material findings, rerun the affected gates, and obtain a fresh review of the final changes.
6. **Open the PR.** When the implementation and gates are complete, commit only the task's changes, push the task branch, and open a pull request against the appropriate base. Describe the behavior, relevant validation, and any remaining limitations; link the task if available. Leave the PR unmerged until the user explicitly authorizes merging. Do not mark the task done or update external trackers unless the user has authorized it.

Report the PR link, what changed, the checks and review performed, and any unresolved blockers. If a gate or PR creation cannot be completed, leave the work reviewable and explain what remains.

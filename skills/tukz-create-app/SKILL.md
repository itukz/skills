---
name: tukz-create-app
description: Build a new application from an initial idea through Grill Me, product and technical docs, approved implementation, local review, testing, and a pull request. Use for greenfield application work or to resume this workflow in its project repository.
---

# Create an application

Use the user's invocation to start or resume the workflow. Follow the target repository's instructions. Resolve the target repository and base branch before editing files. Start a new working branch from the appropriate base. In an empty repository, use the initial working branch and flag the missing PR base. Reuse the working branch when resuming.

For decisions with clear alternatives, use the client's structured choice prompt when available. Put the recommended option first and allow a free-text answer where appropriate. Otherwise, present numbered options in chat. Use free text for open-ended questions. Wait whenever the next action depends on the user's answer. A recommended option is a suggestion until the user chooses it.

## 1. Grill the idea

Load AI Hero's `/grill-me` skill and follow its handoff to `grilling`. If the client cannot dispatch `/grill-me` directly, read its installed instructions and run its `grilling` dependency in the current conversation. If a dependency is missing, use the upstream instructions linked by AI Hero or report that they are unavailable. Keep the interview and its handoff to the PRD in the same conversation.

Explore the problem, users, main workflows, MVP boundaries, and success criteria. Ask questions in dependency order and recommend an answer for each clear choice. Confirm the shared understanding with the user. Record unresolved assumptions and settle any that would materially change the MVP before drafting the PRD.

Source: https://www.aihero.dev/skills-grill-me

## 2. Write `docs/prd.md`

Use the eight sections under **Core Sections Explained** in the reference below. Put acceptance criteria under Product Requirements. Keep unresolved assumptions visible. Use the Post-Launch Plan to describe how the product will be evaluated after launch.

1. Executive Summary
2. Background & Context
3. Goals & Success Criteria
4. User Personas & Use Cases
5. Product Requirements
6. Non-Functional Requirements
7. Dependencies & Risks
8. Post-Launch Plan

Source: https://github.com/ugur10/prd-template#core-sections-explained

## 3. Choose the stack and write `docs/tech_spec.md`

Ask the user to choose between **Latest stable Laravel (recommended)** and **Custom stack**. For Laravel, verify the stable release against official Laravel sources at execution time and record the concrete version. For a custom stack, ask the user to enter their preferred technologies. Carry forward a stack the user has already explicitly selected.

Map the PRD requirements to the relevant architecture, data model, interfaces, workflows, and verification approach. Record constraints and decisions that affect the implementation.

## 4. Agree on the design and create small plans

For an application with a UI, ask whether the user wants to use a recommendation or provide a design or reference. Describe the recommended workflow and primary screens so the user can make a concrete choice. Record the agreed direction in the technical spec before finalizing the plans.

Create small, ordered files under `docs/plans/`, such as `001-project-setup.md` and `002-create-order.md`. Give each plan a target, linked requirements, dependencies, steps, and an observable verification result. List the plans in `docs/plans/README.md` with their status and the next action. Note a pending decision or approval so the workflow can resume from disk.

## 5. Complete and audit the documents

- Write `README.md` with the application's purpose, users, and setup and run instructions as they become available.
- Write `CONTEXT.md` with domain terms, actors, main workflows, business rules, and constraints that future developers need.
- Use `docs/adr/` for decisions and changes. Every plan that changes the project must add or update an ADR covering what changed, why, its impact, and the plan link. Group related changes in one entry. Link superseded decisions when applicable.

Cross-check the PRD, technical spec, plans, and domain context. Verify that every MVP acceptance criterion has an implementation plan and a verification method. Fix inconsistencies the agreed decisions resolve. Ask the user about remaining decisions that affect scope, design, or plan dependencies.

Present the audited docs and ask **Execute now** or **Read the docs first**. Implement only after the user explicitly approves execution. If they request doc changes, revise and re-audit the affected documents. For a resumed invocation, read the existing docs and plan index, then continue from the first unfinished step. If execution approval is still pending, keep that checkpoint in place.

## 6. Execute plans in order

Implement and verify one plan before moving to the next. Update its status, the index, and its required ADR with the same change. Update `README.md` and `CONTEXT.md` when the change affects their contents. If implementation requires a material change to agreed scope, stack, or design, update the affected docs and confirm the change with the user before continuing that work.

## 7. Review locally and run the selected final test

Run the repository's relevant local checks and review the diff against the PRD, technical spec, and repository standards. Fix blocking findings and rerun the affected checks.

Once local review passes, ask **Manual testing** or **Automated E2E testing**. For manual testing, run the acceptance scenarios locally and ask the user to perform only interactions that require them. For E2E testing, reuse or add coverage for the main user flows and run it locally. Exercise a UI through the UI or an API-only application through its API. Record which scenarios passed, failed, or remain unverified. Fix failures and rerun the affected checks. Resolve missing verification for required flows before opening a PR.

## 8. Push and open a pull request

After review and the selected final test pass, confirm the remote and base are available. Commit the scoped changes, push the working branch, and open a pull request to the appropriate base. Use the `pr` skill for the body when available, and include the verification results. If publication is blocked, preserve the verified local branch and report the specific blocker. Finish by reporting the PR link and checks. Merge and deployment are separate workflows.

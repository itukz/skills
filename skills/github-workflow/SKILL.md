---
name: github-workflow
description: Create or adjust GitHub Actions PR checks and a manual GHCR production image build for an Itukz application, adapting commands and images to its stack.
---

# GitHub workflow

Set up an application's GitHub Actions workflows following the portfolio's delivery pattern. Adapt the implementation to the actual project and the user's answers; the portfolio's Astro commands and static Nginx image are examples, not defaults for every stack.

## Inspect and decide

1. Identify the target application repository. Inspect its instructions, default branch, existing workflows, build and package files, lockfiles, runtime versions, Dockerfiles, test and lint configuration, environment requirements and documentation. Identify components in a monorepo and preserve existing user changes. Ask for the repo or component when ambiguous.
2. Summarize the detected stack and the actual commands available. Ask the user which lint/format/type checks and tests to run on pull requests, including whether integration tests or external services are wanted. Offer the detected choices and an option to omit checks; accept user-provided commands and verify they are appropriate. Do not invent commands or silently install a linter or test suite. If build-time configuration or a domain is required, ask for the intended non-secret values or their source; do not hard-code a domain by analogy with another app.
3. Use the chosen checks in the production build too, before publishing the image. Confirm the image target and any build inputs that cannot be derived reliably. For multiple independently deployed components, establish the image mapping rather than assuming a single image.

## Implement

Create a branch from the appropriate current base in accordance with repository instructions. Make focused changes and update the application's README with triggers, required configuration, image location, and how to run the workflows.

- Use `.github/workflows/pull-request.yaml` for automatic PR checks and `.github/workflows/build-production.yaml` for the manually triggered production build, unless the user or repository conventions specify otherwise. Avoid duplicate existing workflows and preserve other unrelated automation.
- The production workflow uses `workflow_dispatch`, restricts execution to the intended production branch (normally `main`), and uses `run-name: ${{ github.ref_name }} Pipeline - Triggered by ${{ github.actor }}`. Run selected project checks before building and publishing.
- Publish to GHCR using the repository's `GITHUB_TOKEN` with minimal job permissions, an immutable source commit SHA tag and OCI source/revision labels. Emit the image reference and, if available, its digest in the workflow output or logs so `manifest-deploy` can verify the build. Preserve existing package visibility and report whether private package access has been verified.
- Choose the image build for the real runtime: static frontend output can be served by Nginx, but server-rendered applications, Go services and other backends need their own runnable image, build artifacts, dependencies and ports. Respect existing Dockerfiles and deployment constraints; add or adjust one only as needed. Never bake secrets into the image or logs.
- PR checks use read-only repository permissions and do not publish images or deploy. The manual image build publishes only; deployment remains the separate manifest workflow.

## Validate and hand off

Validate workflow syntax and expressions, run the selected checks locally when feasible, and build or smoke-test the image when the environment supports it. Report exact results and any skipped checks, external services or credentials still needed; do not claim GitHub Actions or registry access was tested without evidence. Follow repository instructions for committing and opening a PR. Do not merge, dispatch a production build, change package visibility or deploy unless the user explicitly asks for that action.

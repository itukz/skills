---
name: manifest-deploy
description: Prepare a new deployment or redeployment in the Itukz manifest repository from a successful application build, then open a pull request. Use when asked to create or update deployment manifests from a build pipeline; do not run the actual deployment.
---

# Manifest deployment

Prepare a reviewable PR in `itukz/manifest-deploy`. The application build and manifest deployment are separate: this skill changes the manifest repository and opens a PR; merging and running a deployment require separate user instructions.

## Select the operation

Unless already specified, ask the user to choose:

1. **New Deployment**
2. **Redeployment**

For **New Deployment**, ask for the project name, then the deployment type: **BE**, **FE**, or **Fullstack**. Ask for the domain or domains and the successful application build pipeline link. If a fullstack deployment uses separate BE and FE images, collect the build link and domain for each as needed.

For **Redeployment**, initially ask only for the successful application build pipeline link. Derive the project and deployment type from the build repository and existing manifest. Ask a targeted question only when they cannot be determined uniquely or a required image is missing.

## Inspect the build and repository

1. Locate the existing local checkout of `itukz/manifest-deploy`, or clone it if needed. Read its `AGENTS.md`, README, PR template, and relevant project manifests and workflow conventions. If the repository does not exist or is inaccessible, explain the blocker; do not invent a repository structure or create a remote repository without an authorized request.
2. Inspect the linked GitHub Actions run and its source workflow. Confirm it completed successfully and identify the source repository, exact source commit, published container image reference, and relevant successful build/push job. The commit SHA is a Git commit, not necessarily the image digest. Verify the image or its publication from registry metadata, workflow outputs, artifacts, or logs; never guess an image name, tag, or digest. Preserve private repository and package visibility. If the run failed, is still running, or publication cannot be established, request the missing successful build or evidence before changing manifests.
3. For a new deployment, follow the existing BE or FE pattern under the project directory (`<project>/be` or `<project>/fe`). For a fullstack deployment, use the project directory itself as the root, without an extra `fullstack` level; organize any BE and FE resources according to the repository's existing conventions. Include the chosen domain or domains in the appropriate ingress configuration. Add the project to the manual deployment workflow's project choices, removing `no-project-yet` when adding the first project. Do not claim that an ingress creates a DNS record; account for the existing DNS and TLS mechanism.
4. For a redeployment, change the existing project's relevant image references to those verified from the build. Preserve its domain and unrelated configuration unless the user requests changes. If one build produces multiple required service images, verify each before updating it. For workloads using private GHCR images, reference the repository's existing image pull secret without committing credentials.

## Branch, validate, and open the PR

Start a new branch from the repository's current default branch, normally `main`. Preserve unrelated working-tree changes; use a separate worktree or checkout if necessary. Use lowercase, Git-safe project names and the user's configured local time (Asia/Jakarta unless otherwise specified) for `yyyymmdd-hhmm`:

```text
New Deployment: deploy/new/<project>/<be|fe|fullstack>/yyyymmdd-hhmm
Redeployment:   deploy/<project>/<be|fe|fullstack>/yyyymmdd-hhmm
```

If the exact branch already exists, do not overwrite it; wait for the next minute and use that timestamp. Limit changes to the selected project and its project-selector entry, follow repository instructions, and run the relevant manifest validation and repository checks. Do not apply manifests to a live cluster as part of validation. Keep secrets and credentials out of Git.

Commit and push the branch, then open a PR against the default branch. Follow the repository PR template and applicable PR-writing skill. Describe the project and deployment type, the image reference and source commit, the build pipeline link, domain changes for new deployments, and checks performed. For redeployments, show the previous and new image references. Report any prerequisites or validation limitations. Return the PR link and stop; do not merge the PR or trigger deployment.

# AGENTS.md

## Project overview

This repository contains the public GitHub profile README for `justinmstuart` and its own copy of the `.github/workflows/require-owner-review.yml` owner-review gate (each repository has a separate copy; this is not a reusable workflow). Changes are primarily documentation edits to `README.md`; there is no application build or test suite.

## Repository map

- `README.md`: profile introduction, featured projects, toolbox icons, and contact links.
- `.github/workflows/require-owner-review.yml`: owner-review gate for external pull requests.

## Setup and development commands

No build or dependency installation is required. From the repository root:

```bash
git diff --check
git diff
```

Review `README.md` in rendered form (or inspect the Markdown) to verify links, headings, emoji, and layout.

## Coding conventions and safeguards

- Keep project names, descriptions, and links accurate and consistent with the featured repositories.
- Verify external links still resolve when changing them, and keep contact details current.
- Keep the existing profile tone and Markdown structure; avoid unrelated formatting churn or generated files.
- Do not commit credentials, local tooling files, or unrelated assets.
- Changes to `.github/workflows/require-owner-review.yml` should stay consistent with the copies in the other repositories and preserve the owner-review behavior.
- Keep edits concise and focused on the requested profile or workflow change.

## Adversarial review workflow

Self-review is not sufficient. Before finishing any change:

1. Run `git diff --check` and review the full diff.
2. Spawn one or more fresh adversarial reviewer subagent(s) with the diff, changed files, and issue context. Ask them to try to break the change: inaccurate project descriptions, broken or stale links, typos, Markdown rendering problems, workflow security or logic issues, regressions, and unintended edits.
3. Address every finding, or explicitly document why a finding is not applicable or is out of scope.
4. Rerun `git diff --check` after making fixes.
5. Do not report the change as complete until the adversarial review is finished and its findings are resolved or documented.

## Contribution checklist

Before submitting a change:

1. Review the diff for unrelated edits, broken links, and local files.
2. Confirm the profile and workflow descriptions remain accurate.
3. Run `git diff --check`.
4. Complete the adversarial review workflow above.
5. Use concise conventional commit messages, such as `docs: add agent instructions` or `docs: refresh profile projects`.
6. Reference the relevant GitHub issue in the pull request. External pull requests require approval from `@justinmstuart` under `.github/workflows/require-owner-review.yml`.

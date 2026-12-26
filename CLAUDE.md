# .github: default community health files for this account

A public repository that holds the files GitHub shows by default in repositories that have none of their own (issue templates and `SECURITY.md`).
This follows GitHub's documentation, "Creating a default community health file". `LICENSE` is not a default file and applies to this repository only.

## Files and their source

| File | Source of truth | How to update |
|---|---|---|
| `.github/ISSUE_TEMPLATE/{feature,bug,research,human}.md`, `config.yml` | The owner's private template set (this repository holds a copy) | Export the English templates with `tm issue export --lang en <dir>` and copy `<dir>/.github/ISSUE_TEMPLATE/` here. Do not edit them by hand |
| `SECURITY.md` | This repository | Reports go only through GitHub's private vulnerability reporting. Do not add an email address or an external form |
| `README.md`, `LICENSE` (MIT) | This repository | When a default file is added, add a row to the README table |

The copy matches its source when `diff -r <empty-dir>/.github .github` prints nothing after `tm issue export --lang en <empty-dir>` (`<empty-dir>` is an empty output directory).

## Tests and CI

- There is no code, so there is no test entry point (`Makefile`, `test-plan.json`) and no workflow. Checks are the `diff -r` above and the public Markdown scan.
- There is no manifest for Dependabot, so there is no `dependabot.yml`.

## Rules

- **English only.** Issues, pull requests, comments, commit messages and files are written in English. This is a public repository.
- Do not add generative-AI signatures to commits, pull requests or issues. Do not write private repository names, local paths or internal tool names in Markdown (run the public Markdown scan before committing and before merging).
- Change files on a branch through a pull request whose body has `Closes #<n>` and the acceptance check. Do not squash.

## Branches

- Work branch → pull request to `dev` (development and verification) → release by a pull request from `dev` to `main` (merge commit). `main` is the protected release branch (pull request required, no force push, no deletion). Do not push to `main` directly.

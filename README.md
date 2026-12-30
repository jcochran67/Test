# Test

A sandbox repository used to validate and iterate on standard repository hygiene, CI/CD workflows, and GitHub governance baselines before rolling changes out to production projects.

## What's Included

- **Secret Scanning (`gitleaks`)** — Local `pre-commit` hook (`.githooks/pre-commit`) plus automated GitHub Actions CI scanning (`.github/workflows/ci.yml`) on pushes and pull requests to `main`.
- **Dependency Automation** — Weekly Dependabot updates for GitHub Actions (`.github/dependabot.yaml`).
- **Line-Ending & Formatting Hygiene** — `.gitattributes` enforces LF endings on shell scripts, hooks, and YAML; `.prettierrc.json` and `.vscode/` provide shared editor defaults and workspace tasks.
- **Branch Protection** — `main` requires pull requests, up-to-date branches, and a passing `gitleaks` check, with force-pushes and branch deletion disabled.

## Usage

This repository is intended for workflow verification and template testing rather than production deployments.

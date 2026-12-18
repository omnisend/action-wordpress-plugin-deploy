# AGENTS.md

Guidance for coding agents working in this repository.

## Project Overview

GitHub Action (`action-wordpress-plugin-deploy`) that deploys a WordPress plugin release tag and `.wordpress-org/` assets to the WordPress.org Subversion (SVN) repository, with optional ZIP archive generation.

## Repository Layout

- `action.yml`: Composite GitHub Action definition (`generate-zip` input, `zip-path` output)
- `deploy.sh`: Bash script that packages plugin files, updates SVN `trunk`, `tags/<version>`, and `assets`, and commits to WordPress.org
- `.github/workflows/test.yml`: CI workflow running ShellCheck against shell scripts on `develop`
- `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`: Documentation and release history

## Commands

- Lint shell script: `shellcheck deploy.sh`
- Syntax check shell script: `bash -n deploy.sh`

## Conventions and Gotchas

- The default branch is `develop`; target pull requests to `develop`.
- Keep `deploy.sh` POSIX/Bash-safe and passing `shellcheck` with no warnings (`test.yml` enforces ShellCheck on pushes and PRs).
- Preserve existing inputs, outputs, and environment variable contracts (`generate-zip`, `zip-path`, `SVN_USERNAME`, `SVN_PASSWORD`, `SLUG`, `VERSION`, `ASSETS_DIR`, `BUILD_DIR`) so downstream workflows do not break.
- Never log or echo `SVN_PASSWORD` or other credentials in shell output.
- Keep changes focused and minimal.

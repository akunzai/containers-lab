# Containers Lab Developer Guidelines

This is a collection of Docker Compose / Dockerfile examples for various container development and application scenarios; each subdirectory is self-contained with its own `README.md`.

## Commands

- CI (`.github/workflows/lint.yml`) lints `**/*.md` (markdownlint-cli2), Dockerfiles (hadolint) and shell scripts (shellcheck).

## Pointers

- When filing or triaging an issue, read `docs/agents/issue-tracker.md`
- When opening a pull request, read `docs/agents/pull-request.md`
- Before running or reporting verification, read `docs/agents/verification.md`
- Triage labels (default five-label vocabulary): `docs/agents/triage-labels.md`
- Domain docs (single-context `GLOSSARY.md` + `docs/adr/`): `docs/agents/domain.md`

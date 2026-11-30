# Implementation Plan

> [!NOTE]
> No roadmap, backlog or phase plan exists in the repository, and none is
> invented here. This page records the current state, the release gate that is
> documented, and the open owner decisions. Authoritative procedure:
> [Development](development.md) "Releases".

## Current state

| Area | Status | Evidence |
| --- | --- | --- |
| Canonical skill and helper | `DONE` | `skills/proofread/`, version `0.4.1` |
| Filesystem installer for coding agents | `DONE` | `scripts/install-agent-skill.mjs`, [Compatibility](compatibility.md) |
| Claude Desktop skill, Claude plugin, ChatGPT/Codex plugin, Gemini instructions | `DONE` (built by `npm run package:desktop`) | [Distribution formats](distribution-format.md) |
| CI, CodeQL, dependency review, tag-triggered release | `DONE` | `.github/workflows/`, `.github/required-checks.json` |
| Release tags `v0.2.0` through `v0.4.1` | `DONE` | `git tag` |
| Six standard project documents | `IN PROGRESS` | this folder |
| Anthropic directory listing | `OPEN` | outcome not recorded; [Claude plugin](claude-plugin.md) |
| OpenAI Plugins Directory listing | `OPEN` | outcome not recorded; [ChatGPT submission](chatgpt-plugin-submission.md) |
| Gemini Gem kept in sync with `GEM_INSTRUCTIONS.md` | manual per release | [Gemini Gem](gemini-gem.md) "Update procedure" |

## Release path

```mermaid
flowchart LR
  A[Bump version in 5 files] --> B[Run all checks from clean checkout]
  B --> C[Commit and push]
  C --> D[CI and CodeQL green on that commit]
  D --> E[Annotated vX.Y.Z tag]
  E --> F[Release workflow builds and publishes dist/*]
  F --> G[Compare SHA-256 with manifest.json]
  G --> H[Gem, Anthropic and ChatGPT steps handled separately]
```

Steps, file list and rules ("do not commit `dist/`", "do not create the release
manually"): [Development](development.md). Required checks: `Test` and
`Analyze JavaScript` (`.github/required-checks.json`).

## Gates

| Gate | Command or rule | Source |
| --- | --- | --- |
| Tests | `npm test` | `package.json` |
| Documentation | `npm run docs:check` (links, CLI help, authorship, Gem URL) | `test/documentation.test.mjs` |
| Skill and manifest validation | `validate:skill`, `validate:plugin`, `validate:claude`, `validate:claude:official` | `package.json` |
| Packaging | `npm run package:desktop` | [Distribution formats](distribution-format.md) |
| Installer dry run | `npm run install:agents -- --scope project --dry-run` | [Development](development.md) |
| Documentation currency | Re-render the six HTML pages when a `.md` here changes | owner's convention, not enforced by this repository's CI |

## Owner decisions

| Decision | Status |
| --- | --- |
| Submit to the Anthropic directory | `OPEN` ([Claude plugin](claude-plugin.md) "Submit to Anthropic") |
| Submit to the OpenAI Plugins Directory (needs account-level verification) | `OPEN` ([ChatGPT submission](chatgpt-plugin-submission.md) "Manual publication requirements") |
| Next features, phases and dates | `TBD` (none recorded) |
| Generated `.html` documents are committed beside each `.md`, re-rendered in the same commit | `DECIDED` (owner's project-documents convention) |

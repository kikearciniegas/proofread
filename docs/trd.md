# Technical Requirements

> [!NOTE]
> Pointer document. Detail lives in [Development](development.md),
> [Distribution formats](distribution-format.md), [Compatibility](compatibility.md)
> and [Security and privacy](security-and-privacy.md). Only the cross-cutting
> summary and gaps are recorded here.

## Stack and constraints

| Item | Value | Source |
| --- | --- | --- |
| Runtime | Node.js 20 or newer (ES modules), Git | `package.json` `engines`; [Getting started](getting-started.md) |
| Dependencies | None at runtime; Harper CLI 2.x optional; `zip`/`unzip` needed for builds and tests only | [README](../README.md), [Development](development.md) |
| Tests | `node --test test/*.test.mjs`, standard library only, temporary directories, no network | `package.json`, [Development](development.md) |
| Canonical source | `skills/proofread/` (self-contained) | [Development](development.md) "Design rules" |
| Helper | `skills/proofread/scripts/proofread.mjs`: `doctor`, `lint`, `scan`, `guard`, `diff` | [CLI reference](cli-reference.md) |
| Installer | `scripts/install-agent-skill.mjs`, discovery logic in `scripts/lib/agent-compat.mjs` | [Compatibility](compatibility.md) |
| Packager | `scripts/build-distributions.mjs` (allowlisted paths, SHA-256 manifest) | [Distribution formats](distribution-format.md) |
| Validators | `scripts/validate-skill.mjs`, `validate-plugin.mjs`, `validate-claude-plugin.mjs`; official `claude plugin validate .` | `package.json` scripts |
| License | MIT | `package.json`, [LICENSE](../LICENSE) |

## Design constraints

Authoritative list: [Development](development.md) "Design rules". Key ones:
deterministic helpers are read-only with respect to document contents; helpers
spawn argument arrays with `shell: false`; the approval boundary for existing
files is preserved; versions across `package.json`, `plugin.json`,
`.codex-plugin/plugin.json`, `.claude-plugin/plugin.json` and
`.claude-plugin/marketplace.json` stay synchronized (enforced by
`validate:plugin` and `validate:claude`); the Gemini adapter is a
reduced-capability edition and must never claim helper commands ran.

## Integrations

| Integration | Role | Source |
| --- | --- | --- |
| Harper CLI (`harper-cli`) | Optional English lint baseline | [CLI reference](cli-reference.md) |
| Agents with filesystem discovery | Codex, Claude Code, and a shared `.agents/skills` path | [Compatibility](compatibility.md) |
| Claude Code/Cowork, ChatGPT/Codex, Gemini Gems | Packaged distributions | [Desktop apps](desktop-apps.md) |
| Companion skills | Optional, capability-detected, never installed | [Interoperability](interoperability.md) |

## Quality and security gates

CI is defined in `.github/workflows/ci.yml` (required checks `Test` and
`Analyze JavaScript`, `.github/required-checks.json`); CodeQL, dependency review
and a tag-triggered release workflow sit beside it. CI runs: gitleaks and a
noreply-author check over the commits in the run, a production dependency audit,
`npm test`, `docs:check`, the three validators, the package build, and an
installer dry run. Security boundaries: [SECURITY](../SECURITY.md),
[Security and privacy](security-and-privacy.md).

## Performance and quality budgets

> [!IMPORTANT]
> No performance, latency, file-size or coverage budgets are defined in the
> repository: `TBD`. The only enforced size limits found are listing-field
> limits checked by `scripts/validate-plugin.mjs` (for example display name and
> short description at most 30 characters) and a 200-character skill description
> limit in `scripts/validate-skill.mjs`.

## Known limits

| Limit | Source |
| --- | --- |
| The guard compares regex-detectable spans only and cannot prove semantic equivalence | [Workflow](workflow.md) "Guard limits" |
| Harper covers English only; other languages skip the baseline | [Workflow](workflow.md) |
| No uninstall or force mode in the installer, by design | [Compatibility](compatibility.md) |
| Supported Windows/macOS/Linux matrix for the helper not stated beyond Node.js 20+ | `TBD` |

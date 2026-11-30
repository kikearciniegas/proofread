# Product Requirements

> [!NOTE]
> Pointer document. The product is described in [README](../README.md) and the
> editing contract in [Workflow and guarantees](workflow.md). This page records
> only what those files leave implicit and marks what the repository cannot
> answer.

## What is built

Proofread is a portable Agent Skill for conservative proofreading and
copy-editing: it keeps meaning and voice fixed, uses Harper CLI as an optional
English lint baseline, checks protected spans, and shows a diff before changing
files. Source of truth: [README](../README.md), [`SKILL.md`](../skills/proofread/SKILL.md).
Status: `DONE` (version `0.4.1`, `package.json`).

It ships as one canonical skill (`skills/proofread/`) plus per-host packages:
filesystem install for coding agents, a Claude Desktop skill ZIP, a native
Claude Code/Cowork plugin, a ChatGPT/Codex plugin, and a Gemini Gem
([Desktop apps](desktop-apps.md), [Distribution formats](distribution-format.md)).

## For whom

Anyone who asks an agent to proofread pasted text, a file, or a translation and
wants the meaning, voice, quotations, code, citations and exact values left
intact ([README](../README.md) "What it does"; example prompts in
[Getting started](getting-started.md)). No user research, personas, or usage
data exist in the repository: `TBD`.

## Why

Stated purpose: improve prose "without changing what it says"
([`SKILL.md`](../skills/proofread/SKILL.md)). The approval gate on existing files
and the guard/diff checks exist so a rewrite cannot silently drift from the
source ([Workflow](workflow.md), "Invariants" and "Guard limits").

## Scope

| Capability | Source of truth | Status |
| --- | --- | --- |
| Grammar, spelling, punctuation, word choice | [Workflow](workflow.md) | `DONE` |
| Optional clarity, concision and flow pass | [Workflow](workflow.md) | `DONE` |
| Optional Harper lint before and after | [CLI reference](cli-reference.md) | `DONE` |
| Protected-span guard, invisible-Unicode scan, word diff | [CLI reference](cli-reference.md) | `DONE` |
| Translation review (fluency only without the source) | [Workflow](workflow.md), [Interoperability](interoperability.md) | `DONE` |
| Approval-gated writes to existing files | [Security and privacy](security-and-privacy.md) | `DONE` |
| Install for Codex, Claude Code, Gemini CLI, Copilot, Cursor, OpenCode, Windsurf, Devin | [Compatibility](compatibility.md) | `DONE` |
| Desktop packages and release checksums | [Distribution formats](distribution-format.md) | `DONE` |
| Optional composition with companion skills | [Interoperability](interoperability.md) | `DONE` |

## Non-goals

Stated in [README](../README.md): no fact-checking, no translation by default,
no invented details, no claim that edited prose proves human authorship or
bypasses AI detectors. Not a hosted service: no analytics, telemetry or network
runtime ([PRIVACY](../PRIVACY.md)). No npm runtime dependencies.

## Success measures

The repository defines per-task acceptance criteria, not product metrics: see
"Acceptance criteria" in [Workflow](workflow.md) (declared depth, lint baseline
or reason skipped, no unresolved protected-span mismatch, no new unexplained
lint findings, reviewed diff, no write beyond authorization).

> [!IMPORTANT]
> Product-level success measures (adoption, downloads, quality benchmarks)
> are `TBD`: nothing in the repository defines or collects them, and the
> project states it collects no telemetry.

## Open questions

| Item | Status |
| --- | --- |
| Product-level success measures | `TBD` |
| Public directory availability (Anthropic, ChatGPT) requires vendor review; outcome not recorded in the repository | `OPEN` ([Claude plugin](claude-plugin.md), [ChatGPT submission](chatgpt-plugin-submission.md)) |

# App Flow

> [!NOTE]
> Proofread has no application UI. The "app" is the skill invoked from an agent
> and the helper CLI it calls, so a journey here is a user's request, the agent's
> workflow, and the helper's results. Authoritative steps:
> [`SKILL.md`](../skills/proofread/SKILL.md), [Workflow](workflow.md),
> [CLI reference](cli-reference.md).

## Journey 1: proofread text or a file

```mermaid
flowchart TD
  A[User asks agent to proofread] --> B[Confirm depth: grammar-only, standard, translation review, direct apply]
  B --> C[Work on a temporary copy]
  C --> D{English and Harper installed?}
  D -- yes --> E[lint baseline]
  D -- no --> F[Disclose skipped baseline]
  E --> G[Grammar pass, then conservative style pass]
  F --> G
  G --> H[Re-run lint, scan, guard]
  H --> I{guard exit 2?}
  I -- yes --> J[Resolve each mismatch] --> H
  I -- no --> K[diff and categorized summary]
  K --> L{File and no direct-apply request?}
  L -- yes --> M[Wait for approval, then write original]
  L -- no --> N[Return text or apply as authorized]
```

Steps and the acceptance criteria are those in
[Workflow](workflow.md) ("Pipeline", "Acceptance criteria"); the diagram adds no
step they do not state.

## Journey 2: translation review

Same pipeline, with a source-versus-translation comparison before target-language
corrections. With the source supplied it covers accuracy, omissions, terminology,
structure and register; without it, fluency only and the report must say so
([Workflow](workflow.md), [Interoperability](interoperability.md) "Translation
review"). Optional companions run only when the host exposes them and the user
asked; the final scan, guard and diff always run last.

## Journey 3: install the skill

1. `npm run install:agents -- --scope user|project` (optionally `--copy`,
   `--agents a,b`, `--dry-run`); the installer preflights all targets.
2. `npm run check:agents -- --scope ...` verifies discovery; restart an agent
   that caches its skill list.

Steps: [Getting started](getting-started.md), [Compatibility](compatibility.md).
Desktop and plugin installs follow [Desktop apps](desktop-apps.md) and
[Claude plugin](claude-plugin.md); the hosted Gemini Gem is
[Gemini Gem](gemini-gem.md).

## Error and empty paths

| Situation | Behavior | Source |
| --- | --- | --- |
| Harper not installed (`lint`) | Helper errors with a message to skip the baseline and disclose it; agent continues with human review | `proofread.mjs` `lint`, [Getting started](getting-started.md) |
| Non-English text | Harper skipped; no translation just because the linter lacks the language | [Workflow](workflow.md) |
| Path missing, a directory, or unreadable | Helper errors before invoking Harper or reading it | [CLI reference](cli-reference.md); `test/proofread.test.mjs` |
| Unsupported `--dialect` or unknown option | Error; valid dialects are `us`, `uk`, `au`, `ca` | `proofread.mjs` `parseLintArgs` |
| Protected-span mismatch | `guard` exits `2` and prints removed and added spans as JSON; must be resolved before delivery | [CLI reference](cli-reference.md) |
| Harper findings | Exit `1` is normal lint output, not a wrapper failure; false positives are noted, not obeyed | [Workflow](workflow.md) |
| `diff` finds differences | Normal; not an error | [CLI reference](cli-reference.md) |
| Zero-width or bidi characters found by `scan` | Reported only; never removed automatically | [CLI reference](cli-reference.md) |
| `doctor` finds no Git | Exit nonzero; Harper absence alone is not a failure | [CLI reference](cli-reference.md) |
| Installer finds a conflicting path | Refuses to overwrite and names it; resolve manually, no force mode | [Compatibility](compatibility.md) |
| Gemini Gem | Cannot run local helpers and must not report them as run | [`adapters/gemini/README.md`](../adapters/gemini/README.md) |
| Ambiguous language or dialect | Ask only when a wrong choice would materially change the edit | [Workflow](workflow.md) |
| Empty or whitespace-only input | Behavior not specified in the repository | `TBD` |
| Mixed prose and code that cannot be isolated safely | Provide a suggested patch instead of rewriting the file | [`protected-content.md`](../skills/proofread/references/protected-content.md) |

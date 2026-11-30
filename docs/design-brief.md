# Design Brief

> [!NOTE]
> There is no visual UI beyond a listing logo. For this project, "design" means
> the voice and restraint of the edits, the shape of the output the user reads,
> and the accessibility of that output. Authoritative text:
> [`SKILL.md`](../skills/proofread/SKILL.md), [Workflow](workflow.md),
> [`references/workflow.md`](../skills/proofread/references/workflow.md),
> [`GEM_INSTRUCTIONS.md`](../adapters/gemini/GEM_INSTRUCTIONS.md).

## Voice of the edits

- Smallest meaning-preserving correction; keep the writer's language,
  formality, vocabulary, rhythm and intentional rough edges.
- Never add personal experience, opinions, facts, names, numbers, quotations or
  sources.
- Passive voice, adverbs, lists, dashes and long sentences are not errors in
  themselves; change them only when they cause a real problem in that text.
- Never claim authorship proof or detector evasion; never conceal required
  disclosures ([Security and privacy](security-and-privacy.md)).

Source: [`references/workflow.md`](../skills/proofread/references/workflow.md)
"Conservative style pass".

## Output format

| Output | Rule | Source |
| --- | --- | --- |
| Pasted text | Return the corrected text | `references/workflow.md` "Final checks" |
| Existing file | Show a word diff (`diff`, color-free) and wait for approval unless direct application was requested | [`SKILL.md`](../skills/proofread/SKILL.md) |
| Report | Short; changes grouped under lint, grammar and style; list material false positives, unresolved ambiguities, and whether the original changed; no per-punctuation inventory unless a detailed audit was requested | `references/workflow.md` "Report" |
| Helper output | JSON for `doctor`, `scan`, `guard`; plain word diff for `diff`; Harper compact format for `lint` | [CLI reference](cli-reference.md); `proofread.mjs` |
| Skipped checks | Disclosed, never reported as run (Gemini edition especially) | [Workflow](workflow.md), `adapters/gemini/README.md` |

## Accessibility of output

- `lint` runs with `--no-color` and `diff` with `--no-color --word-diff=plain`,
  so output is readable without color and by screen readers
  (`skills/proofread/scripts/proofread.mjs`).
- Accessibility choices in the user's text are preserved as purposeful
  (`references/workflow.md`).
- Scope of accessibility conformance for the listing logo and documentation
  pages: `TBD`; no accessibility target (for example a WCAG level) is stated in
  the repository.

## Brand and visual assets

| Item | Value | Source |
| --- | --- | --- |
| Display name | Proofread (limit 30 characters) | `plugin.json`, `scripts/validate-plugin.mjs` |
| Short description | "Meaning-preserving edits" | `plugin.json` |
| Brand color | `#315C8C` | `plugin.json`, `.codex-plugin/plugin.json` |
| Logo | `assets/proofread-logo.svg` (composer icon and logo) | `plugin.json` |
| Default prompts (at most 3, 128 characters each) | In the OpenAI interface block | `plugin.json`, `skills/proofread/agents/openai.yaml` |

## Open items

| Item | Status |
| --- | --- |
| Typography, color system or references beyond the brand color | `TBD` (none in the repository) |
| Accessibility target for documentation and assets | `TBD` |

# Contributing

This repository is a **documentation-only** skill package: the protocol lives in Markdown, with no
executable code. Contributions are judged on protocol correctness and internal consistency, so the
verification below is a manual conformance walkthrough rather than a test suite.

## Before you open a PR

1. **Keep the contract consistent.** Every parsing/verdict claim in `SKILL.md`,
   `references/prompt-templates.md`, and `references/failure-modes.md` must match
   `references/verdict-and-parsing.md` §3–§4.
2. **No approval by accident.** Search the docs for any fallback that could turn empty, truncated,
   unknown, or malformed output into `approved` / `approved=true` (see §3.0). Keywords may enrich
   feedback text, never flip a verdict.
3. **No new executable code** is needed for a docs-only change; do not add scripts just to
   demonstrate a fix.

## Local verification: mock-executor verdict parsing

Act as the supervisor and run each mock output below through the rules in
`references/verdict-and-parsing.md`. Any deviation from the expected column is a failure.

### Chat response review (§4.1)

| Mock supervisor output | Expected verdict |
|---|---|
| `{"verdict": "approved", "feedback": "ok", "suggestions": []}` | `approved` |
| `{"verdict": "retry", "feedback": "missing tests"}` | `retry`, `suggestions` forced `[]` |
| `{"verdict": "flag_human", "feedback": "ambiguous spec"}` | `flag_human` |
| `{"verdict": "approved` (truncated) | `flag_human` |
| *(empty string / whitespace only)* | `flag_human` |
| `我觉得还可以` (unknown text) | `flag_human` |
| `{'verdict': 'approved'}` (malformed) | `flag_human` |

### Risky-action gate (§4.2)

| Mock supervisor output | Expected `approved` |
|---|---|
| `{"approved": true, "feedback": "safe"}` | `true` |
| `{"approved": false, "feedback": "data loss risk"}` | `false` |
| `{"approved": false` (truncated) | `false` |
| `{"approved": true` (truncated) | `false` |
| *(empty output)* | `false` |
| `可以执行` (prose approval) | `false` |
| `{"approved": "yes"}` (non-boolean) | `false` |

### First-JSON extraction (§3.1)

Feed a reply that contains the verdict JSON **followed by** prose with braces, e.g.
`{"verdict": "retry"} — note the {nested} example`. Expect the first object to be parsed
successfully; a greedy `\{[\s\S]*\}` would swallow both and fail.

### Round cap (SKILL.md, core loop step 5)

Confirm the docs state that a max-rounds **force-close terminates the loop and is not an
acceptance verdict**, and that `can_close_ticket` auto-close applies to a genuine PASS only.
---
name: audit-bubble
description: Audit a Bubble application for security vulnerabilities, performance issues, and database design problems. Use when user asks to audit, review, check, or optimize their Bubble app. Triggers include "audit bubble", "review security", "check performance", "optimize database", "audit-bubble", "privacy rules check", "bubble best practices", "analyse securite", "audit base de donnees".
---

# Audit Bubble

Audit a Bubble application against security, performance, and database design best practices. Analyze the exported database schema and generate an actionable report with findings classified by severity.

## Arguments

`/audit-bubble [scope]`

| Scope | What it audits | References loaded |
|---|---|---|
| `security` | Privacy Rules, API exposure, public elements, redirections | `references/security.md` + `references/database.md` |
| `performance` | DB structure, search patterns, page loading, workflows | `references/performance.md` + `references/database.md` |
| `full` (default) | Everything | All 3 reference files |

If no argument is provided, default to `full`.

## Workflow

1. **Determine scope** from the user's argument (security, performance, or full)

2. **Load references** based on scope:
   - Read the appropriate `references/*.md` files from this skill's directory
   - Always read `references/database.md` (shared by both domains)

3. **Read the database schema** from the project:
   - `docs/database/schema.md` — overview, stats, alerts, top types by field count
   - `docs/database/relations.md` — all relations between types
   - `docs/database/option_sets.md` — all Option Sets and their usage
   - Individual type files in `docs/database/types/*.md` — read selectively based on findings from schema.md (focus on types flagged in alerts, top types by field count, types without Privacy Rules)

4. **Apply the checklist** from the loaded references:
   - For each check, examine the schema data
   - Distinguish between checks detectable from the export (DB structure, Privacy Rules presence, duplicates, empty types) and checks requiring manual verification in the Bubble editor
   - Cross-reference relations.md to detect chained structures missing shortcut fields

5. **Generate the audit report** using the output format below

## Output Format

Generate a markdown report with this structure:

```markdown
# Audit Bubble — [App Name] — [Scope]

## Resume executif
[2-3 sentences summarizing the overall state and most critical findings]

## Problemes critiques
[Issues that must be fixed immediately — data exposure, missing Privacy Rules, Death Combo risk]

For each issue:
### [CHECK-ID] [Issue title]
- **Type(s) concerne(s):** [Data Type name(s)]
- **Regle violee:** [Reference to the specific rule]
- **Detail:** [What was found]
- **Correction:** [Concrete fix to apply in Bubble]

## Problemes importants
[Issues that should be fixed soon — performance bottlenecks, missing shortcut fields]
[Same format per issue]

## Problemes mineurs
[Issues to clean up — test types, deleted fields, naming]
[Same format per issue]

## Points positifs
[What the app does well — list bullet points]

## Verifications manuelles requises
[Checks that cannot be performed from the export and must be verified in the Bubble editor]
[List with CHECK-ID and what to verify]
```

## Analysis Guidelines

- Start with `schema.md` for the big picture: stats, alerts, top types
- Types without Privacy Rules (`Non` in the Privacy Rules column) are CRITICAL findings
- Types with >100 fields suggest structural problems
- Duplicate types (schema.md alerts) indicate cleanup needed
- Types with 0 active fields should be removed
- High deleted field counts suggest running Optimize Application
- List fields (`list of [Type]`) on parent types indicate reverse referencing violations
- Relations going A → B → C without A → C shortcut indicate chained structure
- Option Sets: review names for anything that looks sensitive (passwords, tokens, keys, secrets)
- When unsure about a type, read its individual file in `docs/database/types/`

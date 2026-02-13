---
name: audit-bubble
description: Audit a Bubble application for security vulnerabilities, performance issues, and database design problems. Use when user asks to audit, review, check, or optimize their Bubble app. Triggers include "audit bubble", "review security", "check performance", "optimize database", "audit-bubble", "privacy rules check", "bubble best practices", "analyse securite", "audit base de donnees".
---

# Audit Bubble

Audit a Bubble application against security, performance, and database design best practices. Uses MCP Buildprint for live inspection when available, falls back to local documentation.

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

3. **Gather app data** — use MCP Buildprint (preferred) or local docs:

   ### Via MCP Buildprint (preferred)
   If MCP Buildprint is available and initialized:
   - `get_summary()` — list all data types, option sets, pages, reusable elements
   - `get_json(/user_types, depth: 5)` — full data type structure including fields and privacy rules
   - `get_json(/option_sets, depth: 4)` — all option sets with attributes
   - `get_json(/api, depth: 4)` — backend workflows (API endpoints)
   - `search_json(mode: jq, query: '.. | objects | select(.privacy_role? != null)')` — extract all privacy rules
   - For each page with workflows: `get_json` on the page to inspect workflow logic
   - `search_json` to find autobinding, public data API references, exposed workflows

   ### Fallback: local documentation
   If MCP is not available:
   - `docs/database/schema.md` — overview, stats, alerts, top types by field count
   - `docs/database/relations.md` — all relations between types
   - `docs/database/option_sets.md` — all Option Sets and their usage
   - Individual type files in `docs/database/types/*.md`

4. **Apply the checklist** from the loaded references:

   ### Security checks (via MCP)
   - **Privacy Rules**: For each data type, inspect actual `privacy_role` entries — check if rules exist, what they allow (view/find/modify/delete), and conditions
   - **Find vs View**: Verify that types with privacy rules use `find` restrictions (not just `view`)
   - **Sensitive fields**: Check if fields containing emails, passwords, tokens, keys have restricted visibility
   - **Backend workflows**: Inspect `/api` for exposed API workflows — check authentication requirements
   - **Autobinding**: Search for autobinding on input elements (data exposure risk)
   - **Redirects**: Check page-level workflows for proper redirect logic on unauthenticated access
   - **Public Data API**: Search for Data API configuration (should be disabled unless needed)

   ### Performance checks (via MCP)
   - **Field count per type**: Types with >50 fields suggest over-fetching
   - **List fields on parent types**: Reverse referencing violations (list of X on parent instead of reference on child)
   - **Chained searches**: Relations going A -> B -> C without A -> C shortcut
   - **Page element count**: Use `get_tree` on heavy pages to count elements
   - **Repeating Group nesting**: Search for nested RGs (performance killer)
   - **Do a Search for** in text elements: Search for dynamic expressions doing searches in visible elements

   ### Database checks (always)
   - Types with 0 active fields (should be removed)
   - High deleted field counts (run Optimize Application)
   - Duplicate or near-duplicate types
   - Missing relations (orphan types)
   - Option Sets with sensitive values

5. **Generate the audit report** using the output format below

## Output Format

Generate a markdown report with this structure:

```markdown
# Audit Bubble — [App Name] — [Scope]

> Audite via MCP Buildprint (inspection directe) | Audite via documentation locale

## Resume executif
[2-3 sentences summarizing the overall state and most critical findings]

## Problemes critiques
[Issues that must be fixed immediately — data exposure, missing Privacy Rules, Death Combo risk]

For each issue:
### [CHECK-ID] [Issue title]
- **Severite:** CRITIQUE
- **Type(s) concerne(s):** [Data Type / Page / Workflow name(s)]
- **Regle violee:** [Reference to the specific rule]
- **Detail:** [What was found — with evidence from MCP inspection]
- **Correction:** [Concrete fix to apply in Bubble]

## Problemes importants
[Issues that should be fixed soon — performance bottlenecks, missing shortcut fields]
[Same format per issue, Severite: IMPORTANT]

## Problemes mineurs
[Issues to clean up — test types, deleted fields, naming]
[Same format per issue, Severite: MINEUR]

## Points positifs
[What the app does well — list bullet points]

## Verifications manuelles requises
[Checks that cannot be performed even via MCP and must be verified in the Bubble editor]
[List with CHECK-ID and what to verify]

## Statistiques
| Metrique | Valeur |
|---|---|
| Types de donnees | X |
| Types avec Privacy Rules | X / X |
| Option Sets | X |
| Pages | X |
| Reusable Elements | X |
| Backend Workflows | X |
| Problemes critiques | X |
| Problemes importants | X |
| Problemes mineurs | X |
```

## Analysis Guidelines

- **MCP first**: Always prefer live MCP inspection over local docs — it gives access to actual privacy rules, workflow conditions, and element properties
- Types without Privacy Rules are CRITICAL findings
- Types with >100 fields suggest structural problems
- Duplicate types indicate cleanup needed
- Types with 0 active fields should be removed
- High deleted field counts suggest running Optimize Application
- List fields (`list of [Type]`) on parent types indicate reverse referencing violations
- Relations going A -> B -> C without A -> C shortcut indicate chained structure
- Option Sets: review names for anything that looks sensitive (passwords, tokens, keys, secrets)
- Backend workflows exposed without authentication are CRITICAL
- Autobinding on elements connected to sensitive data types is CRITICAL
- Always count and report the number of findings by severity

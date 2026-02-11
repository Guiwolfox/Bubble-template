# Performance Rules for Bubble Apps

## Table of Contents
1. [Search Optimization](#search-optimization)
2. [Page Loading](#page-loading)
3. [Workflows](#workflows)
4. [Indexation](#indexation)
5. [Conventions and Patterns](#conventions-and-patterns)
6. [Performance Audit Checklist](#performance-audit-checklist)

## Search Optimization

- **More constraints = better**: each server-side constraint reduces results to process
- **Avoid duplicate searches**: same "Do a Search for" on the same page = double work
- **`:filtered` is client-side**: full data downloaded THEN filtered locally
  - Good for small lists (<few hundred items)
  - Bad for large volumes or sensitive data
- **`:count` on a pure search is server-side**, but `:count` after `:filtered` is client-side
- **`:merge with` and `:intersect with` are client-side**: beware with large volumes
- **Nested searches** (search within a search): avoid, they consume more WUs and are slower
- **Option Sets over lookup tables** for fixed data (categories, statuses)

## Page Loading

**Target: 2-4 MB per page.** Above 6 MB is heavy. 8-10 MB impacts SEO.

| Optimization | Action |
|---|---|
| Element visibility | Uncheck "visible on page load" for hidden elements (not downloaded if invisible) |
| Pagination | Mandatory on Repeating Groups. 300 rows x 3 elements = 900 DOM elements |
| Lazy loading | Load content only on scroll or click |
| Fonts | Limit count, each font = 100-200 KB |
| Icon packs | ONE only: FontAwesome OR Material Icons, not both |
| Images | 40% compression + tinypng.com, SVG for logos |
| SPA vs multi-page | SPA fast to navigate but can grow heavy. Put secondary features (settings, profile, help) on separate pages |

## Workflows

| Pattern | Guidance |
|---|---|
| Front-end vs back-end | Client-side for reactivity, server-side for heavy processing |
| Custom Events | Sequential: Bubble finishes all actions before continuing. Use as guard against inconsistencies |
| Schedule API workflow on a list | Runs in PARALLEL, not sequentially |
| Recursive workflows | Minimum 1-second delay between iterations |
| Backend triggers | Use to keep redundant/shortcut fields synchronized |
| Page load | Don't overload: defer non-essential searches after initial load |
| DRY | Use Custom Events and Reusable Elements to avoid repetition |

## Indexation

Bubble runs on PostgreSQL underneath.

- Indexes are created automatically when a query is slow (>20ms) repeatedly over an hour
- Only created on apps with significant data volume
- Each index uses server space and slows writes: Bubble balances automatically
- More users = more queries = more indexes = potentially faster searches
- Developers cannot create indexes manually

## Conventions and Patterns

### Naming (source: Better Boilerplate)

| Element | Convention | Example |
|---|---|---|
| Data Types | Singular, PascalCase | `Billing Account`, `Invoice` |
| Option Sets | Singular, PascalCase | `Energy Service`, `Status` |
| Reference fields | Same name as target type | Field `Billing Account` of type `Billing Account` |
| Primitive fields | camelCase | `stripeCustomerId`, `firstName` |
| UI elements | Name only those with logic | Buttons, inputs, headers. Not every group. |

No `[OS]` or `[DT]` prefix needed.

### Patterns

- **Popups = Reusable Elements**: one generic `PopupConfirm` reusable everywhere
- **Open popups via Custom Event** with data parameters
- **Reusable Elements for anything repeated**: not just header/sidebar
- **Navigation via Option Set**: `Navigation Item` option set + Repeating Group in sidebar
- **Emails via backend workflow router**: single `Send Email` workflow centralizing all sends

## Performance Audit Checklist

| # | Check | Severity | How to detect |
|---|---|---|---|
| PERF-1 | Page size < 6 MB | IMPORTANT | Cannot detect from export, flag as manual check |
| PERF-2 | Repeating Groups use pagination | IMPORTANT | Cannot detect from export, flag as manual check |
| PERF-3 | Heavy elements hidden by default | MINOR | Cannot detect from export, flag as manual check |
| PERF-4 | Only one icon pack | MINOR | Cannot detect from export, flag as manual check |
| PERF-5 | Images compressed | MINOR | Cannot detect from export, flag as manual check |
| PERF-6 | Minimal font count | MINOR | Cannot detect from export, flag as manual check |
| PERF-7 | No unused plugins | MINOR | Cannot detect from export, flag as manual check |

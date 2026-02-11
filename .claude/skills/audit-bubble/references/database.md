# Database Design Rules for Bubble Apps

## Table of Contents
1. [Flat Structure](#flat-structure)
2. [Reverse Referencing](#reverse-referencing)
3. [Avoid Lists of Things](#avoid-lists-of-things)
4. [Redundant Shortcut Fields](#redundant-shortcut-fields)
5. [Satellite Data Types](#satellite-data-types)
6. [Field Complexity](#field-complexity)
7. [Record Size](#record-size)
8. [Option Sets](#option-sets)
9. [Database Audit Checklist](#database-audit-checklist)

## Flat Structure

The database must be **flat, not chained**. If expressions like `X's Y's Z's field` are needed anywhere in the app, the database design is wrong.

**Detection pattern in schema:**
- Relations going through 3+ levels (A → B → C → D) without shortcut fields
- Privacy Rules that would need chained expressions (impossible in Bubble = sign of bad design)

**Fix:** Add redundant reference fields on child types pointing directly to the top-level parent.

**Example:**
```
BAD:  Task → Project → Company (must traverse Task.Project.Company)
GOOD: Task → Project + Task → Company (direct shortcut field)
```

## Reverse Referencing

The child must reference the parent, NOT the parent storing a list of children.

**Detection pattern in schema:**
- Fields of type `list of [DataType]` on a parent type
- Example: `User` has field `invoices (list of Invoice)` instead of `Invoice` having field `user (User)`

**Fix:** Remove the list field from parent. Add a reference field on the child pointing to the parent. Use "Do a Search for" with constraints instead.

## Avoid Lists of Things

Lists of Things massively increase search complexity. For each record, Bubble loads ALL IDs in the list.

**Detection pattern in schema:**
- Any field of type `list of [CustomType]`
- Especially dangerous on types with many records

**Exceptions:** Lists are acceptable for:
- Small fixed collections (<20 items) that rarely change
- Option Set lists (lightweight, not Things)

**Fix:** Replace with reverse referencing or a join/link data type.

## Redundant Shortcut Fields

Duplicate a parent's field on a child to avoid chained lookups. Trade write complexity for read performance.

**Detection pattern in schema:**
- Child type references a parent, but frequently needs the parent's parent
- No shortcut field exists for the grandparent

**Fix:** Add the grandparent reference directly on the child. Use backend triggers to keep it synchronized.

## Satellite Data Types

When a Data Type is too heavy for efficient searching, split it into:

| Satellite Type | Purpose | Contains |
|---|---|---|
| **Search** | Lightweight, used in Repeating Groups | Only searchable fields (name, email, type, status) |
| **Content** | Heavy, displayed on selection | Full data (description, notes, files, HTML) |
| **Link** | Cross-type search | References to multiple types for unified search |
| **Merged** | Combine similar concepts | Single type with Option Set discriminator (e.g., Client+Vendor = Company with `Company Type`) |

**Detection pattern in schema:**
- Types with >50 fields used in Repeating Groups
- Types mixing searchable short fields with heavy content fields

## Field Complexity

| Category | Examples | Search Impact |
|---|---|---|
| Light | short text, number, yes/no, date | Minimal |
| Medium | long text (articles, HTML descriptions) | Significant at scale |
| Heavy | list of Things, multiple references | Very high, loads all IDs per record |

**Key fact:** Bubble downloads ALL fields of a Data Type even if only one is displayed.

- Empty record = ~168 bytes (Unique ID, dates, Created By)
- 10,000 light records = ~1.8 MB
- 10,000 records with 1 article field = ~55 MB

## Record Size

Privacy Rules reduce download size by returning only authorized fields. This is both a security AND performance mechanism.

## Option Sets

Use Option Sets for fixed data (categories, statuses, roles) instead of lookup Data Types.

**Rules:**
- NEVER store sensitive data in Option Sets (they are fully public in the JSON object)
- Option Sets are loaded once and cached client-side (fast)
- Good for: statuses, categories, types, roles, countries, colors
- Bad for: data that changes frequently or is user-specific

## Database Audit Checklist

Apply these checks to `docs/database/schema.md` and `docs/database/types/*.md`:

| # | Check | Severity | How to detect |
|---|---|---|---|
| DB-1 | No Data Type has >100 fields | CRITICAL | schema.md top 20 table |
| DB-2 | No chained X > Y > Z expressions needed | IMPORTANT | Relations map + types with no shortcut fields |
| DB-3 | Lists of Things avoided in favor of reverse referencing | IMPORTANT | Fields of type `list of [CustomType]` |
| DB-4 | Redundant shortcut fields flatten the structure | IMPORTANT | Child types lacking grandparent references |
| DB-5 | Satellite Data Types for heavy frequently-searched types | MINOR | Types >50 fields used in searches |
| DB-6 | Duplicate/test types cleaned up | MINOR | schema.md alerts section |
| DB-7 | Types with 0 fields removed | MINOR | schema.md alerts section |
| DB-8 | Deleted fields cleaned (run Optimize Application) | MINOR | schema.md deleted fields count |

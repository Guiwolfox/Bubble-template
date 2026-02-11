# Security Rules for Bubble Apps

## Table of Contents
1. [Privacy Rules](#privacy-rules)
2. [Public Elements](#public-elements)
3. [Page Redirections](#page-redirections)
4. [Workflows and Actions](#workflows-and-actions)
5. [API and Backend Workflows](#api-and-backend-workflows)
6. [API Connector](#api-connector)
7. [Data API](#data-api)
8. [Basic Security](#basic-security)
9. [Compliance](#compliance)
10. [Security Audit Checklist](#security-audit-checklist)

## Privacy Rules

**Rule #1: Without Privacy Rules, ALL data is public by default.**

- Configure Privacy Rules at Data Type creation time, not later
- Privacy Rules apply to Data API and front-end searches
- A "Do a Search for" returns different results based on the user's Privacy Rules
- **Search constraints do NOT replace Privacy Rules**: constraints filter client-side, Privacy Rules protect server-side
- Privacy Rules also reduce download size (performance + security)

**Critical: Always add `is not empty` check.**
If a reference is deleted and Current User is logged out, both sides of the condition are empty = match = data exposed.

```
BAD:  Thing's Creator is Current User
GOOD: Thing's Creator is Current User AND Thing's Creator is not empty
```

## Public Elements

Everything in the JSON Object (`console.log(app)` in browser) is public:

| Element | Public? | Risk |
|---|---|---|
| Page names | Yes | Admin page discovery |
| DB structure (types, fields, defaults) | Yes | Structure exposure |
| Option Sets (names, attributes, values) | Yes | NEVER store sensitive data |
| Installed plugins | Yes | Vulnerability identification |
| Front-end workflows (actions, static values) | Yes | Credential leaks, business logic |
| Custom states | Yes | Accessible values |
| Google Maps API Key | Yes | Restrict to domain in Google Cloud Console |
| Element conditions | Yes | Guessable URL parameters |

## Page Redirections

| Event | Redirect Type | Secure? |
|---|---|---|
| Page is loaded | Server-side (302) | YES |
| Current User is logged in/out | Server-side (302) | YES |
| Do when condition is true | Client-side (200) | NO - page downloads before redirect |

**Rules:**
- Always use "Page is loaded" or "User is logged out" for security redirections
- NEVER add a client-side condition on a server-side event (transforms it to client-side)
- Popups are NOT protection (`display: none` in DevTools removes them)
- Verify with redirect checker that response code is 302

## Workflows and Actions

- **All static values in front-end workflows are public**: NEVER put credentials there
- **Client-side values are not trustworthy**: technical users can modify reusable element properties
- **Always verify server-side** that the user has permission for the action
  - Add condition: `Current User = Thing's Creator OR Current User's role is admin`
- **Move sensitive actions to backend**: 2FA, temporary passwords, etc.
- **"Result of Step X"** can expose sensitive data in network responses (DevTools > Network > mget)

## API and Backend Workflows

- **API Workflows are public by default**: uncheck "Expose as a public API workflow" for internal-only workflows
- **Authentication**: uncheck "This workflow can be run without authentication" to require a token
  - WARNING: "require authentication" = any logged-in user, NOT just admin
  - To verify admin: check `Current User's role` or `Current User's unique ID`
- **Swagger file**: disable if not needed (`Settings > API`), accessible at `/api/1.1/meta/swagger.json`
- **Webhooks**: secure with API token per provider (header `Authorization: Bearer TOKEN` or URL param `?api_token=TOKEN`)
- **Always re-fetch from source** (e.g., Stripe) before saving to DB to prevent fake webhooks

## API Connector

| Location | Default Privacy | Recommendation |
|---|---|---|
| Shared headers | Private | Best place for API keys |
| Call headers/parameters | Public | Always check "Private" box |
| Endpoint URLs | Public | Can be made private by treating as parameter |
| Body JSON | Public | Use dynamic parameters `<param_name>` for sensitive values |
| API response | Visible | Remove sensitive fields via "Edit raw data" or "Ignore field" |

## Data API

- **Disable if not needed** (`Settings > API`)
- **3 authentication levels:**

| Level | Privacy Rules | Risk |
|---|---|---|
| API Token (admin) | BYPASSED entirely | Total access to all data |
| User cookies | Applied normally | Standard user access |
| OAuth 2.0 Token | Applied for associated user | Delegated access |

**"Death Combo" (MUST avoid):**
1. Data API enabled
2. Privacy Rules defined on User type
3. "Create via API" allowed for non-admin
= Anyone can create an admin user via the API

## Basic Security

- **Minimum password**: 8 characters, uppercase, number, special character (`Settings > General`)
- **SSL**: always enabled (`Settings > Domain/email`)
- **Editor privacy**: NEVER "Everyone can view/edit"
- **Collaborators**: limit rights, monitor the list, give only what's needed
- **Test version**: protect with strong username/password, remove test pages, no sensitive data
- **Stripe in dev**: verify test card (4242...) doesn't work in live mode
- **Optimize Application**: run regularly to clean obsolete data (`Settings > General`)

## Compliance

- Bubble stores data on AWS servers in USA
- GDPR: Bubble provides DPA; developer responsible for privacy rules, retention, right to erasure
- HIPAA: Bubble not HIPAA-compliant by default; Dedicated plan + BAA required
- Always have a documented Security & Privacy Policy

## Security Audit Checklist

| # | Check | Severity | How to detect |
|---|---|---|---|
| SEC-1 | Privacy Rules configured on EVERY Data Type | CRITICAL | schema.md Privacy Rules column, types with "Non" |
| SEC-2 | Privacy Rules include `is not empty` check | CRITICAL | Cannot detect from export, flag as manual check |
| SEC-3 | Page redirections via server-side events | CRITICAL | Cannot detect from export, flag as manual check |
| SEC-4 | No sensitive static values in front-end workflows | CRITICAL | Cannot detect from export, flag as manual check |
| SEC-5 | Internal API Workflows not publicly exposed | IMPORTANT | Cannot detect from export, flag as manual check |
| SEC-6 | Authentication required on exposed API Workflows | IMPORTANT | Cannot detect from export, flag as manual check |
| SEC-7 | Swagger file disabled if not needed | IMPORTANT | Flag as manual check |
| SEC-8 | API Connector: all sensitive headers/params set to "Private" or "Shared" | IMPORTANT | Cannot detect from export, flag as manual check |
| SEC-9 | Data API disabled if not used | IMPORTANT | Flag as manual check |
| SEC-10 | No "Create via API" without restriction on User type | CRITICAL | Flag as manual check (Death Combo) |
| SEC-11 | Option Sets contain no sensitive data | IMPORTANT | Review option_sets.md for sensitive-looking names |
| SEC-12 | Bubble editor in private mode | IMPORTANT | Flag as manual check |
| SEC-13 | Test version protected | MINOR | Flag as manual check |
| SEC-14 | Test pages removed from production | MINOR | schema.md test types, page names with "test" |
| SEC-15 | Google Maps API Key restricted to domain | MINOR | Flag as manual check |
| SEC-16 | Webhooks secured with API tokens | IMPORTANT | Flag as manual check |
| SEC-17 | SSL enabled | CRITICAL | Flag as manual check |
| SEC-18 | Minimum password configured | IMPORTANT | Flag as manual check |
| SEC-19 | Server-side permission verification in modification workflows | CRITICAL | Flag as manual check |

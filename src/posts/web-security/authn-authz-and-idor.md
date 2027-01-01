---
title: "Authentication vs authorization: preventing IDOR and cross-tenant leaks"
date: 2026-12-31
summary: Why a valid login token does not stop a tenant from reading another tenant's data, concrete bad-vs-fixed SQL and TypeScript for IDOR/BOLA, RBAC/ABAC with tenant_id isolation, why 404 beats 403 for foreign IDs, and how to prove isolation in CI.
series: web-security
order: 301
part: Identity, access and APIs
draft: false
---

**What you'll learn:** the boundary between authentication and authorization, how Insecure Direct Object Reference (IDOR) and Broken Object Level Authorization (BOLA) leak cross-tenant data, why UUIDs never replace ownership checks, how to combine RBAC/ABAC with strict `tenant_id` scoping, when to return `404` instead of `403`, and how to automate tenant-isolation tests in CI.

**Broken Object Level Authorization (BOLA)** — widely known as **Insecure Direct Object Reference (IDOR)** — is `#1` on the **OWASP API Security Top 10 (API1:2023)** and Threat #4 on the [SaaS threat map](/blog/where-attacks-happen). It targets **other tenants' private records through your authenticated API**, and it happens because engineering teams treat "logged in" as "allowed."

- **Authentication (AuthN)** answers *who are you?* A missing, expired, or forged credential stops here with `401 Unauthorized`.
- **Authorization (AuthZ)** answers *are you allowed to perform this action on this specific resource?*

Plenty of SaaS applications pass every AuthN check — signed tokens, `HttpOnly` session cookies, Multi-Factor Authentication (MFA) — and still leak every customer's invoices because their route handlers verify *that* a caller is signed in, not *whether the caller owns the record* referenced in the request.

## How IDOR works in practice

Consider a multi-tenant SaaS application where Tenant A and Tenant B both have legitimate paid accounts. Tenant B's attacker signs in normally, inspects their browser's Network tab, and notices their own project request: `GET /v1/projects/proj_102`. They replay the request with a different ID:

```http
GET /v1/projects/proj_101 HTTP/1.1
Host: api.example.com
Authorization: Bearer <valid_token_for_tenant_B>
```

If the API handler trusts the authentication middleware and queries the database by resource ID alone:

```ts
// BAD: verifies AuthN (req.user exists) but skips AuthZ (tenant ownership)
app.get('/v1/projects/:id', requireAuth, async (req, res) => {
  const project = await db.query(
    'SELECT * FROM projects WHERE id = $1',
    [req.params.id],
  );
  if (!project.rows[0]) return res.status(404).json({ error: 'Not found' });
  return res.json(project.rows[0]);
});
```

**Impact:** Tenant B reads Tenant A's private project data using a completely valid login token. If the same pattern exists on `PATCH` or `DELETE` endpoints, Tenant B can overwrite or destroy Tenant A's records.

### Why UUIDs are not authorization

A common shortcut is switching sequential integers (`101`, `102`) to **UUIDs (Universally Unique Identifiers)** like `550e8400-e29b-41d4-a716-446655440000`. UUIDs stop trivial sequential enumeration, **not** IDOR. Resource IDs routinely leak into:

- Shared preview links, exported PDFs, and support tickets
- Browser history and third-party `Referer` headers
- Structured server logs, error trackers, and analytics payloads

Security through obscurity fails the moment a single ID leaks. Authorization must enforce ownership even when the attacker knows the exact UUID.

## Always scope every query to the caller's `tenant_id`

The reliable fix binds the ownership predicate directly into every read, update, and delete query, sourcing `tenant_id` **exclusively from the verified session or token context** — never from `req.body`, `req.query`, or a client-supplied header:

```ts
// GOOD: tenant_id comes from verified AuthN context, enforced in the same query
app.get('/v1/projects/:id', requireAuth, async (req, res) => {
  const { tenantId } = req.auth; // derived from verified session/token
  const result = await db.query(
    `SELECT id, name, status, updated_at
     FROM projects
     WHERE id = $1
       AND tenant_id = $2`,
    [req.params.id, tenantId],
  );
  if (!result.rows[0]) return res.status(404).json({ error: 'Not found' });
  return res.json(result.rows[0]);
});
```

Apply this rule to **every resource level**, not only top-level objects. Child records are where IDOR bugs hide most often:

- `GET /v1/invoices/:invoiceId/download`
- `DELETE /v1/projects/:projectId/versions/:versionId`
- `GET /v1/exports/:exportId`

If a child table (`project_versions`) does not carry its own `tenant_id` column, join through the parent table (`JOIN projects p ON p.id = v.project_id WHERE v.id = $1 AND p.tenant_id = $2`) or denormalize `tenant_id` onto child rows with a composite foreign key `(project_id, tenant_id)`. For defence in depth, pair application-level scoping with PostgreSQL **Row-Level Security (RLS)** so even a forgotten `WHERE` clause cannot cross tenant boundaries (see [Database-level integrity](/blog/database-level-integrity)).

## Beyond ownership: RBAC, ABAC, BFLA, and mass assignment

Tenant isolation answers *which company owns this row*. Inside a single tenant, you still need two additional checks from the OWASP API Top 10:

1. **Function-level authorization — API5:2023 Broken Function Level Authorization (BFLA):**
   A `viewer` inside Tenant A must not be able to call `DELETE /v1/tenants/billing` or `POST /v1/team/invite` simply because the frontend hides the button. Combine `tenant_id` scoping with **RBAC (Role-Based Access Control)** — checking explicit role permissions (`owner`, `admin`, `member`, `viewer`) in server-side middleware — or **ABAC (Attribute-Based Access Control)** when rules depend on resource attributes (for example, "a `member` can edit a draft invoice only if `invoice.created_by === user.id` and `invoice.status === 'draft'`").
2. **Property-level authorization — API3:2023 Broken Object Property Level Authorization (BOPLA / Mass Assignment):**
   Passing `req.body` directly into an ORM `update()` lets an attacker inject sensitive fields like `{"role": "admin"}` or `{"tenant_id": "ten_victim"}`:

```ts
// BAD: spreads untrusted body fields straight into the database update
await db.users.update({ where: { id: userId }, data: req.body });

// GOOD: explicit allowlist schema strips any unexpected properties
const updateProfileSchema = z.object({
  displayName: z.string().min(1).max(80),
  timezone: z.string().max(64),
});
const safeInput = updateProfileSchema.parse(req.body);
await db.users.update({
  where: { id: userId, tenantId },
  data: safeInput,
});
```

## Operational trade-off: `404 Not Found` vs `403 Forbidden`

When Tenant B requests a resource ID belonging to Tenant A, your HTTP status code leaks information if you pick the wrong one:

| Scenario | Recommended status | Why |
| --- | --- | --- |
| Missing, expired, or invalid token | `401 Unauthorized` | Caller failed AuthN; prompt re-authentication. |
| Foreign tenant's resource ID (`proj_101` requested by Tenant B) | **`404 Not Found`** | Makes a foreign ID indistinguishable from a non-existent ID, closing ID enumeration leaks. |
| Same tenant, insufficient role (`viewer` calls `POST /v1/team/invite`) | **`403 Forbidden`** | The caller already belongs to the tenant and knows the action exists; returning `403` gives clear UI feedback without leaking foreign data. |
| Plan or feature limit exceeded | `403 Forbidden` | Explicit policy denial for an authenticated tenant. |

Returning `404` for cross-tenant lookups also falls out naturally from `WHERE id = $1 AND tenant_id = $2`: when zero rows match, the handler does not even need a second query to distinguish "never existed" from "belongs to someone else." Never log or return error messages like `"Project belongs to another tenant"`.

## Proving tenant isolation in CI

Code review catches obvious `WHERE id = $1` bugs, but misses subtle ones in nested routes and background export endpoints. Add an automated **cross-tenant isolation matrix** to your CI end-to-end test suite:

1. Seed **Tenant A** (admin + viewer) and **Tenant B** (admin).
2. As Tenant A's admin, create one record in every resource category (`project`, `version`, `invoice`, `export`).
3. As Tenant B's admin, issue `GET`, `PATCH`, and `DELETE` against every Tenant A resource ID — **assert `404`** on every call and confirm Tenant A's rows remain unchanged in the database.
4. As Tenant A's `viewer`, call privileged endpoints (`POST /v1/team/invite`, `DELETE /v1/projects/:id`) — **assert `403`**.
5. Attempt mass assignment by sending `tenant_id` and `role: "admin"` in `PATCH /v1/profile` — assert those fields are rejected or ignored.

> [!PRINCIPLE] Core principle
> Authentication proves identity; authorization proves permission on every resource, action, and field. Scope every query by verified `tenant_id`, enforce RBAC/ABAC on the server, return `404` for foreign IDs to stop enumeration, and verify every resource category with automated cross-tenant tests in CI.

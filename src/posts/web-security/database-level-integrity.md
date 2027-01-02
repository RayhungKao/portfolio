---
title: "Database-level integrity: triggers, least-privilege roles and SECURITY DEFINER"
date: 2026-12-31
summary: Moving critical invariants down into PostgreSQL with parameterized queries, Row-Level Security (RLS), immutability triggers, least-privilege roles, and hardened SECURITY DEFINER functions.
series: web-security
order: 403
part: Backend, data and edge
draft: false
---

**What you'll learn:** how parameterized queries stop SQL injection (plus the dynamic identifier trap), how PostgreSQL Row-Level Security (RLS) compares to app-level `tenant_id` filters, how immutability triggers and least-privilege roles enforce hard invariants, how `SECURITY DEFINER` `search_path` hijacking works and how to prevent it, and what database integration tests to run in CI.

Your API code changes every sprint. A hurried refactor can drop a `WHERE tenant_id = $2` clause, expose another customer's invoices, or accidentally overwrite an audit log that must never change. Pushing your strongest invariants **down into PostgreSQL itself** turns the database into a non-bypassable safety net — the data-layer backstop of [Defence in depth](/blog/defence-in-depth-three-stages).

## 1. Stopping SQL Injection (SQLi) with parameterized queries

**SQL Injection (SQLi)** occurs when untrusted input is concatenated into a SQL string so the database parser interprets user data as SQL syntax. Always separate SQL code from data with **parameterized queries** (bind parameters):

```ts
// BAD: attacker passes id = "' OR '1'='1" and dumps every tenant's invoices
const rows = await db.query(`SELECT * FROM invoices WHERE id = '${req.params.id}'`);

// GOOD: $1 is transmitted out-of-band as a data value, never parsed as SQL
const rows = await db.query(
  'SELECT id, amount_cents, status FROM invoices WHERE id = $1 AND tenant_id = $2',
  [req.params.id, req.auth.tenantId],
);
```

Watch out for the **dynamic identifier trap**: bind parameters (`$1`) only work for *values*, not column names or `ORDER BY` directions. If a query lets users choose a sort column, map the input through a strict allowlist:

```ts
const SORT_COLUMNS: Record<string, string> = {
  created_at: 'created_at',
  amount: 'amount_cents',
};
const sortColumn = SORT_COLUMNS[req.query.sort as string] ?? 'created_at';
```

Even when using an **Object-Relational Mapper (ORM)** such as Prisma or Drizzle, audit every `sql.raw()` or `$queryRawUnsafe()` call — that is where modern SQLi bugs hide.

## 2. Multi-tenant isolation: PostgreSQL RLS vs app-level `tenant_id`

In a multi-tenant SaaS, the most severe authorization bug is cross-tenant **Insecure Direct Object Reference (IDOR)** (see [Authentication, authorization and IDOR](/blog/authn-authz-and-idor)). Relying solely on developers remembering `AND tenant_id = $2` in every single query fails over time as new reporting endpoints and background workers are added.

PostgreSQL **Row-Level Security (RLS)** enforces tenant isolation inside the query engine itself:

```sql
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON invoices
  USING (tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::uuid)
  WITH CHECK (tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::uuid);
```

At the start of each authenticated request, wrap the database work in a transaction and bind the tenant context with `SET LOCAL` (which automatically clears when the transaction ends):

```ts
await db.transaction(async (tx) => {
  await tx.query("SELECT set_config('app.current_tenant_id', $1, true)", [req.auth.tenantId]);
  // Even if a developer forgets WHERE tenant_id = ..., PostgreSQL filters every row
  const invoices = await tx.query('SELECT id, amount_cents FROM invoices');
  return invoices;
});
```

### Operational trade-offs of RLS

- **Connection pooling (PgBouncer):** Never use session-level `SET` (`is_local = false`) with transaction-pooled connections — the previous tenant's ID would linger on the pooled connection and leak to the next request! Always use `set_config(..., true)` (`SET LOCAL`) inside an explicit transaction.
- **Performance and indexing:** RLS appends the policy predicate to every query plan. Always index `tenant_id` (ideally as the leading column of composite indexes like `(tenant_id, created_at)`) and check `EXPLAIN ANALYZE` on heavy queries.
- **Defense in depth, not replacement:** Keep explicit `WHERE tenant_id = $2` in your application queries *and* enforce RLS in PostgreSQL. If the app context is unset, `NULLIF(..., '')` evaluates to `NULL` and PostgreSQL fails closed (returning zero rows).

## 3. Enforcing immutability with triggers

When your SaaS promises that finalized invoices, saved project snapshots, or audit logs can never be edited or silently deleted, enforce that rule at two layers:

1. **API layer:** return `405 Method Not Allowed` on mutating routes.
2. **Database layer:** attach triggers blocking `UPDATE`, `DELETE`, and `TRUNCATE`:

```sql
CREATE FUNCTION forbid_audit_mutation() RETURNS trigger AS $$
BEGIN
  RAISE EXCEPTION 'audit_logs rows are immutable';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER audit_logs_immutable_row
  BEFORE UPDATE OR DELETE ON audit_logs
  FOR EACH ROW EXECUTE FUNCTION forbid_audit_mutation();

CREATE TRIGGER audit_logs_immutable_truncate
  BEFORE TRUNCATE ON audit_logs
  FOR EACH STATEMENT EXECUTE FUNCTION forbid_audit_mutation();
```

Now even a buggy migration script or a future engineer running an ad-hoc query through the application role cannot silently rewrite history.

## 4. Least-privilege database roles

Never run your web API as the PostgreSQL `postgres` superuser (a superuser bypasses RLS, triggers owned by others, and can even execute OS commands via `COPY ... PROGRAM`). Split database identities by responsibility:

- **`migrator` role:** owns schemas and tables; runs **Data Definition Language (DDL)** (`CREATE`, `ALTER`, `DROP`) only during deployment pipelines.
- **`app_user` role:** runs **Data Manipulation Language (DML)** only (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) on specific tables, with `NOBYPASSRLS` and **no** `UPDATE` or `DELETE` grants on append-only tables like `audit_logs`.
- **`readonly_analytics` role:** `SELECT` only on read replicas or sanitized views.

If an attacker discovers a SQLi bug or leaks an application connection string, the blast radius stops at `app_user`'s grants.

## 5. Safe exceptions with `SECURITY DEFINER` and the `search_path` hijack

Real products eventually face explicit exceptions to immutability — for example, a **General Data Protection Regulation (GDPR)** account-erasure request or a tenant permanently deleting their workspace. Handing `app_user` raw `DELETE` privileges on protected tables would weaken every other route.

Instead, encapsulate that single workflow in a PostgreSQL **`SECURITY DEFINER`** function owned by a privileged role, which runs with the *owner's* permissions rather than the caller's. However, a naive `SECURITY DEFINER` function introduces a classic privilege-escalation vulnerability: **`search_path` hijacking**.

```sql
-- BAD: no SET search_path! If an attacker can create objects in pg_temp or a
-- writable schema earlier in search_path, they can shadow operators/functions
-- and execute arbitrary SQL as the privileged owner.
CREATE FUNCTION delete_project_unsafe(p_project_id uuid) RETURNS void
LANGUAGE plpgsql SECURITY DEFINER AS $$
BEGIN
  DELETE FROM projects WHERE id = p_project_id;
END;
$$;
```

Always lock `search_path` explicitly on every `SECURITY DEFINER` function, schema-qualify table references, verify ownership inside the function, and revoke default `PUBLIC` execute rights:

```sql
-- GOOD: pinned search_path, schema-qualified tables, explicit ownership check
CREATE FUNCTION delete_project_permanently(p_tenant_id uuid, p_project_id uuid) RETURNS void
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = pg_catalog, pg_temp
AS $$
BEGIN
  IF NOT EXISTS (
    SELECT 1 FROM public.projects
    WHERE id = p_project_id AND tenant_id = p_tenant_id
  ) THEN
    RAISE EXCEPTION 'project not found for tenant';
  END IF;

  UPDATE public.projects SET deleting_at = now() WHERE id = p_project_id;
  DELETE FROM public.projects WHERE id = p_project_id;
END;
$$;

REVOKE ALL ON FUNCTION delete_project_permanently(uuid, uuid) FROM PUBLIC;
GRANT EXECUTE ON FUNCTION delete_project_permanently(uuid, uuid) TO app_user;
```

Setting `search_path = pg_catalog, pg_temp` (putting `pg_temp` *last*, or setting `search_path = ''` and qualifying everything) guarantees that built-in PostgreSQL operators and functions always resolve to `pg_catalog` first and cannot be shadowed by untrusted schemas.

## CI verification

Run database security assertions in **Continuous Integration (CI)** against a real PostgreSQL instance connected as `app_user` (never as `postgres`):

- Seed two tenants (`tenant_a`, `tenant_b`), set `app.current_tenant_id` to `tenant_a`, and assert `SELECT * FROM invoices` returns zero rows from `tenant_b` — and returns zero rows overall when `app.current_tenant_id` is unset.
- Attempt `UPDATE` and `DELETE` on `audit_logs` as `app_user` and assert PostgreSQL raises a permission or immutability exception.
- Query `pg_roles` to verify `app_user` has `rolsuper = false` and `rolbypassrls = false`.
- Call `delete_project_permanently(tenant_a, project_b_id)` and assert the cross-tenant deletion is rejected.

> [!PRINCIPLE] Core principle
> Enforce critical invariants where the data lives. Parameterized queries stop SQL injection, RLS fails closed on missing tenant filters, immutability triggers and least-privilege roles bound blast radius, and `SECURITY DEFINER` functions with a pinned `search_path` keep privileged exceptions narrow and auditable.

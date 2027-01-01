---
title: "Database-level integrity: triggers, least-privilege roles and SECURITY DEFINER"
date: 2026-12-31
summary: Moving critical invariants down into PostgreSQL so a bug in application code cannot rewrite history or leak rows.
series: web-security
order: 403
part: Backend, data and edge
draft: false
---

**What you'll learn:** why application-layer checks alone cannot guarantee immutability, how PostgreSQL triggers and least-privilege roles enforce hard boundaries, and how to allow explicit user-initiated deletions safely with `SECURITY DEFINER`.

Your API code changes every week. A rushed refactor can accidentally drop a `WHERE` clause or overwrite a row that should never change. Putting your strongest invariants **inside PostgreSQL itself** turns the database into the final safety net.

## Enforcing immutability with triggers

When a product promises that saved versions or audit logs can never be edited or silently deleted, enforce that promise in two places:

1. **API layer:** return `405 Method Not Allowed` on mutating endpoints.
2. **Database layer:** attach a trigger that rejects `UPDATE`, `DELETE`, and `TRUNCATE` on the table:

```sql
CREATE FUNCTION forbid_version_mutation() RETURNS trigger AS $$
BEGIN
  RAISE EXCEPTION 'versions are immutable';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER versions_immutable
  BEFORE UPDATE OR DELETE ON versions
  FOR EACH ROW EXECUTE FUNCTION forbid_version_mutation();
```

Now even a buggy migration script or a future developer writing a bad SQL query in a route handler cannot silently rewrite history.

## Least-privilege database roles

Do not run your web API as the PostgreSQL `postgres` superuser:

- **Migration role:** runs schema changes (`CREATE`, `ALTER`, `DROP`) only during deploys.
- **Application role:** holds only `SELECT`, `INSERT`, `UPDATE`, `DELETE` on the specific tables it needs — and **no** `UPDATE` or `DELETE` privileges at all on append-only tables.

Even if an attacker finds a SQL injection bug, the blast radius stops at the application role's permissions.

## Safe exceptions with `SECURITY DEFINER`

Real products eventually face legal or user requests like *"delete my entire account"* or *"permanently delete this brand."* That is an explicit exception to immutability.

Instead of handing the application role `DELETE` permission on `versions` (which opens the door for every route), wrap the exact deletion workflow inside a PostgreSQL **`SECURITY DEFINER`** function owned by a privileged role:

- Verify the caller owns the account or brand inside the function.
- Mark the parent row as deleting and cascade safely in one transaction (and enqueue async object-storage cleanup).
- Grant `EXECUTE` on that single function to the application role — nothing else.
- Always set an explicit `search_path = public, pg_temp` inside `SECURITY DEFINER` functions so an attacker cannot shadow built-in functions.

> [!PRINCIPLE] Core principle
> Enforce invariants where the data lives. Parameterized queries stop SQL injection; least-privilege roles, immutability triggers, and tightly scoped `SECURITY DEFINER` functions ensure one app bug cannot corrupt history.

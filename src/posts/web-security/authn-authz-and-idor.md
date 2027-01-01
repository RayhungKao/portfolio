---
title: "Authentication vs authorization: preventing IDOR and cross-tenant leaks"
date: 2026-12-31
summary: Why a valid login token does not stop a user from reading someone else's data, and why returning 404 instead of 403 closes enumeration leaks.
series: web-security
order: 301
part: Identity, access and APIs
draft: false
---

**What you'll learn:** the difference between authentication and authorization, how Insecure Direct Object Reference (IDOR) becomes the most common API vulnerability, and how to prove tenant isolation with end-to-end tests.

- **Authentication (AuthN)** answers *who are you?* (missing or invalid token → `401 Unauthorized`).
- **Authorization (AuthZ)** answers *are you allowed to touch this specific resource?*

Many apps get AuthN right and still leak every customer's data because a route checks *that* you are logged in, not *whether you own the record* in the URL.

## How IDOR happens

Suppose an authenticated attacker (Account B) calls an endpoint with Account A's resource ID:

```http
GET /v1/brands/brand_from_account_A
Authorization: Bearer <valid_token_for_account_B>
```

If the query is simply `SELECT * FROM brands WHERE id = $1`, Account B just read Account A's data using a completely legitimate login token. Using UUIDs instead of sequential integers makes guessing harder, *not* impossible — IDs leak in logs, referrer headers, and shared links.

## Always scope queries to the caller

The reliable fix puts the ownership check directly inside every read, update, and delete query:

```sql
SELECT *
FROM brands
WHERE id = $1
  AND account_id = $2;
```

Do this for **every resource type** — not just the top-level object, but also child versions, variants, uploaded assets, tokens, and saved reports.

## Return `404`, not `403`, for foreign IDs

When Account B requests a resource belonging to Account A:

- Returning **`403 Forbidden`** confirms the ID exists.
- Returning **`404 Not Found`** makes a foreign ID indistinguishable from a non-existent one, preventing ID enumeration.

Reserve `401` for missing/invalid credentials and `403` for cases where the caller is *known* to be denied a general capability (for example an origin check refusal or a plan limit).

## Prove it in e2e tests

Write one test per resource category that signs in as Account A, creates a resource, signs in as Account B, and calls the endpoint with Account A's ID. Assert `404` on every read, update, and delete.

> [!PRINCIPLE] Core principle
> Every endpoint that takes a resource ID must prove ownership in the same query as the lookup. Answer `404` when another account's ID is requested so you never leak existence.

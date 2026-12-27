---
name: ipongjkbase-api-database
description: Complete API and database engineering skill by ipongjkbase — REST API design, authentication and authorization, pagination, filtering, error contracts, versioning, idempotency, rate limiting, SQL schema design, normalization, migrations, indexing, query optimization, transactions, caching, security, observability, backup, and testing. Use when designing, building, reviewing, debugging, or scaling an API or its database.
version: 1.0.0
author: ipongjkbase
license: MIT
---

# IpongJkBase API & Database — Complete Engineering Skill

One skill for the whole backend surface: design an API people can use
without guessing, model data so it stays true under load, migrate without
downtime, cache without serving lies, and test so a deploy is boring.

Core rule of this skill, never break it:

> **The contract is the product. Every endpoint, field, error, and table
> must be predictable, documented, and safe to retry — or it is not done.**

## 0. Guardrails (read first, every time)

- Never put secrets, tokens, passwords, or connection strings in code,
  logs, error messages, URLs, or client responses. Load them from the
  environment or a secret manager, and rotate anything that was exposed.
- Never trust client input. Validate type, length, range, and format on
  the server, even if the client already validated it.
- Never build SQL by string concatenation. Use parameterized queries or
  a query builder that parameterizes for you.
- Never return more data than the caller is allowed to see. Authorization
  is checked per object, not only per endpoint.
- Never run a destructive migration, a bulk delete, or a production data
  fix without a backup, a dry run, and a written rollback plan.
- Prefer boring, proven choices. A new database, queue, or framework must
  earn its place with a measured problem it solves.

## 1. Start from the use case, not the tables

Before writing any endpoint or schema, answer in writing:

1. Who calls this — a browser, a mobile app, another service, a partner?
2. What are the five most common operations, and how often do they run?
3. What must never be wrong, even under retries and partial failure?
   Money, inventory, and permissions usually belong here.
4. What can be eventually consistent, and for how long?
5. How big will this get in a year: rows, requests per second, payload size?
6. Who owns each piece of data, and who is allowed to change it?

Write these answers down. They decide caching, indexing, pagination style,
and whether you need transactions, queues, or neither. Designing tables
first and endpoints second usually produces an API that leaks the schema
and breaks every time the schema improves.

## 2. REST API design

### 2.1 Resources and URLs

- Model nouns, not verbs: `/orders`, `/orders/{id}`, `/orders/{id}/items`.
- Use plural collection names and stable, opaque IDs. Do not expose
  sequential database IDs when guessing them would leak volume or invite
  enumeration; a UUID or similar opaque identifier is safer for public APIs.
- Nest only one level deep for ownership (`/projects/{id}/tasks`). Deeper
  nesting makes URLs brittle; use query filters instead.
- Actions that are not plain create/read/update/delete get a clear
  sub-resource or action name: `POST /orders/{id}/cancel`,
  `POST /payments/{id}/refund`. Document what state change they cause.
- Keep URLs lowercase, hyphenated, and free of file extensions and verbs
  like `/getUser` or `/deleteOrder`.

### 2.2 Methods and status codes

| Method | Meaning | Safe | Idempotent | Typical success |
|---|---|---|---|---|
| GET | Read | Yes | Yes | 200 |
| POST | Create or trigger an action | No | No, unless keyed | 201 or 202 |
| PUT | Replace a resource fully | No | Yes | 200 |
| PATCH | Update selected fields | No | Not guaranteed | 200 |
| DELETE | Remove a resource | No | Yes | 200 or 204 |

- `201 Created` returns the created resource and a `Location` header.
- `202 Accepted` means work was queued, not finished. Return a status
  resource the client can poll, or send a webhook when it completes.
- `204 No Content` returns no body. Do not send JSON with a 204.
- `400` malformed request, `401` not authenticated, `403` authenticated
  but not allowed, `404` not found (also used to hide existence),
  `409` conflict with current state, `422` valid JSON but invalid values,
  `429` rate limited, `500` your bug, `503` temporarily unavailable.
- Never return `200` with an error object inside. Clients, caches, and
  monitors all trust the status code.

### 2.3 Request and response shape

- Use JSON with `Content-Type: application/json`. Reject other content
  types on write endpoints instead of guessing.
- Field names are `snake_case` or `camelCase` — pick one, everywhere,
  forever. Mixing them is a bug factory.
- Timestamps are ISO 8601 in UTC with timezone: `2026-12-28T03:39:00Z`.
  Never send local times without an offset, and never send epoch seconds
  in one field and ISO strings in another.
- Money is an integer in the smallest unit plus a currency code, or a
  decimal string. Never a floating-point number.
- Booleans are true/false, not 0/1 or "yes". Null means "no value";
  omit a field only when absence itself has a documented meaning.
- Wrap collections with metadata, return single resources directly:

```json
{
  "data": [ { "id": "ord_123", "status": "paid" } ],
  "pagination": { "next_cursor": "eyJpZCI6MTIzfQ", "has_more": true }
}
```

- Do not leak internal column names, stack traces, SQL, file paths, or
  other tenants' data in any response, including errors.

### 2.4 Filtering, sorting, and searching

- Filters are query parameters with documented names:
  `?status=paid&created_after=2026-01-01T00:00:00Z`.
- Allowlist filterable and sortable fields. Never pass a client-supplied
  column name straight into SQL or an ORM ordering clause.
- Default sort is deterministic (for example `created_at` then `id`) so
  pagination is stable. Document every supported sort.
- Free-text search is a separate, explicitly named parameter (`?q=`)
  backed by a real search index or full-text index — not a leading-wildcard
  `LIKE '%term%'` scan on a large table.
- Unknown query parameters: either ignore them consistently or reject
  them consistently. Document the choice; silent inconsistency confuses
  every client.

## 3. Pagination

Pick one style per collection and document it.

### 3.1 Cursor pagination (default for large or live data)

- The cursor encodes the last seen sort key, for example
  `(created_at, id)`. It is opaque: clients pass it back unchanged and
  never build their own.
- Query with a keyset condition, not an offset:

```sql
SELECT id, status, created_at
FROM orders
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT $3;
```

- Fetch `limit + 1` rows to compute `has_more` without a count query.
- Cursor pagination stays fast and stable while rows are inserted.
  Its cost: no random page jumps and no exact total unless you count
  separately.

### 3.2 Offset pagination (small, stable, admin-style lists)

- `?limit=50&offset=100` is simple and allows page numbers.
- It gets slower as offset grows and can skip or repeat rows when data
  changes between pages. Cap the maximum offset you will serve.
- If you return `total`, be honest about its cost: an exact count on a
  huge filtered table can be the most expensive query in the request.
  A cached or approximate total is often the right trade-off, labelled as such.

### 3.3 Rules for both

- Default `limit` is modest (20–50). Maximum `limit` is enforced
  server-side (for example 100 or 200); asking for more is clamped or
  rejected, never honoured blindly.
- `limit=0`, negative, or non-numeric values are a `400`, not a crash.
- Pagination metadata always tells the client how to get the next page
  and whether one exists.

## 4. Error contract

One error shape for the whole API, no exceptions:

```json
{
  "error": {
    "code": "validation_failed",
    "message": "The request contains invalid fields.",
    "details": [
      { "field": "email", "issue": "must be a valid email address" }
    ],
    "request_id": "req_9f2c1a"
  }
}
```

- `code` is a stable machine-readable string clients can branch on.
  Never change a published code's meaning; add a new code instead.
- `message` is for humans and may be reworded. Clients must not parse it.
- `details` lists every invalid field at once, so a form can be fixed in
  one round trip instead of five.
- `request_id` appears in every response (header and error body) and in
  your logs, so a user report can be traced in seconds.
- Validation errors are `422` (or consistently `400` — choose one),
  authentication failures `401`, permission failures `403`, missing or
  hidden resources `404`, state conflicts `409`, rate limits `429` with
  a `Retry-After` header.
- Internal errors return a generic message. The real exception, SQL, and
  stack trace go to server logs keyed by `request_id`, never to the client.
- Document every error code an endpoint can return, next to the endpoint.

## 5. Authentication and authorization

### 5.1 Authentication — who are you?

- Browser apps: session cookies that are `HttpOnly`, `Secure`, and
  `SameSite`, with CSRF protection on state-changing requests.
- APIs and mobile apps: short-lived access tokens plus rotating refresh
  tokens, or well-scoped API keys for server-to-server calls.
- Passwords are hashed with a modern password hash (Argon2id or bcrypt),
  salted per user, never stored or logged in plain text, never emailed.
- Tokens carry an expiry, an issuer, and an audience, and are verified on
  every request. A token that never expires is a permanent backdoor.
- API keys are shown once at creation, stored hashed, scoped to the
  minimum permissions, and revocable per key. Prefix keys so leaked keys
  are recognisable in logs and secret scanners.
- Login, password reset, and token endpoints get strict rate limits,
  generic error messages ("invalid credentials", never "that email is
  not registered"), and lockout or delay after repeated failures.
- Support revocation: logout, password change, and "sign out everywhere"
  must actually invalidate sessions or refresh tokens server-side.

### 5.2 Authorization — what may you do?

- Check permission on every request and every object. Knowing an ID is
  not permission to read or change it; this is the classic broken
  object-level authorization bug.
- Model roles and scopes explicitly: `orders:read`, `orders:write`,
  `admin`. Default to deny; grant the minimum each client needs.
- Multi-tenant systems scope every query by tenant. The tenant comes from
  the authenticated identity, never from a client-supplied parameter that
  is trusted without checking membership.
- Return `404` instead of `403` when revealing that a resource exists
  would itself leak information.
- Write authorization tests for the negative cases: user A cannot read,
  update, or delete user B's resource, by ID, by list, or by search.

## 6. Idempotency, retries, and concurrency

- Networks fail after the server commits but before the client sees the
  response. Assume every write will be retried.
- For creates and payments, accept an `Idempotency-Key` header. Store the
  key with a hash of the request and the stored response; a retry with
  the same key returns the original result instead of creating a duplicate.
  The same key with a different body is a `409`.
- Idempotency records expire after a documented window (for example
  24 hours) and are scoped per account.
- Use optimistic locking for concurrent edits: a `version` column or an
  `ETag`/`If-Match` pair. A stale update returns `409` with the current
  state instead of silently overwriting someone else's change.
- State machines make illegal transitions impossible: an order moves
  `pending -> paid -> shipped`, never `shipped -> pending`. Enforce the
  transitions in one place and test every forbidden jump.
- Background jobs are idempotent too: running a job twice produces the
  same final state as running it once.

## 7. Rate limiting and abuse control

- Limit by identity first (account, API key), then by IP for anonymous
  traffic. A single NAT or office IP must not throttle every user behind it.
- Return `429` with `Retry-After` and, where useful, limit/remaining/reset
  headers. Document the limits before clients hit them in production.
- Stricter limits on expensive or sensitive endpoints: login, password
  reset, search, export, report generation, and anything that sends email
  or SMS.
- Cap payload size, array length, nesting depth, and query complexity.
  Reject oversized bodies early, before parsing them fully.
- Timeouts everywhere: client, server, database statement, and downstream
  calls. A request with no timeout is a resource leak waiting for traffic.

## 8. Versioning and compatibility

- Version in the URL (`/v1/orders`) or a header — pick one and be
  consistent. URL versioning is the easiest for clients to see and cache.
- Additive changes are safe: new optional fields, new endpoints, new enum
  values only if clients are told to tolerate unknown values.
- Breaking changes need a new version: removing or renaming a field,
  changing a type, tightening validation, changing error codes, or
  changing pagination semantics.
- Deprecate in the open: announce, mark in docs and response headers,
  measure remaining traffic, then remove on the announced date. Never
  silently break a published contract.
- Keep a changelog clients can actually read, with dates and migration
  notes for every version.

## 9. SQL schema design

### 9.1 Modelling rules

- Every table has a primary key. Prefer a surrogate key (`id`) plus
  unique constraints on natural keys (email, slug, external reference).
- Normalize first: each fact stored once, in one table, referenced by
  foreign key. Denormalize later, deliberately, for a measured read
  problem — and document how the copies stay in sync.
- Foreign keys are real constraints, not conventions. Choose `ON DELETE`
  behaviour on purpose: restrict by default, cascade only where the child
  truly cannot exist without the parent.
- `NOT NULL` is the default. A nullable column needs a reason, and its
  meaning ("unknown" vs "not applicable" vs "not yet set") is documented.
- Types carry meaning: `timestamptz` for moments, `date` for calendar
  days, `numeric` or integer minor units for money, `boolean` for flags,
  an enum or a checked text column for status, `jsonb` only for genuinely
  schemaless data — not as a substitute for modelling.
- Add `created_at` and `updated_at` to every important table. Add
  `deleted_at` only if soft delete is a real product requirement, and
  remember every query must then filter it, forever.
- Unique constraints enforce business rules the application cannot be
  trusted to enforce under concurrency: one active subscription per user,
  one redemption per coupon per account, one row per external ID.

### 9.2 Naming

- Tables plural and lowercase with underscores: `order_items`.
- Columns lowercase with underscores; foreign keys are
  `<singular>_id`: `order_id`, `customer_id`.
- Constraints and indexes get explicit names you can recognise in an
  error message at 3 a.m.
- No reserved words, no mixed case, no abbreviations only the author
  understands.

### 9.3 Example shape

```sql
CREATE TABLE customers (
  id          uuid PRIMARY KEY,
  email       text NOT NULL,
  status      text NOT NULL DEFAULT 'active'
              CHECK (status IN ('active', 'suspended', 'closed')),
  created_at  timestamptz NOT NULL DEFAULT now(),
  updated_at  timestamptz NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX customers_email_key ON customers (lower(email));

CREATE TABLE orders (
  id           uuid PRIMARY KEY,
  customer_id  uuid NOT NULL REFERENCES customers (id),
  status       text NOT NULL DEFAULT 'pending'
               CHECK (status IN ('pending', 'paid', 'shipped', 'cancelled')),
  total_minor  bigint NOT NULL CHECK (total_minor >= 0),
  currency     char(3) NOT NULL,
  version      integer NOT NULL DEFAULT 1,
  created_at   timestamptz NOT NULL DEFAULT now(),
  updated_at   timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX orders_customer_created_idx
  ON orders (customer_id, created_at DESC, id DESC);
```

## 10. Migrations

- Every schema change is a versioned, reviewed migration file in the
  repository. No manual production DDL, ever — if it is not in a
  migration, it did not happen.
- Migrations run automatically on deploy, in order, exactly once, and
  fail the deploy loudly if they fail.
- Expand, migrate, contract for anything risky:
  1. **Expand** — add the new column/table/index; old code still works.
  2. **Migrate** — deploy code that writes both shapes; backfill in
     small batches; verify counts and checksums.
  3. **Contract** — after the new shape is proven, drop the old shape in
     a later migration.
- Adding a column with a constant default is usually cheap; adding one
  that rewrites a huge table, or an index without a concurrent build,
  locks writes. Know your database's locking behaviour before you run it.
- Build large indexes concurrently / online where the database supports
  it, and expect to retry if the build fails.
- Backfills are batched, resumable, rate-limited, and idempotent. A
  single `UPDATE` over fifty million rows is an outage with extra steps.
- Every migration states its rollback: a reverse migration, or an honest
  note that rollback means restoring from backup. Test migrations against
  a production-sized copy, including the rollback.
- Never edit a migration that has already run anywhere. Write a new one.

## 11. Indexing and query performance

- Index for the queries you actually run. The leftmost columns of a
  composite index must match the equality filters, then the range or
  sort column: `(customer_id, status, created_at DESC)`.
- Every foreign key that you join or filter on gets an index. Every
  unique business rule gets a unique index, which doubles as its guard.
- Partial indexes serve hot subsets: active rows, unpaid orders, pending
  jobs. Expression indexes serve computed lookups: `lower(email)`.
- Too many indexes slow every write and bloat storage. Remove indexes
  nothing uses; check usage statistics before and after.
- Read the query plan (`EXPLAIN ANALYZE`) before and after a fix. Look
  for sequential scans on large tables, huge row estimates that miss
  reality, sorts spilling to disk, and nested loops over big inputs.
- Fix the N+1 problem at the source: eager-load relations, batch with
  `WHERE id IN (...)`, or use a join. One query per row in a list is a
  latency and load bug that grows with success.
- Select only the columns you need. `SELECT *` on wide tables wastes
  memory, network, and cache, and breaks when columns are added.
- Keep statistics fresh (autovacuum/analyze), watch table and index
  bloat, and set a statement timeout so one bad query cannot take the
  database down with it.
- Pagination, counts, and search are queries too — they get the same
  plan-checking discipline as everything else.

## 12. Transactions and consistency

- A transaction wraps one business operation that must succeed or fail
  as a unit: debit and credit, order and its items, stock decrement and
  reservation. Keep transactions short; never hold one open across a
  network call or user think-time.
- Know your isolation level and what it does not prevent. Read committed
  stops dirty reads; it does not stop two concurrent updates from both
  passing a check-then-write race. Use unique constraints, atomic
  updates (`UPDATE ... SET stock = stock - 1 WHERE stock > 0`), row
  locks (`SELECT ... FOR UPDATE`), or serializable isolation where the
  invariant demands it.
- Lock rows in a consistent order everywhere to avoid deadlocks, and
  retry the whole transaction on a serialization or deadlock error —
  with a small bounded retry count and jitter.
- The outbox pattern keeps the database and downstream events in sync:
  write the event row in the same transaction as the change, then a
  relay publishes it. No dual writes to a database and a broker hoping
  both succeed.
- Eventual consistency is a product decision, not an accident. If a
  read can be stale, say how stale, and design the UI and API so users
  are not misled.

## 13. Caching

Cache to remove measured load or latency, in this order of preference:

1. **HTTP caching** — `ETag`/`If-None-Match` for conditional GETs,
   `Cache-Control` with honest `max-age`, `private` for anything
   user-specific, `no-store` for secrets and sensitive data.
2. **Application cache** — computed values, reference data, rendered
   fragments, keyed by every input that changes the result, including
   tenant and permissions.
3. **Database buffer cache** — enough memory for the hot working set is
   often the cheapest performance you will ever buy.

Rules that keep caching from becoming a correctness bug:

- Every cache entry has a TTL and an invalidation story. "Cache forever
  and clear manually" is not a story.
- Never cache authorized responses under a shared key. One user's data
  served to another user is a security incident, not a performance win.
- Guard against stampedes: when a hot key expires, one request rebuilds
  it while others serve stale or wait briefly (request coalescing,
  stale-while-revalidate, or a lock with a timeout).
- Cache misses must be safe: the system works, slower, with the cache
  completely empty or down. Test that.
- Measure hit rate and staleness. A cache with a low hit rate is just
  extra infrastructure; a cache serving wrong data is worse than none.
- Negative results (not-found) may be cached briefly, with a short TTL,
  so a newly created resource appears quickly.

## 14. Security checklist

- Transport: HTTPS everywhere, HSTS, no mixed content, certificates
  renewed automatically and monitored before they expire.
- Injection: parameterized queries everywhere; allowlisted sort/filter
  fields; no shell commands built from request data; output encoding
  where responses are rendered as HTML.
- Authentication: strong password hashing, rate-limited login and reset,
  generic credential errors, expiring and revocable tokens, MFA support
  for sensitive accounts.
- Authorization: per-object checks, tenant scoping in every query,
  default-deny roles, negative tests for cross-user access.
- Data exposure: response allowlists (serialize named fields, never dump
  the row), no secrets or internal IDs in errors, logs scrubbed of
  tokens, passwords, and personal data.
- Input limits: body size, field length, array size, file type and size
  for uploads, with uploaded files stored outside the web root and
  served with safe content types.
- Headers: `Content-Security-Policy`, `X-Content-Type-Options: nosniff`,
  frame protection, and a referrer policy appropriate to the app.
- Dependencies: pinned versions, automated vulnerability alerts, and a
  routine for updating — an unpatched library is an open door with a CVE
  number on it.
- Audit trail: who changed what, when, from where, for security-relevant
  actions. Append-only where possible, retained per policy.
- Backups are a security control: encrypted, access-controlled, and
  tested by restoring them (see section 16).

## 15. Observability

- Structured logs with `request_id`, route, status, latency, and account
  ID — never secrets or full personal data. One log line per request is
  worth more than a hundred debug prints.
- Metrics that matter: request rate, error rate by code, latency
  percentiles (p50/p95/p99, not just averages), database query time,
  connection pool saturation, cache hit rate, queue depth, and job lag.
- Health checks split liveness (process is up) from readiness (can serve
  traffic: database reachable, migrations applied). Load balancers use
  readiness; restart policies use liveness.
- Alerts fire on user-visible symptoms — error budget burn, p99 latency,
  failed jobs — not on every CPU wiggle. Every alert links to a runbook
  a tired human can follow.
- Traces connect one request across services and into its queries, so
  "the API is slow" becomes "this query, on this table, since this deploy".

## 16. Backup, recovery, and data safety

- Automated backups with a retention policy, stored separately from the
  primary database, encrypted at rest and in transit.
- Point-in-time recovery where the data justifies it, and a documented
  recovery point objective (how much data loss is acceptable) and
  recovery time objective (how long restore may take).
- A backup that has never been restored is a hope, not a backup. Restore
  drills run on a schedule, into an isolated environment, and are timed.
- Deletion is designed, not improvised: account deletion, data export,
  and retention rules are implemented and tested, including what happens
  to backups and audit logs.
- Production data does not travel to laptops. Debugging uses anonymized
  or synthetic data; access to production is least-privilege, logged,
  and time-boxed.

## 17. Testing

Test the contract and the invariants, not the implementation details.

- **Unit tests** for pure logic: validation, pricing, state transitions,
  permission rules. Fast, numerous, no database.
- **Integration tests** against a real database (same engine and major
  version as production), with migrations applied from scratch. Mocks
  cannot catch a broken constraint, a bad index, or a locking bug.
- **Contract tests** for every endpoint: success shape, each documented
  error code, pagination behaviour, auth failures, and cross-user
  authorization failures.
- **Migration tests**: apply up, verify data survives, apply rollback or
  the contract step, on a dataset shaped like production.
- **Idempotency and concurrency tests**: retry the same create twice,
  update the same row from two connections, cancel an already-cancelled
  order. Assert one final correct state.
- **Load tests** before launch and after big changes: realistic mix,
  realistic data volume, measured p95/p99 and database load, with a
  stated pass bar. A test on an empty database proves nothing.
- Test data is built by factories or fixtures in code, never copied from
  production. Each test cleans up or runs in a rolled-back transaction
  so suites are repeatable in any order.
- CI runs the suite on every change and blocks merge on failure. A flaky
  test is fixed or deleted, never retried into silence.

## 18. Documentation

- An OpenAPI (or equivalent) description generated from, or checked
  against, the real implementation — docs that drift from code are worse
  than no docs.
- Every endpoint documents: purpose, auth required, parameters, request
  example, success response, every error code, pagination, rate limits,
  and idempotency behaviour.
- A getting-started path a new developer can finish in minutes: get a
  key, make one call, see a real response, handle one error.
- A changelog and deprecation notices clients can subscribe to.
- Internal docs record the decisions: why this schema, why this cache,
  what was tried and rejected. Future you is a different person; leave
  them the reasoning, not just the result.

## 19. Review checklist (use before shipping)

API:

- [ ] URLs are nouns, methods and status codes are honest, no `200` errors
- [ ] One error shape, stable codes, `request_id` everywhere
- [ ] Pagination bounded, deterministic sort, next-page metadata present
- [ ] Filters and sorts allowlisted; search uses a real index
- [ ] Auth on every endpoint; per-object authorization tested negatively
- [ ] Writes are idempotent or keyed; concurrent edits conflict safely
- [ ] Rate limits, payload caps, and timeouts set and documented
- [ ] Versioning and deprecation path stated; changelog updated

Database:

- [ ] Primary keys, foreign keys, unique and check constraints enforce
      the business rules, not just the application
- [ ] Types are honest: money is not float, time is `timestamptz`, status
      is constrained
- [ ] Migration is versioned, batched where large, locking-aware, and
      has a rollback story tested on production-shaped data
- [ ] Indexes match real queries; plans checked with `EXPLAIN ANALYZE`;
      no N+1 in list endpoints
- [ ] Transactions are short, lock order is consistent, retries bounded
- [ ] Cache keys include tenant/permissions, TTLs set, stampede guarded,
      system correct with the cache empty
- [ ] Backups automated, encrypted, and restore-tested
- [ ] Logs, metrics, health checks, and alerts cover the new surface

## 20. Common failure patterns and their fixes

- **Duplicate creates on retry** → idempotency keys plus unique
  constraints; return the original response.
- **List endpoint gets slower every month** → offset pagination and
  missing composite index; move to cursor pagination and index the sort.
- **One user sees another user's data** → missing per-object or tenant
  check, or a shared cache key; scope every query and key.
- **Migration locks the table at peak traffic** → expand/migrate/contract,
  concurrent index builds, batched backfills, off-peak contract step.
- **Counts and totals disagree with the rows** → denormalized counters
  updated outside the transaction; update atomically in the same
  transaction or compute from source and cache briefly.
- **Works in tests, deadlocks in production** → inconsistent lock order
  and long transactions; order locks, shorten transactions, add bounded
  retries, and load-test with concurrency.
- **Cache serves stale prices or permissions** → TTL too long or missing
  invalidation on write; invalidate on change, shorten TTL, never cache
  authorization decisions beyond a few seconds.
- **Error messages help attackers** → stack traces, SQL, and "email not
  registered" responses; generic client errors, detail only in logs.

## 21. Working style

- Measure before optimizing: a profile, a query plan, or a metric names
  the problem; then fix that problem and measure again.
- Change one thing at a time in production, behind a flag where the risk
  warrants it, with a rollback you have rehearsed.
- Write the failing test or the reproduction first for bugs, so the fix
  is proven and stays proven.
- Keep the surface small: fewer endpoints, fewer tables, fewer caches,
  each one understood. Complexity is a cost paid on every future change.
- When in doubt, choose the option that fails safely: reject the request,
  keep the old data, return the documented error — never guess with
  someone else's data.

---

*ipongjkbase-api-database v1.0.0 — original work by ipongjkbase, MIT licensed.*

# Api-Database

An original, complete API and database engineering skill by **ipongjkbase**.

**Repository:** https://github.com/IpongJkBase/Api-Database

## Skill included

| Skill | Version | Path |
|---|---|---|
| `ipongjkbase-api-database` | 1.0.0 | `skills/ipongjkbase-api-database/SKILL.md` |

## What it covers

- REST API design: resources, URLs, methods, status codes, request and
  response shapes, filtering, sorting, and search
- Pagination: cursor (keyset) and offset styles, limits, and metadata
- A single predictable error contract with stable codes and request IDs
- Authentication and authorization: sessions, tokens, API keys, roles,
  scopes, per-object checks, and multi-tenant scoping
- Idempotency keys, safe retries, optimistic locking, state machines,
  rate limiting, and abuse control
- API versioning, backward compatibility, and deprecation
- SQL schema design: normalization, keys, constraints, honest types,
  and naming
- Migrations: expand / migrate / contract, batched backfills, locking
  awareness, and rollback planning
- Indexing and query performance: composite, partial, and expression
  indexes, query plans, and fixing N+1 queries
- Transactions, isolation levels, locking order, and the outbox pattern
- Caching: HTTP caching, application cache, invalidation, and stampede
  protection
- Security checklist, observability, backup and recovery, testing
  strategy, documentation, and a pre-shipping review checklist

## Install

Copy the skill folder into your skills directory:

```text
skills/ipongjkbase-api-database/SKILL.md
```

For a local Muse-style custom skills layout, place it at:

```text
~/workspace/custom-skills/ipongjkbase-api-database/SKILL.md
```

Then invoke it whenever you design, build, review, debug, or scale an
API or its database.

## Core rule

> The contract is the product. Every endpoint, field, error, and table
> must be predictable, documented, and safe to retry — or it is not done.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 ipongjkbase.

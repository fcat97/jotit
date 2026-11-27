---
type: decision
status: accepted
date: 2026-09-10
tags: [databases]
---

# Start prototypes on SQLite

**Status:** Accepted on 2026-09-10.

## Context

I was starting a recipe-sharing prototype and kept losing the first evening
of every side project to setting up a database server, then paying for
hosting for projects I abandoned a month later.

## Options considered

### Postgres from day one

**Pros:** no migration later; same as most production systems. **Cons:**
setup time and a monthly hosting bill before I know whether the idea is any good.

### SQLite first, Postgres when needed

**Pros:** zero setup; free; the whole database is one file I can copy.
**Cons:** a migration if the project takes off; one writer at a time.

## Decision

Start every prototype on SQLite and move to Postgres only when a switching
sign appears.

## Why

Most of my prototypes never need more than one writer. The migration cost is
small and only paid by projects that succeed, which is a good problem to have.

## Consequences

Faster starts and no idle hosting bills. I must avoid SQLite-only SQL so a
later move stays cheap.

## Related

- Topic: [Postgres or SQLite for side projects](../topics/postgres-vs-sqlite-for-side-projects.md)

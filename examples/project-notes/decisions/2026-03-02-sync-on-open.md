---
type: decision
status: superseded
date: 2026-03-02
tags: [sync]
---

# Sync shared lists when the app opens

**Status:** Accepted on 2026-03-02.
**Superseded** on 2026-06-15 by [Sync shared lists in real time](2026-06-15-real-time-sync.md).

## Context

Pantry v1.0 was due on 2026-04-01 with a team of two developers. Shared
lists needed some way to keep every household member's phone up to date,
and there were four weeks left to build it.

## Options considered

### Sync when the app opens

Each time the app is opened, the phone fetches the latest list from the
server and sends its own changes. **Pros:** simple, about a week of work,
no always-on server connections. **Cons:** a list on screen can be out of
date for as long as the app stays open.

### Real-time sync

The server pushes every change to every online phone immediately.
**Pros:** lists are always current. **Cons:** needs a persistent connection
service, estimated at three weeks, leaving no time for testing.

## Decision

Sync each time the app opens.

## Why

It was the only option that fitted the release date with time to test. We
expected most households to open the app shortly before shopping, which
would make stale lists rare.

## Consequences

Simple to build and run. A list can be stale while the app stays open. We
agreed to revisit this after watching real usage.

## Related

- Topic: [How shared lists stay in sync](../topics/shared-lists.md)

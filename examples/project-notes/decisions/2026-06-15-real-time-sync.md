---
type: decision
status: accepted
date: 2026-06-15
tags: [sync]
---

# Sync shared lists in real time

**Status:** Accepted on 2026-06-15.

## Context

After v1.0 shipped, 14% of support tickets in May described the same
problem: two household members shopping at the same time both bought the
same items, because neither phone showed the other's ticks. Sync-on-open
assumed people open the app shortly before shopping. In practice they keep
it open throughout the trip.

## Options considered

### Keep sync-on-open, add a "refresh" button

**Pros:** a day of work. **Cons:** relies on people remembering to tap it
mid-shop, which the tickets suggest they won't.

### Sync every 30 seconds while the app is open

**Pros:** no new server infrastructure. **Cons:** still up to 30 seconds
stale, which is enough to grab the same item in a small shop, and constant
polling drains batteries.

### Real-time sync over a persistent connection

**Pros:** changes appear within about two seconds. **Cons:** a new
connection service to build and run, and conflicting edits become more
visible, so we need explicit conflict rules.

## Decision

Real-time sync over a persistent connection, shipping in v1.1. Text edits
to the same item are settled by last write wins; ticks and additions always
merge.

## Why

It is the only option that solves the duplicate-shopping problem. Last
write wins is simple to explain and rare in practice, because text edits are
far less common than ticks.

## Consequences

Lists are current within seconds. We now run a connection service. A text
edit can occasionally be lost without warning; support has been briefed.

## Related

- Topic: [How shared lists stay in sync](../topics/shared-lists.md)
- Supersedes: [Sync shared lists when the app opens](2026-03-02-sync-on-open.md)

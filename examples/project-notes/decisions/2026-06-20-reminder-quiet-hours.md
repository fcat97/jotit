---
type: decision
status: accepted
date: 2026-06-20
tags: [notifications]
---

# Hold reminders during quiet hours

**Status:** Accepted on 2026-06-20.

## Context

Users set reminders like "buy bread" late at night for the next day, but
often picked a time that fell overnight by mistake. In June, 40 users who
had been woken by a reminder turned off Pantry notifications entirely,
which also silenced the reminders they wanted.

## Options considered

### Send at the exact time, as now

**Pros:** predictable. **Cons:** the problem above continues.

### Ask for confirmation when a reminder is set for night time

**Pros:** keeps the exact time when it is intended. **Cons:** an extra
dialog that most users would dismiss without reading.

### Hold night-time reminders until 07:00

**Pros:** no one is woken; nothing is lost. **Cons:** a reminder genuinely
meant for 23:00 arrives late.

## Decision

Hold reminders due between 22:00 and 07:00 local time and deliver them at
07:00, grouped into one notification.

## Why

Being woken costs far more trust than a reminder arriving a few hours late.
Nobody in the support tickets wanted a grocery reminder at night.

## Consequences

Fewer people disable notifications. Reminders genuinely meant for late
evening arrive in the morning; we will add a setting if users ask.

## Related

- Topic: [When Pantry sends item reminders](../topics/item-reminders.md)

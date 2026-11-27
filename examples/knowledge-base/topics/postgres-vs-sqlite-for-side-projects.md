---
type: topic
updated: 2026-09-10
tags: [databases, side-projects]
---

# Postgres or SQLite for side projects

For a new side project, I start with SQLite: a database that is just a file,
with no server to install or run. I switch to Postgres when the project needs
several app servers writing at once, or features SQLite lacks. Most side
projects never reach that point.

## How do the two differ?

- **SQLite** lives in a single file next to the app. Nothing to set up,
  trivial to back up (copy the file), very fast for one app writing at a time.
- **Postgres** is a separate server program. More setup and hosting cost, but
  it handles many simultaneous writers, has richer data types and
  full-text search, and every hosting platform supports it.

## When is it time to switch?

- More than one app server needs to write to the same database.
- Writes are queuing up behind each other (SQLite allows one writer at a time).
- I need a Postgres-only feature, such as advanced JSON queries or extensions.

Switching later is usually an afternoon's work if the app uses an ORM or
plain SQL without SQLite-specific tricks.

## Why it is this way

- [Start prototypes on SQLite](../decisions/2026-09-10-sqlite-for-prototypes.md): the reasoning and what I gave up

## Sources

- Session on 2026-09-10 comparing both for a recipe-sharing prototype.

## History

- 2026-09-10: Page created.

---
type: topic
updated: 2026-11-20
tags: [lists, sync]
---

# How shared lists stay in sync

Pantry is a grocery-list app that a [household](../glossary.md#household)
shares. Everyone in the household can see and edit its lists, and since v1.1 a change on one phone appears on the others
within about two seconds. If two people edit the *same item's text* at the
same moment, only one edit survives, so a careful wording change can be
silently lost. Ticking items off never conflicts.

## How does it work?

Each phone keeps its own copy of the list so the app works offline, for
example in a supermarket basement with no signal. Whenever someone adds,
edits, ticks or deletes an item, the phone sends that single change to
Pantry's server. The server records it and immediately passes it on to every
other phone in the household that is online. This is what we call
[sync](../glossary.md#sync).

```mermaid
flowchart LR
  A[Phone A: tick 'milk'] --> S[Pantry server]
  S --> B[Phone B]
  S --> C[Phone C]
```

One change travels from the phone that made it, through the server, to every
other phone in the household.

## How fast do changes appear? *(since v1.1)*

Usually within two seconds while both phones are online; on a slow mobile
connection it can take up to about ten. A phone that was offline catches up
as soon as it reconnects, receiving every change it missed in the order the
server received them. Its own offline edits are sent at that moment, so for
conflict purposes they count as made when the phone reconnects, not when
they were typed.

To check which version someone is on, open **Settings > About** in the app.
Versions before v1.1 still sync only when the app opens.

Before v1.1, phones only synced when the app was opened, so a list could be
hours out of date. That was changed because households were buying the same
items twice; see [why we moved to real-time sync](../decisions/2026-06-15-real-time-sync.md).

## What happens when two people edit at once?

It depends on what they change:

- **Ticking an item off, or adding a new item**: both changes are kept.
  Two people ticking the same item simply leaves it ticked.
- **Editing an item's text** (for example "milk" to "oat milk"): Pantry uses
  [last write wins](../glossary.md#last-write-wins). The edit that reaches
  the server last is kept and the other disappears, with no warning to
  either person.
- **Deleting an item someone else is editing**: the delete wins. The other
  person's edit is discarded and the item does not come back.

> [!WARNING]
> Because text edits use last write wins, a wording change can be lost
> without anyone noticing. Support staff hearing "my edit vanished" should
> check whether another household member edited the same item at the same
> time before treating it as a bug.

## Who can see and change a list?

Every member of the household can see, add, edit, tick and delete items on
every household list. There are no per-list permissions.

> [!NOTE]
> A change is planned but not built yet: the household owner will be able to
> remove members. See "Agreed, not yet confirmed" below.

## Agreed, not yet confirmed

- The household owner will be able to remove a member, which removes their
  access to all household lists immediately *(unreleased)*. Agreed
  2026-11-20 in a planning session; not yet built.

## Why it is this way

- [Sync shared lists in real time](../decisions/2026-06-15-real-time-sync.md): replaced sync-on-open in v1.1 because stale lists caused duplicate shopping
- [Sync shared lists when the app opens](../decisions/2026-03-02-sync-on-open.md): the original v1.0 approach *(superseded)*

## Where it lives

- `app/sync/ChangeQueue.kt`: stores changes made offline and sends them when the phone reconnects
- `server/sync/broadcast.ts`: passes each change on to the other online phones in the household
- `server/sync/merge.ts`: decides which edit wins when two arrive for the same item

## Sources

- Planning session on 2026-11-20 (member removal).
- `server/sync/merge.ts` for the conflict rules.
- Release notes for v1.0 and v1.1, see the [changelog](../CHANGELOG.md).

## History

- 2026-03-02: Page created for v1.0 sync-on-open.
- 2026-06-15: Rewritten for real-time sync. ([decision](../decisions/2026-06-15-real-time-sync.md))
- 2026-07-08: Marked real-time sync as shipped in v1.1.
- 2026-11-20: Added the agreed member-removal feature.

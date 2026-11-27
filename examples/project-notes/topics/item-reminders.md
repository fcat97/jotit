---
type: topic
updated: 2026-07-08
tags: [notifications, reminders]
---

# When Pantry sends item reminders

A user can ask Pantry to remind them about an item at a set time, for
example "buy bread, Saturday 09:00". The reminder arrives as a push
notification at that time, except during [quiet hours](../glossary.md#quiet-hours)
(22:00 to 07:00 local time), when it is held and delivered at 07:00 instead.

## How does it work?

When the user sets a reminder, the phone tells Pantry's server the item and
the time. At that time the server sends a push notification to the phone,
and only to that phone, even if the item is on a shared list.

## What happens to a reminder set during quiet hours? *(since v1.1)*

It is held and delivered at 07:00 local time the next morning. Several held
reminders arrive together as one notification listing all the items, so the
user isn't woken by a burst of alerts.

The time zone is the phone's current time zone at the moment the reminder
is due, so travelling users get reminders by local time where they are.

## Why it is this way

- [Hold reminders during quiet hours](../decisions/2026-06-20-reminder-quiet-hours.md): users were turning off notifications entirely after night-time alerts

## Where it lives

- `server/reminders/scheduler.ts`: decides when each reminder is sent, including the quiet-hours delay

## Sources

- `server/reminders/scheduler.ts`.
- Support tickets summarised in the decision record.

## History

- 2026-06-20: Page created with the quiet-hours rule. ([decision](../decisions/2026-06-20-reminder-quiet-hours.md))
- 2026-07-08: Marked as shipped in v1.1.

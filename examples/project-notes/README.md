# Pantry notes

These notes explain how Pantry, a shared grocery-list app for households,
works and why it works that way. They are written for anyone joining the
project: developers, designers, support staff. No prior knowledge is assumed.
**Topics** describe how things work today. **Decisions** record what was
chosen and why. The [glossary](glossary.md) explains the terms.

## Lists and sharing

- [How shared lists stay in sync](topics/shared-lists.md): who can see and edit a list, how fast changes appear, and what happens when two people edit at once

## Notifications

- [When Pantry sends item reminders](topics/item-reminders.md): what triggers a reminder, and why some are held until morning

## Recent decisions

- 2026-06-20: [Hold reminders during quiet hours](decisions/2026-06-20-reminder-quiet-hours.md)
- 2026-06-15: [Sync shared lists in real time](decisions/2026-06-15-real-time-sync.md)
- 2026-03-02: [Sync shared lists when the app opens](decisions/2026-03-02-sync-on-open.md) *(superseded)*

## Versions

- Notes as of v1.1: https://github.com/example/pantry/tree/v1.1/docs/notes
- Notes as of v1.0: https://github.com/example/pantry/tree/v1.0/docs/notes
- [Changelog](CHANGELOG.md)

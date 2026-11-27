---
type: topic
updated: 2026-10-02
tags: [oauth, security, auth]
---

# How OAuth refresh tokens work

When you log in to an app with OAuth (the "Sign in with Google" style of
login), the app usually receives two credentials: a short-lived
[access token](../glossary.md#access-token) used on every request, and a
long-lived [refresh token](../glossary.md#refresh-token) used only to get new
access tokens. The split exists so that a stolen access token is useless
within minutes, while you still don't have to log in again every hour.

## How does it work?

1. You log in once. The app receives an access token (valid for, say, 15
   minutes) and a refresh token (valid for, say, 30 days).
2. For the next 15 minutes the app sends the access token with every request.
3. When it expires, the app quietly sends the refresh token to the login
   server and gets a fresh access token back. You notice nothing.
4. When the refresh token itself expires or is revoked, you have to log in again.

```mermaid
sequenceDiagram
  App->>Login server: refresh token
  Login server-->>App: new access token (+ new refresh token)
  App->>API: request with access token
```

The refresh token only ever goes to the login server, never to the API, which
limits where it can leak.

## What if a refresh token is stolen?

That is the dangerous case, since it can mint new access tokens for weeks.
The common defence is [token rotation](../glossary.md#token-rotation): every
use returns a *new* refresh token and invalidates the old one. If an attacker
and the real app both try to use the same old token, the login server sees
the reuse and can cancel the whole session.

> [!WARNING]
> Never store refresh tokens in browser `localStorage`, where any script on
> the page can read them. Use an HTTP-only cookie or keep them on a server.

## Open questions

- Do mobile apps need rotation if the token sits in the OS keychain? Sources
  disagree; check the current OAuth security best-practice document.
- What lifetime makes sense for a low-risk side project: 30 days or 90?

## Sources

- Learning session on 2026-10-02.
- OAuth 2.0 Security Best Current Practice (IETF), section on refresh tokens.

## History

- 2026-10-02: Page created.

# Glossary

Terms used in these notes, in alphabetical order.

## Access token

A short-lived credential an app sends with each request to prove it is
allowed to act for a user. Usually valid for minutes to an hour.
Used in: [How OAuth refresh tokens work](topics/oauth-refresh-tokens.md)

## Refresh token

A long-lived credential an app keeps privately and uses only to get a new
access token when the old one expires.
Used in: [How OAuth refresh tokens work](topics/oauth-refresh-tokens.md)

## Token rotation

Issuing a brand-new refresh token every time one is used, and invalidating
the old one.
Used in: [How OAuth refresh tokens work](topics/oauth-refresh-tokens.md)

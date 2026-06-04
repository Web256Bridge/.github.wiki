---
id: 004
title: Sign Out
method: DELETE
path: /identities/authenticate
auth_required: false
tags: [authentication, jwt, session, logout, blacklist]
category: Identity
---

# Sign Out

DELETE

## Description

Invalidates the current refresh token by blacklisting it and clears the refresh token cookie. The access token is not invalidated — it remains valid until it expires naturally.

## Path

`DELETE /identities/authenticate`

## Headers

This request does not expect additional defined headers.

## Query Parameters

This request does not expect query parameters.

## Body

This request does not expect a body.

## Response

### 204 No Content

This request does not return a response body on success. The refresh token cookie is cleared.

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 401 | `detail` | Refresh token cookie is missing. | Nothing to sign out — the session is already inactive. |
| 401 | `detail` | Refresh token is invalid or has expired. | Nothing to sign out — the token is already unusable. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `INSERT` | Blacklists the refresh token. |

### Failure

| Command | Description |
|--|--|
| `SELECT` | Validates the refresh token — missing, invalid, or expired. |

## Related

- `002-sign-in.md` — start a new session after signing out.
- `003-refresh-jwt.md` — refresh the access token before it expires.

## Notes

Sign out does not require a valid access token — only the refresh token cookie is needed. This allows sign out to succeed even after the access token has expired.

The access token cannot be invalidated server-side since it is stateless. Clients must discard the access token locally on sign out. The token will expire naturally after its 15 minute lifetime.

Blacklisting is handled by `rest_framework_simplejwt.token_blacklist`. The blacklisted token remains in the database until it expires, after which it can be pruned via simplejwt's `flushexpiredtokens` management command.
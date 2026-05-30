---
id: 004
title: Refresh JWT
method: PUT
path: /identities/authenticate
auth_required: false
tags: [authentication, jwt, token, rotation]
category: Identity
---

# Refresh JWT

PUT

## Description

Rotates the JWT refresh token and issues a new access token. The existing refresh token is blacklisted and a new refresh token is set in the cookie. The authenticated user's active state is verified before issuing new tokens.

## Path

`PUT /identities/authenticate`

## Headers

This request does not expect additional defined headers.

## Query Parameters

This request does not expect query parameters.

## Body

This request does not expect a body.

## Response

### 200 OK

A plain string containing the new JWT access token. A new refresh token is set as an httpOnly cookie, replacing the previous one.

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

| Cookie | Value | Description |
|--|--|--|
| `refresh_token` | New JWT refresh token string | httpOnly, path scoped to `identities/authenticate/`, expires after 7 days. |

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 401 | `detail` | Refresh token cookie is missing. | Sign in again to obtain a new refresh token. |
| 401 | `detail` | Refresh token is invalid or has expired. | Sign in again to obtain a new refresh token. |
| 401 | `detail` | Account has been deactivated. | Contact support. |
| 404 | `detail` | User referenced in the token payload no longer exists. | Sign in with a valid account. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Fetches the user record to verify existence and active state. |
| `INSERT` | Blacklists the submitted refresh token. |

### Failure

| Command | Description |
|--|--|
| `SELECT` | Fetches the user record — not found or account is deactivated. |

## Related

- `003-sign-in.md` — obtain the initial refresh token.
- `005-sign-out.md` — invalidate the refresh token and terminate the session.

## Notes

Every refresh request blacklists the submitted refresh token and issues a brand new pair — full rotation on every call. A stolen refresh token is single-use and becomes invalid after the legitimate client refreshes.

The active state check is performed after token validation. A deactivated account cannot obtain new tokens even with a valid refresh token.
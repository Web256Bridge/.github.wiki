---
id: 003
title: Sign In
method: POST
path: /identities/authenticate
auth_required: false
tags: [authentication, jwt, session, login]
category: Identity
---

# Sign In

POST

## Description

Authenticates a user by verifying their credentials. On success, issues a JWT access token and sets a JWT refresh token in an httpOnly cookie.

## Path

`POST /identities/authenticate`

## Headers

This request does not expect additional defined headers.

## Query Parameters

This request does not expect query parameters.

## Body

| Field | Type | Description |
|--|--|--|
| `username` | string | The account username. Must be 4–12 characters, letters and numbers only. |
| `password` | string | The account password. |

## Response

### 200 OK

A plain string containing the JWT access token. The refresh token is set as an httpOnly cookie.

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

| Cookie | Value | Description |
|--|--|--|
| `refresh_token` | JWT refresh token string | httpOnly, path scoped to `identities/authenticate/`, expires after 7 days. |

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 400 | `username` | Missing, blank, shorter than 4 characters, longer than 12 characters, or contains non-alphanumeric characters. | Provide a valid username. |
| 400 | `password` | Missing or blank. | Provide the account password. |
| 401 | `detail` | Password is incorrect. | Verify the password and try again. |
| 401 | `detail` | Account has been deactivated. | Contact support. |
| 404 | `detail` | No account exists for the provided username. | Check the username or register a new account. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Fetches the user record by username. |

### Failure

| Command | Description |
|--|--|
| `SELECT` | Fetches the user record — not found or credentials do not match. |

## Related

- `002-sign-up.md` — create an account before signing in.
- `004-refresh-jwt.md` — refresh the access token after it expires.
- `005-sign-out.md` — terminate the session.

## Notes

Password validation complexity rules are not enforced on sign in — only presence is checked. The user's stored password may not pass current validators if rules changed after account creation.

Credentials are checked in the following order — password first, then activation state. This prevents information leakage about deactivated accounts.

The access token lifetime is 15 minutes. The refresh token lifetime is 7 days.
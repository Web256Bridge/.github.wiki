# Refresh

PUT

## Description

Rotates the JWT refresh token and issues a new access token. The existing refresh token is blacklisted and a new refresh token is set in the cookie. The authenticated user's active state is verified before issuing new tokens.

## Path

`PUT identities/authenticate/`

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
| `refresh_token` | New JWT refresh token string | httpOnly, path scoped to `identities/authenticate/`, expires after 7 days |

## Errors to Expect

| Code | Field | Condition |
|--|--|--|
| 401 | `detail` | Refresh token cookie is missing. |
| 401 | `detail` | Refresh token is invalid or has expired. |
| 401 | `detail` | Account has been deactivated. |
| 404 | `detail` | User referenced in the token payload no longer exists. |

## Notes

Every refresh request blacklists the submitted refresh token and issues a brand new pair — full rotation on every call. A stolen refresh token is single-use and becomes invalid after the legitimate client refreshes.

The active state check is performed after token validation. A deactivated account cannot obtain new tokens even with a valid refresh token.
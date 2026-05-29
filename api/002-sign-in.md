# Sign In

POST

## Description

Authenticates a user by verifying their credentials. On success, issues a JWT access token and sets a JWT refresh token in an httpOnly cookie.

## Path

`POST identities/authenticate/`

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
| `refresh_token` | JWT refresh token string | httpOnly, path scoped to `identities/authenticate/`, expires after 7 days |

## Errors to Expect

| Code | Field | Condition |
|--|--|--|
| 400 | `username` | Missing, blank, shorter than 4 characters, longer than 12 characters, or contains non-alphanumeric characters. |
| 400 | `password` | Missing or blank. |
| 401 | `detail` | Password is incorrect. |
| 401 | `detail` | Account has been deactivated. |
| 404 | `detail` | No account exists for the provided username. |

## Notes

Password validation complexity rules are not enforced on sign in — only presence is checked. The user's stored password may not pass current validators if rules changed after account creation.

Credentials are checked in the following order — password first, then activation state. This prevents information leakage about deactivated accounts.

The access token lifetime is 15 minutes. The refresh token lifetime is 7 days.
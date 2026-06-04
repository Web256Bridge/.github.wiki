---
id: 010
title: Confirm Password
method: POST
path: identities/password/
auth_required: true
tags: [password, confirmation, authentication]
category: Identity
---

# Confirm Password

POST

## Description

Verifies that the submitted password matches the authenticated user's current password. Intended as a pre-check before sensitive operations that require the user to prove they know their current password.

## Path

`POST identities/password/`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | A valid JWT access token. |

## Query Parameters

This request does not expect query parameters.

## Body

| Field | Type | Description |
|--|--|--|
| `password` | string | The user's current password. Must pass Django's default password validators. |

## Response

### 202 Accepted

This request does not return a response body on success.

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 400 | `password` | Missing, blank, or fails Django password validation. | Provide a valid password that meets Django's default validators. |
| 401 | `detail` | No token provided or token is invalid. | Include a valid `Authorization` header with a Bearer token. |
| 401 | `detail` | The authenticated account has been deactivated. | Contact support. |
| 401 | `detail` | Password does not match the user's current password. | Verify the password and try again. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Fetches the user record to verify the password hash. |

### Failure

| Command | Description |
|--|--|
| `SELECT` | Fetches the user record — password does not match. |

## Related

- `011-update-password.md` — update the password after confirming the current one.

## Notes

Password validation complexity rules are enforced on confirm — the submitted password must pass Django's default validators before the credential check is performed.
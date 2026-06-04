---
id: 011
title: Update Password
method: PUT
path: identities/password/
auth_required: true
tags: [password, update, authentication]
category: Identity
---

# Update Password

PUT

## Description

Updates the authenticated user's password. Requires the current password to be submitted alongside the new one. The new password must pass Django's default validators and must not match the current password.

## Path

`PUT identities/password/`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | A valid JWT access token. |

## Query Parameters

This request does not expect query parameters.

## Body

| Field | Type | Description |
|--|--|--|
| `old_password` | string | The user's current password. |
| `new_password` | string | The new password. Must pass Django's default password validators and must not match `old_password`. |
| `confirmation` | string | Must match `new_password` exactly. |

## Response

### 202 Accepted

This request does not return a response body on success.

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 400 | `details` | `new_password` is the same as `old_password`. | Choose a different password. |
| 400 | `detail` | `new_password` and `confirmation` do not match. | Ensure both fields are identical. |
| 400 | `password` | `new_password` fails Django password validation. | Provide a password that meets Django's default validators. |
| 401 | `detail` | No token provided or token is invalid. | Include a valid `Authorization` header with a Bearer token. |
| 401 | `detail` | The authenticated account has been deactivated. | Contact support. |
| 401 | `detail` | `old_password` does not match the user's current password. | Verify the current password and try again. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Fetches the user record to verify the current password. |
| `UPDATE` | Saves the new password hash. |

### Failure

| Command | Description |
|--|--|
| `SELECT` | Fetches the user record — current password does not match. |

## Related

- `010-confirm-password.md` — confirm the current password before updating.
- `012-reset-password.md` — reset the password without the current one using a recovery key.

## Notes

Validation is performed in the following order: same-password check first, confirmation match second, complexity validation third, credential verification last. The first failing check short-circuits the request.
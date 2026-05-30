---
id: 006
title: Delete User
method: DELETE
path: /identities
auth_required: true
tags: [user, superuser, delete, blacklist]
category: Identity
---

# Delete User

DELETE

## Description

Permanently deletes a user account and blacklists the username to prevent reuse. This endpoint is restricted to superusers only.

## Path

`DELETE /identities`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | A valid JWT access token belonging to a superuser. |

## Query Parameters

This request does not expect query parameters.

## Body

| Field | Type | Description |
|--|--|--|
| `id` | integer | The unique identifier of the user account to delete. |

## Response

### 204 No Content

This request does not return a response body on success.

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 400 | `id` | Missing or not a valid integer. | Provide a valid integer `id`. |
| 401 | — | No token provided or token is invalid. | Include a valid `Authorization` header with a Bearer token. |
| 401 | — | The authenticated account has been deactivated. | Contact support. |
| 403 | — | The authenticated account does not have the superuser role. | Use a superuser account. |
| 404 | — | No user exists for the provided `id`. | Verify the `id` and try again. |
| 409 | — | The user is referenced by protected records and cannot be deleted until the dependency is resolved. | Remove or reassign the dependent records before retrying. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `BEGIN` | Opens the transaction. |
| `SELECT ... FOR UPDATE` | Locks the user row to prevent race conditions on concurrent delete requests. |
| `INSERT` | Blacklists the username. |
| `DELETE` | Permanently removes the user record. |
| `COMMIT` | Commits the transaction. |

### Failure

| Command | Description |
|--|--|
| `BEGIN` | Opens the transaction. |
| `SELECT ... FOR UPDATE` | Locks the user row — not found or constraint violation detected. |
| `ROLLBACK` | Rolls back all changes — no partial state is persisted. |

## Related

- `002-sign-up.md` — the endpoint that creates the user being deleted.

## Notes

Username blacklisting and user deletion are performed within the same database transaction. If either operation fails, both are rolled back and no partial state is persisted.

Deleted usernames are permanently blacklisted — they cannot be reused for new account registrations.
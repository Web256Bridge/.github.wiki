# Delete User

DELETE

## Description

Permanently deletes a user account and blacklists the username to prevent reuse. This endpoint is restricted to superusers only.

## Path

`DELETE identities/`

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

## Errors to Expect

| Code | Field | Condition |
|--|--|--|
| 400 | `id` | Missing or not a valid integer. |
| 401 | — | No token provided or token is invalid. |
| 401 | — | The authenticated account has been deactivated. |
| 403 | — | The authenticated account does not have the superuser role. |
| 404 | — | No user exists for the provided `id`. |
| 409 | — | The user is referenced by protected records and cannot be deleted until the dependency is resolved. |

## Notes

Username blacklisting and user deletion are performed within the same database transaction. If either operation fails, both are rolled back and no partial state is persisted.

The row is locked via `SELECT FOR UPDATE` before deletion to prevent race conditions in concurrent delete requests.

Deleted usernames are permanently blacklisted — they cannot be reused for new account registrations.

On success the following queries are performed: `BEGIN`, `SELECT user FOR UPDATE`, `INSERT blacklist`, `DELETE user`, `COMMIT`. On failure after the transaction begins, all queries are rolled back.
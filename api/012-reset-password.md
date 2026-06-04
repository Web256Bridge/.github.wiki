---
id: 012
title: Reset Password
method: PATCH
path: identities/password/
auth_required: false
tags: [password, reset, recovery, keys]
category: Identity
---

# Reset Password

PATCH

## Description

Resets a user's password without requiring authentication. Uses a single-use recovery key from the user's active recovery batch to verify identity. The recovery key is marked as used upon success and cannot be reused.

## Path

`PATCH identities/password/`

## Headers

This request does not expect additional defined headers.

## Query Parameters

This request does not expect query parameters.

## Body

| Field | Type | Description |
|--|--|--|
| `username` | string | The username of the account to reset. |
| `key` | UUID | A valid unused recovery key from the user's active batch. |
| `new_password` | string | The new password. Must pass Django's default password validators and must not match the current password. |
| `confirmation` | string | Must match `new_password` exactly. |

## Response

### 202 Accepted

This request does not return a response body on success.

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 400 | `username` | Missing or invalid. | Provide a valid username. |
| 400 | `key` | Missing or not a valid UUID. | Provide a valid UUID recovery key. |
| 400 | `details` | `new_password` matches the current password. | Choose a different password. |
| 400 | `detail` | `new_password` and `confirmation` do not match. | Ensure both fields are identical. |
| 400 | `password` | `new_password` fails Django password validation. | Provide a password that meets Django's default validators. |
| 401 | `detail` | Recovery key is invalid, already used, or the batch is inactive. | Obtain a new recovery batch or use an unused key. |
| 404 | `detail` | No account exists for the provided username. | Verify the username. |
| 404 | `detail` | No recovery batch exists for the provided user. | Issue a recovery batch first. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `BEGIN` | Opens the transaction. |
| `SELECT ... FOR UPDATE` | Locks the user record. |
| `SELECT ... FOR UPDATE` | Locks the recovery batch record. |
| `UPDATE` | Marks the recovery key as used. |
| `UPDATE` | Saves the new password hash. |
| `COMMIT` | Commits the transaction. |

### Failure

| Command | Description |
|--|--|
| `BEGIN` | Opens the transaction. |
| `SELECT ... FOR UPDATE` | Locks the user record — not found or key verification fails. |
| `ROLLBACK` | Rolls back all changes. |

## Related

- `006-get-recovery-batch.md` — check the batch state and key usage before attempting a reset.
- `007-issue-recovery-batch.md` — issue a recovery batch if none exists.
- `011-update-password.md` — update the password when the current one is known.

## Notes

This endpoint is public — no access token is required. Identity is verified exclusively through the recovery key.

The entire operation runs within a single database transaction. The user record and recovery batch are both locked via `SELECT FOR UPDATE` before any changes are made. If any step fails, all changes are rolled back.

Each recovery key is single-use. Once marked as used it cannot verify identity again. A batch becomes inactive when all 8 keys have been used — issue or refresh a new batch before that point if further resets may be needed.
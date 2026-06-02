---
id: 010
title: Blacklist Recovery Batch
method: DELETE
path: identities/recovery/
auth_required: true
tags: [recovery, keys, batch, blacklist]
category: Identity
---

# Blacklist Recovery Batch

DELETE

## Description

Permanently invalidates the authenticated user's current recovery batch by marking it as blacklisted. Blacklisted batches cannot be used for authentication and must be refreshed before new keys can be issued.

## Path

`DELETE identities/recovery/`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | A valid JWT access token. |

## Query Parameters

This request does not expect query parameters.

## Body

This request does not expect a body.

## Response

### 204 No Content

This request does not return a response body on success.

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 401 | `detail` | No token provided or token is invalid. | Include a valid `Authorization` header with a Bearer token. |
| 401 | `detail` | The authenticated account has been deactivated. | Contact support. |
| 404 | `detail` | No recovery batch exists for this user. | Nothing to blacklist. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `BEGIN` | Opens the transaction. |
| `SELECT ... FOR UPDATE` | Locks the batch row to prevent race conditions. |
| `UPDATE` | Sets `blacklisted`, `blacklisted_at`, and optionally `blacklisted_because`. |
| `COMMIT` | Commits the transaction. |

### Failure

| Command | Description |
|--|--|
| `SELECT` | Fetches the batch — not found. |

## Related

- `009-refresh-recovery-batch.md` — refresh the batch after blacklisting.
- `007-get-recovery-batch.md` — confirm the batch state after blacklisting.

## Notes

Blacklisting sets `blacklisted=True`, records `blacklisted_at`, and optionally stores a reason in `blacklisted_because`. These fields are preserved on the record and visible via the get endpoint.

A blacklisted batch is not deleted — it remains in the database and its state is reflected as `blacklisted`. It can be replaced by calling the refresh endpoint.

Blacklisting an already blacklisted, expired, or fully used batch is not blocked — the operation is idempotent in effect since the batch is already inactive.
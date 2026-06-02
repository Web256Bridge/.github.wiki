---
id: 009
title: Refresh Recovery Batch
method: PUT
path: identities/recovery/
auth_required: true
tags: [recovery, keys, batch, pdf]
category: Identity
---

# Refresh Recovery Batch

PUT

## Description

Replaces the keys of an existing inactive recovery batch with a newly generated set and delivers them as a downloadable PDF. The batch must not be active — it must be expired, fully used, or blacklisted before a refresh is allowed.

## Path

`PUT identities/recovery/`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | A valid JWT access token. |

## Query Parameters

This request does not expect query parameters.

## Body

This request does not expect a body.

## Response

### 202 Accepted

A PDF file attachment containing the 8 new raw recovery keys, the username, and the updated batch creation and expiry timestamps.

| Header | Value | Description |
|--|--|--|
| `Content-Type` | `application/pdf` | The response is a binary PDF file. |
| `Content-Disposition` | `attachment; filename="{username}-{YYYYMMDDHHMM}.pdf"` | Triggers a file download. Filename includes the username and generation timestamp. |

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 401 | `detail` | No token provided or token is invalid. | Include a valid `Authorization` header with a Bearer token. |
| 401 | `detail` | The authenticated account has been deactivated. | Contact support. |
| 404 | `detail` | No recovery batch exists for this user. | Issue a new batch first. |
| 405 | `detail` | The current batch is still active. | Blacklist the active batch first before refreshing. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `BEGIN` | Opens the transaction. |
| `SELECT ... FOR UPDATE` | Locks the batch row to prevent race conditions. |
| `UPDATE` | Replaces keys, resets expiry, and clears blacklist state. |
| `COMMIT` | Commits the transaction. |

### Failure

| Command | Description |
|--|--|
| `BEGIN` | Opens the transaction. |
| `SELECT ... FOR UPDATE` | Locks the batch row — batch is active, raises 405. |
| `ROLLBACK` | Rolls back all changes. |

## Related

- `007-get-recovery-batch.md` — check the current batch state before refreshing.
- `010-blacklist-recovery-batch.md` — blacklist the active batch to make refresh possible.
- `008-issue-recovery-batch.md` — issue a new batch if none exists.

## Notes

Refresh reuses the existing batch record — it does not create a new one. The keys, expiry, and blacklist fields are all reset in a single `UPDATE`. The batch `id` and `created` timestamp remain unchanged.

The active state check is performed after acquiring the row lock. If the batch is active, a `405 Method Not Allowed` is raised and no changes are made.

Raw keys follow the same lifecycle as during issue — generated, passed to the PDF renderer, and never persisted. The PDF is the only delivery mechanism.
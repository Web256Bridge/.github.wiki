---
id: 007
title: Issue Recovery Batch
method: POST
path: identities/recovery/
auth_required: true
tags: [recovery, keys, batch, pdf]
category: Identity
---

# Issue Recovery Batch

POST

## Description

Generates a new set of 8 recovery keys for the authenticated user, stores their hashes in a new batch record, and delivers the raw keys as a downloadable PDF file. This is the only moment the raw key values are accessible — they are not stored and cannot be retrieved again.

## Path

`POST identities/recovery/`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | A valid JWT access token. |

## Query Parameters

This request does not expect query parameters.

## Body

This request does not expect a body.

## Response

### 201 Created

A PDF file attachment containing the 8 raw recovery keys, the username, and the batch creation and expiry timestamps.

| Header | Value | Description |
|--|--|--|
| `Content-Type` | `application/pdf` | The response is a binary PDF file. |
| `Content-Disposition` | `attachment; filename="{username}-{YYYYMMDDHHMM}.pdf"` | Triggers a file download. Filename includes the username and generation timestamp. |

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 401 | `detail` | No token provided or token is invalid. | Include a valid `Authorization` header with a Bearer token. |
| 401 | `detail` | The authenticated account has been deactivated. | Contact support. |
| 409 | `detail` | A recovery batch already exists for this user. | Use the refresh endpoint to replace an inactive batch, or blacklist the active one first. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `BEGIN` | Opens the transaction. |
| `INSERT` | Creates the recovery batch record with hashed keys. |
| `COMMIT` | Commits the transaction. |

### Failure

| Command | Description |
|--|--|
| `BEGIN` | Opens the transaction. |
| `INSERT` | Fails — batch already exists for this user. |
| `ROLLBACK` | Rolls back all changes. |

## Related

- `006-get-recovery-batch.md` — retrieve the batch state after issuing.
- `008-refresh-recovery-batch.md` — replace an inactive batch with a new one.
- `009-blacklist-recovery-batch.md` — blacklist the active batch before issuing a new one.

## Notes

Raw key values are generated using `uuid4` and immediately hashed before storage. The raw values are passed directly to the PDF renderer and are never persisted. Once the PDF is downloaded, the raw keys are gone — there is no recovery mechanism if the file is lost.

Each batch contains exactly 8 keys. The batch expires after a fixed lifetime defined by `DEFAULT_LIFETIME`. A batch is considered used when all 8 keys have been marked as used, regardless of expiry.
---
id: 007
title: Get Recovery Batch
method: GET
path: identities/recovery/
auth_required: true
tags: [recovery, keys, batch]
category: Identity
---

# Get Recovery Batch

GET

## Description

Returns the current recovery key batch belonging to the authenticated user, including its state, expiry, and the individual key entries with their usage status.

## Path

`GET identities/recovery/`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | A valid JWT access token. |

## Query Parameters

This request does not expect query parameters.

## Body

This request does not expect a body.

## Response

### 200 OK

| Field | Type | Description |
|--|--|--|
| `id` | integer | The unique identifier of the batch. |
| `state` | string | The current state of the batch. Possible values: `active`, `expired`, `used`, `blacklisted`. |
| `blacklisted` | boolean | Whether the batch has been manually blacklisted. |
| `blacklisted_at` | datetime | Timestamp of when the batch was blacklisted. `null` if not blacklisted. |
| `blacklisted_because` | string | Reason for blacklisting. `null` if not blacklisted. |
| `expires_at` | datetime | Timestamp of when the batch expires in ISO 8601 format. |
| `keys` | object | A map of key entries. Each entry contains `used` (boolean) and `used_at` (datetime or null). Hashes are never exposed. |
| `created` | datetime | Batch creation timestamp in ISO 8601 format. |
| `updated` | datetime | Last update timestamp in ISO 8601 format. |

```json
{
    "id": 1,
    "state": "active",
    "blacklisted": false,
    "blacklisted_at": null,
    "blacklisted_because": null,
    "expires_at": "2026-06-11T15:19:18.612756Z",
    "keys": {
        "key1": { "used": false },
        "key2": { "used": true, "used_at": "2026-05-12T10:00:00Z" }
    },
    "created": "2026-05-11T15:19:18.612756Z",
    "updated": "2026-05-11T15:19:18.612756Z"
}
```

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 401 | `detail` | No token provided or token is invalid. | Include a valid `Authorization` header with a Bearer token. |
| 401 | `detail` | The authenticated account has been deactivated. | Contact support. |
| 404 | `detail` | No recovery batch exists for this user. | Issue a new batch first. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Fetches the recovery batch by user. |

### Failure

| Command | Description |
|--|--|
| `SELECT` | Fetches the recovery batch — not found. |

## Related

- `008-issue-recovery-batch.md` — issue a new batch if none exists.
- `010-blacklist-recovery-batch.md` — blacklist the current batch.

## Notes

Key hashes are never returned. The `keys` map only exposes usage state per key — the raw values exist only at the moment of generation and are delivered via PDF download.

A batch has one of four states: `active` (valid and has unused keys), `expired` (past its expiry datetime), `used` (all keys have been used), or `blacklisted` (manually invalidated).
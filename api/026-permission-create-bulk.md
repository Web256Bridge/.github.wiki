---
id: 026
title: Bulk Create Permissions
method: POST
path: permissions/operations
auth_required: true
tags: [permissions, create, bulk]
category: Permissions
---

# Bulk Create Permissions

POST

## Description

Creates multiple custom permissions in a single request. Valid items are
bulk inserted together. Invalid items are collected in a failure report and
returned alongside the created ones — the request never fails entirely due
to partial invalidity. Only superusers can access this endpoint.

## Path

`POST permissions/operations`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | Required for authentication. |
| `Content-Type` | `application/json` | Required for JSON body. |

## Query Parameters

_This request does not expect query parameters._

## Body

An array of permission objects. Each object must contain:

| Field | Type | Required | Description |
|--|--|--|--|
| `name` | string | Yes | Human-readable permission name. |
| `content_type_id` | integer | Yes | ID of the content type this permission belongs to. |

```json
[
    { "name": "Can export reports", "content_type_id": 5 },
    { "name": "Can archive records", "content_type_id": 5 },
    { "name": "Can view analytics", "content_type_id": 3 }
]
```

## Codename Generation

The `codename` is generated server-side from `name` using the following rules:

- Lowercase the entire string
- Replace all spaces with underscores
- Collapse multiple consecutive underscores into one
- Strip leading and trailing underscores

`"Can Export  Reports"` → `"can_export_reports"`

## Response

### 201 Created

Returns a report of created and failed items. A `201` is returned even on
partial failure — the status reflects that at least an attempt was processed.

| Field | Type | Description |
|--|--|--|
| `created` | array | List of successfully created permission instances. |
| `failed` | array | List of items that could not be created with reasons. |

Each item in `failed`:

| Field | Type | Description |
|--|--|--|
| `index` | integer | Zero-based index of the failed item in the submitted array. |
| `name` | string | Name of the permission that failed. |
| `reason` | string | Human-readable reason for the failure. |

```json
{
    "created": [
        {
            "id": 37,
            "name": "Can export reports",
            "model": "user",
            "created_at": "2026-01-01T00:00:00Z",
            "updated_at": "2026-01-01T00:00:00Z"
        }
    ],
    "failed": [
        {
            "index": 1,
            "name": "Can archive records",
            "reason": "A permission with this name already exists for this content type"
        },
        {
            "index": 2,
            "name": "Can view analytics",
            "reason": "Invalid content type"
        }
    ]
}
```

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 400 | — | Request body is not a valid array or items are missing required fields. | Ensure the body is a JSON array with `name` and `content_type_id` per item. |
| 400 | `detail` | Race condition — a codename conflict occurred at the database level despite passing pre-validation. | Retry the request. |
| 401 | — | Access token is missing or expired. | Refresh the access token and retry. |
| 403 | — | Authenticated user is not a superuser. | Superuser access required. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Fetches all valid content type IDs from submitted `content_type_id` values in one query. |
| `SELECT` | Fetches all existing codenames matching submitted names and content types in one query. |
| `INSERT` | Bulk inserts all valid `Permission` records in one query. |
| `INSERT` | Bulk inserts all `PermissionMeta` records with `is_custom=True` in one query. |

**Total queries: 4 — fixed regardless of the number of submitted items.**

### Failure (race condition)

| Command | Description |
|--|--|
| `SELECT` | Content type validation. |
| `SELECT` | Codename uniqueness validation. |
| `INSERT` | Bulk insert attempt fails due to `unique_together` constraint. |

## Related

- `025-permissions-create.md` — creates a single permission.
- `021-permissions-get-all.md` — returns all permissions including newly created ones.

## Notes

- Validation runs upfront in two queries before any insert — no per-item
  database calls in the loop.
- `post_save` signals are not fired by `bulk_create` — `PermissionMeta`
  records are created explicitly with `is_custom=True`.
- Items that fail validation are skipped and reported — they do not affect
  the insertion of valid items.
- The `IntegrityError` catch on `bulk_create` covers race conditions where
  two concurrent requests pass pre-validation for the same codename. This
  is a rare edge case — the entire batch is rolled back and a `400` is returned.
- The frontend should correlate `failed[].index` back to the original
  submitted array to highlight which fieldsets failed.
- The frontend updates the adapter cache after a successful response using
  `upsertMany` for created items and increments `pagination.count` accordingly.
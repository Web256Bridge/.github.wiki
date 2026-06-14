---
id: 024
title: Get Permission by ID
method: GET
path: permissions/operation/<id>
auth_required: true
tags: [permissions, retrieval, single]
category: Permissions
---

# Get Permission by ID

GET

## Description

Returns a single permission record by its primary key. Used for retrieving
the full details of one permission without loading the full dataset.

## Path

`GET permissions/operation/<id>`

| Segment | Type | Description |
|--|--|--|
| `id` | integer | Primary key of the permission to retrieve. |

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | Required for authentication. |

## Query Parameters

_This request does not expect query parameters._

## Body

_This request does not expect a body._

## Response

### 200 OK

Returns the full serialized permission record.

| Field | Type | Description |
|--|--|--|
| `id` | integer | Permission primary key. |
| `name` | string | Human-readable permission name. |
| `model` | string | Model name derived from `content_type`. |
| `users` | array | List of user IDs that have this permission directly. |
| `groups` | array | List of group IDs that have this permission. |
| `created_at` | datetime | When the permission meta record was created. |
| `updated_at` | datetime | When the permission meta record was last updated. |

```json
{
  "id": 1,
  "name": "Can add user",
  "model": "user",
  "users": [1, 2],
  "groups": [1],
  "created_at": "2026-01-01T00:00:00Z",
  "updated_at": "2026-01-01T00:00:00Z"
}
```

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 401 | — | Access token is missing or expired. | Refresh the access token and retry. |
| 403 | — | Authenticated user lacks permission to access this endpoint. | Contact the superuser. |
| 404 | — | No permission exists with the given `id`. | Verify the id and retry. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Fetches one permission by `id` with JOIN on `content_type` and `meta`. `LIMIT 1` applied at database level. |
| `SELECT` | Prefetches related users for this record. |
| `SELECT` | Prefetches related groups for this record. |

**Total queries: 3**

### Failure

| Command | Description |
|--|--|
| `SELECT` | Lookup by `id` returns no rows — `DoesNotExist` raised. |

## Related

- `021-permissions-get-all.md` — returns all records.
- `022-permissions-paginate.md` — returns paginated records.

## Notes

- The queryset uses `prepare_query_set()` which includes `select_related`
  and `prefetch_related` — the `WHERE id = X` clause is applied at the
  database level, only one row is ever fetched regardless of table size.
- This endpoint is not cached — single record fetches are lightweight
  and infrequent enough that caching adds no meaningful benefit.
- `id` is passed as a URL path segment, never in the request body or
  query parameters, consistent with the read-only endpoint convention.

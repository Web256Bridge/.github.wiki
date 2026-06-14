---
id: 021
title: Get All Permissions
method: GET
path: permissions/
auth_required: true
tags: [permissions, retrieval]
category: Permissions
---

# Get All Permissions

GET

## Description

Returns all permission records in a single unpaginated response. Used when the
full dataset is needed at once — bulk operations or loading all records into the
frontend adapter cache. Results are cached after the first request.

## Path

`GET permissions/`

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

Returns all permission records with a total count.

| Field | Type | Description |
|--|--|--|
| `count` | integer | Total number of permission records. |
| `items` | array | List of serialized permission objects. |

Each item in `items`:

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
    "count": 36,
    "items": [
    {
      "id": 1,
      "name": "Can add user",
      "model": "user",
      "users": [1, 2],
      "groups": [1],
      "created_at": "2026-01-01T00:00:00Z",
      "updated_at": "2026-01-01T00:00:00Z"
    }
  ]
}
```

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 401 | — | Access token is missing or expired. | Refresh the access token and retry. |
| 403 | — | Authenticated user lacks permission to access this endpoint. | Contact the superuser. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Fetches all permissions with JOIN on `content_type` and `meta`. |
| `SELECT` | Prefetches all related users via `user_set`. |
| `SELECT` | Prefetches all related groups via `group_set`. |

**Total queries: 3**

## Related

- `022-permissions-paginate.md` — paginated version of this endpoint, preferred for table rendering.
- `023-permissions-filter.md` — filtered version, merges results into the same frontend cache.

## Notes

- Results are cached after the first successful request. The cache key is built
  from the request path. Cache is invalidated when a permission is created,
  updated, or deleted.
- The frontend uses this endpoint to wipe and replace the adapter cache entirely.
  All previously accumulated paginated records are replaced with the full dataset.
- `users` and `groups` return ID arrays only — full objects are read from their
  respective adapter caches by the consuming component.

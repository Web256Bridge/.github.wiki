---
id: 022
title: Get Permissions Paginated
method: GET
path: permissions/paginate
auth_required: true
tags: [permissions, retrieval, pagination]
category: Permissions
---

# Get Permissions Paginated

GET

## Description

Returns a paginated slice of permission records. The frontend accumulates pages
into the adapter cache — previously fetched pages are never discarded. This is
the default endpoint used by the Table component on mount.

## Path

`GET permissions/paginate`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | Required for authentication. |

## Query Parameters

| Parameter | Type | Required | Description |
|--|--|--|--|
| `page` | integer | No | Page number to fetch. Defaults to `1`. |
| `size` | integer | No | Number of records per page. Defaults to `16`, capped at `100`. |

## Body

_This request does not expect a body._

## Response

### 200 OK

Returns one page of permission records with a full pagination envelope.

| Field | Type | Description |
|--|--|--|
| `pagination` | object | Pagination metadata. |
| `pagination.page` | integer | Current page number. |
| `pagination.size` | integer | Number of records in this page. |
| `pagination.count` | integer | Total number of permission records. |
| `pagination.pages` | integer | Total number of pages. |
| `pagination.has_next` | boolean | Whether a next page exists. |
| `pagination.has_prev` | boolean | Whether a previous page exists. |
| `items` | array | List of serialized permission objects for this page. |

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
    "pagination": {
        "page": 1,
        "size": 16,
        "count": 36,
        "pages": 3,
        "has_next": true,
        "has_prev": false
    },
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
| `SELECT COUNT(*)` | Counts total permissions for pagination metadata. |
| `SELECT` | Fetches the requested page with JOIN on `content_type` and `meta` via `LIMIT/OFFSET`. |
| `SELECT` | Prefetches related users for the current page only. |
| `SELECT` | Prefetches related groups for the current page only. |

**Total queries: 4**

## Related

- `021-permissions-get-all.md` — unpaginated version, replaces the frontend cache entirely.
- `023-permissions-filter.md` — filtered version, merges results into the same frontend cache.

## Notes

- Pagination is applied at the database level via `LIMIT/OFFSET` — only the
  requested page rows are ever fetched, never the full table.
- If `page` exceeds the total number of pages, the last available page is returned.
- Results are cached per unique `page` and `size` combination. The cache key is
  built from `request.path + query_params`.
- The frontend merges each page response into the adapter cache via `upsertMany`
  — records are never discarded between page navigations.

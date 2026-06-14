---
id: 023
title: Filter Permissions
method: GET
path: permissions/filter
auth_required: true
tags: [permissions, retrieval, filter]
category: Permissions
---

# Filter Permissions

GET

## Description

Returns all permission records matching the given filter parameters. Results are
merged into the existing frontend adapter cache — previously fetched records are
preserved and new matches are added. Triggered manually by the user via the
table filter controls, never automatically.

## Path

`GET permissions/filter`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | Required for authentication. |

## Query Parameters

| Parameter | Type | Required | Description |
|--|--|--|--|
| `mode` | string | No | Filter mode. `AND` requires all filters to match. `OR` requires at least one. Defaults to `AND`. |
| `*` | string | No | Any other parameter is treated as a filter field. Field names must match serializer output keys. |

### Supported filter operators

Filter values are parsed for operator prefixes before building ORM queries.
If no operator is found, `icontains` (case-insensitive substring) is used.

| Operator | Meaning | Example |
|--|--|--|
| *(none)* or `*` | Contains (case-insensitive) | `john` or `*john` |
| `==` | Exact match (case-insensitive) | `==john` |
| `===` | Exact match (case-sensitive) | `===John` |
| `!=` | Exclude exact (case-insensitive) | `!=john` |
| `!==` | Exclude exact (case-sensitive) | `!==John` |
| `!` or `!*` or `!=*` or `!=!` | Exclude contains | `!john` |
| `>` | Greater than | `>100` |
| `>=` | Greater than or equal | `>=100` |
| `<` | Less than | `<100` |
| `<=` | Less than or equal | `<=100` |

### Field name translation

Some frontend field names differ from their ORM equivalents.
The backend translates them transparently via `FILTER_MAP`.

| Frontend key | ORM path |
|--|--|
| `model` | `content_type__model` |

## Body

_This request does not expect a body._

## Response

### 200 OK

Returns all matching permission records with a total count.

| Field | Type | Description |
|--|--|--|
| `count` | integer | Total number of matching records. |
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
  "count": 4,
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
| 400 | — | No filter parameters provided. | Include at least one filter parameter. |
| 401 | — | Access token is missing or expired. | Refresh the access token and retry. |
| 403 | — | Authenticated user lacks permission to access this endpoint. | Contact the superuser. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Fetches matching permissions with JOIN on `content_type` and `meta`, filtered by ORM kwargs. |
| `SELECT` | Prefetches related users for matched records only. |
| `SELECT` | Prefetches related groups for matched records only. |
| `SELECT COUNT(*)` | Counts total matching records. |

**Total queries: 4**

## Related

- `021-permissions-get-all.md` — returns all records without filtering.
- `022-permissions-paginate.md` — returns paginated records without filtering.

## Notes

- Query parameters must be passed as a flat dict — `request.query_params.dict()`
  is called in the viewset before passing to `BaseQuery.filter()` to flatten
  Django's `QueryDict` list values to plain strings.
- `mode` is extracted and removed from the filter params before ORM query
  building — it never reaches `normalize_filters`.
- AND mode passes all filter kwargs to `.filter(**filter_kwargs)`.
  OR mode combines them with `Q` objects via `|`.
- Exclude kwargs (operators starting with `!`) are always applied via
  `.exclude()` after the main filter, regardless of mode.
- The frontend merges results into the paginated adapter cache via `upsertMany`
  — existing records are updated, new ones are added, nothing is discarded.
- Results are not cached — filter requests always hit the database since
  params are dynamic and vary per user input.

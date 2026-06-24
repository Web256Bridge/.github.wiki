---
id: 025
title: Create Permission
method: POST
path: permissions/
auth_required: true
tags: [permissions, create, single]
category: Permissions
---

# Create Permission

POST

## Description

Creates a single custom permission and returns the newly created record.
The `codename` is generated server-side from the `name` field — the client
never sends or manages it. Only superusers can access this endpoint.

## Path

`POST permissions/`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | Required for authentication. |
| `Content-Type` | `application/json` | Required for JSON body. |

## Query Parameters

_This request does not expect query parameters._

## Body

| Field | Type | Required | Description |
|--|--|--|--|
| `name` | string | Yes | Human-readable permission name. Only letters, numbers and spaces. |
| `content_type_id` | integer | Yes | ID of the content type this permission belongs to. |

```json
{
    "name": "Can export reports",
    "content_type_id": 5
}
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

Returns the newly created permission record. `users` and `groups` are not
included in the response since a newly created permission has none assigned.

| Field | Type | Description |
|--|--|--|
| `id` | integer | Permission primary key. |
| `name` | string | Human-readable permission name. |
| `model` | string | Model name derived from `content_type`. |
| `created_at` | datetime | When the permission was created. |
| `updated_at` | datetime | When the permission was last updated. |

```json
{
    "id": 37,
    "name": "Can export reports",
    "model": "user",
    "created_at": "2026-01-01T00:00:00Z",
    "updated_at": "2026-01-01T00:00:00Z"
}
```

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 400 | `name` | Field is missing or empty. | Provide a valid name. |
| 400 | `content_type_id` | Field is missing or not an integer. | Provide a valid content type ID. |
| 400 | `detail` | A permission with the same codename already exists for this content type. | Change the name or choose a different content type. |
| 401 | — | Access token is missing or expired. | Refresh the access token and retry. |
| 403 | — | Authenticated user is not a superuser. | Superuser access required. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `INSERT` | Creates the `Permission` record with generated `codename`. |
| `INSERT` | Creates the `PermissionMeta` record with `created_at` and `updated_at`. |
| `SELECT` | Fetches the created permission with JOIN on `content_type` and `meta` for the response. |

**Total queries: 3**

### Failure

| Command | Description |
|--|--|
| `INSERT` | Attempt fails due to `unique_together` constraint on `codename` + `content_type`. |

## Related

- `026-permissions-bulk-create.md` — creates multiple permissions in one request.
- `021-permissions-get-all.md` — returns all permissions including newly created ones.

## Notes

- `codename` is never exposed to the client — it is generated and managed
  server-side entirely.
- `users` and `groups` are omitted from the create response — they are always
  empty on a new permission. The frontend sets them to `[]` on the client side.
- The `IntegrityError` from Django's `unique_together` constraint on
  `(codename, content_type)` is caught and returned as a `400` with a
  `detail` key rather than a field-level error, since `codename` is not
  a client-facing field.
- This endpoint is protected by `Sentinel(role=Role.SUPERUSER)` — only
  superusers can create permissions.
- The frontend updates the adapter cache immediately after a successful
  response using `upsertOne` and increments `pagination.count` by 1 —
  no refetch is needed.
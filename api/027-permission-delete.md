---
id: 027
title: Delete Permission
method: DELETE
path: permissions/operation/<id>
auth_required: true
tags: [permissions, delete, single]
category: Permissions
---

# Delete Permission

DELETE

## Description

Deletes a single custom permission by its primary key. Built-in permissions
created by Django during migrations cannot be deleted — only custom permissions
where `meta.is_custom` is `True` are eligible. Only superusers can access
this endpoint.

## Path

`DELETE permissions/operation/<id>`

| Segment | Type | Description |
|--|--|--|
| `id` | integer | Primary key of the permission to delete. |

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | Required for authentication. |

## Query Parameters

_This request does not expect query parameters._

## Body

_This request does not expect a body._

## Response

### 204 No Content

The permission was successfully deleted. No body is returned.

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 401 | — | Access token is missing or expired. | Refresh the access token and retry. |
| 403 | — | Authenticated user is not a superuser. | Superuser access required. |
| 404 | — | No permission exists with the given `id`. | Verify the id and retry. |
| 405 | — | The permission is a built-in Django permission (`is_custom=False`). | Built-in permissions cannot be deleted. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Fetches the permission by `id` with JOIN on `meta` to check `is_custom`. |
| `DELETE` | Deletes the `Permission` record — cascades to `PermissionMeta`. |

**Total queries: 2**

### Failure — not found

| Command | Description |
|--|--|
| `SELECT` | Lookup by `id` returns no rows — `NotFound` raised. |

### Failure — built-in permission

| Command | Description |
|--|--|
| `SELECT` | Fetches the permission — `is_custom` is `False` — `MethodNotAllowed` raised. |

## Related

- `028-permissions-bulk-delete.md` — deletes multiple permissions in one request.
- `024-permissions-get-by-id.md` — retrieves a single permission by id.

## Notes

- `id` is passed as a URL path segment, never in the request body,
  consistent with the single operation endpoint convention.
- The `is_custom` check is performed before the delete — built-in permissions
  are protected at the API layer, not the model layer.
- Deleting a permission cascades to its `PermissionMeta` record automatically
  via `on_delete=CASCADE`.
- The frontend should remove the deleted permission from the adapter cache
  using `removeOne` and decrement `pagination.count` by 1 after a successful
  response — no refetch needed.
- This endpoint is protected by `Sentinel(role=Role.SUPERUSER)` — only
  superusers can delete permissions.
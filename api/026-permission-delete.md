---
id: 026
title: Delete Permission
method: DELETE
path: permissions/<id:int>
auth_required: true
tags: [permissions, delete, single]
category: Permissions
---

# Delete Permission

DELETE

## Description

Delete a single custom permission by `id`, it accepts the id get the permission then delete it.

## Path

`DELETE permissions/<int:id>`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | Required for authentication. |
| `Content-Type` | `application/json` | Required for JSON body. |

## Query Parameters

_This request does not expect query parameters._

## Body

_This request does not expect a body._

## Response

### 204 No Content

Returns nothing.

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 404 | `detail` | Permission does not exist. | An Invalid `id` was passed. |
| 401 | — | Access token is missing or expired. | Refresh the access token and retry. |
| 403 | — | Authenticated user is not a superuser. | Superuser access required. |
| 405 | `detail` | A permission is a system (built-in) permission. | Can not delete a built-in permission |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Selects the permission using the `id`. |
| `SELECT` | Select permission's users. |
| `SELECT` | Selects permission's groups. |
| `BEGIN` | Starts the deleting transaction. |
| `DELETE` | Deletes the relationships with groups. |
| `DELETE` | Deletes the relationships with users. |
| `DELETE` | Deletes the permissions meta data. |
| `DELETE` | Deletes the permission itself. |

**Total queries: 8**

### Failure

| Command | Description |
|--|--|
| `SELECT` | Selects the permission using the `id`. |
| `SELECT` | Select permission's users. |
| `SELECT` | Selects permission's groups. |

**Total queries: 3**

## Notes

- Only custom permissions (client permissions) created by the user could be deleted.
- Built-in permissions created by Django (create, update, delete and view) and Models hard-coded permissions can not be deleted.
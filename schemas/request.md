---
id: 000
title: Endpoint Title
method: GET | POST | PUT | PATCH | DELETE
path: resource/sub-resource/
auth_required: true | false
tags: [tag-one, tag-two]
category: Category Name
---

# {title}

{METHOD}

## Description

A concise explanation of what this endpoint does and its intent.

## Path

`{METHOD} resource/sub-resource/`

## Headers

| Header | Value | Description |
|--|--|--|
| `Header-Name` | `expected value` | What it is and why it is required. |

_This request does not expect additional defined headers._

## Query Parameters

| Parameter | Type | Required | Description |
|--|--|--|--|
| `param_name` | string | Yes / No | What it filters or controls. |

_This request does not expect query parameters._

## Body

| Field | Type | Description |
|--|--|--|
| `field_name` | string | What the field represents and any constraints. |

_This request does not expect a body._

## Response

### {STATUS_CODE} {Status Text}

A description of what is returned on success.

| Field | Type | Description |
|--|--|--|
| `field_name` | string | What the field represents. |

```json
{
    "example": "response body"
}
```

| Cookie | Value | Description |
|--|--|--|
| `cookie_name` | Cookie value description | Flags, path scope, and expiry. |

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 400 | `field` | When this error is triggered. | What the client should do. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `BEGIN` | Opens the transaction. |
| `SELECT` | Brief description of what is being read. |
| `INSERT` | Brief description of what is being created. |
| `COMMIT` | Commits the transaction. |

### Failure

| Command | Description |
|--|--|
| `BEGIN` | Opens the transaction. |
| `INSERT` | Attempt that fails. |
| `ROLLBACK` | Rolls back all changes. |

## Related

- `000-file-name.md` — brief note on the relationship.

## Notes

Additional behavioral details, security considerations, or client instructions that do not belong in any structured section above.
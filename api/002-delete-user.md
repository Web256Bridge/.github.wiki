# Delete User

Delete

## Description

Deletes the user instance and blacklist the username.

## Path

`/identities`

## Headers

This request does not expect additional defined headers.

## Query Parameters

This request does not expect query parameters.

## Body

| Field | Type | Description |
|--|--|--|
| `id` | integer | The user id |

## Response

204 No Content

## Errors to Expect

| Code | Field | Condition |
|--|--|--|
| 400 | `id` | Missing, blank, or contains non-numeric characters. |
| 404 | `id` |The user is not found. |
| 409 | `id` | The user instance is connected to other instaces. |

## Notes

On success: `BEGIN`, `Select user`, `Insert blacklist username` and `Delete user`.
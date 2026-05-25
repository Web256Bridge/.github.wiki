# Sign Up

POST

## Description

Creates a new user and its associated profile instance. The endpoint is public and requires no authentication.

## Path

`/identities`

## Headers

This request does not expect additional defined headers.

## Query Parameters

This request does not expect query parameters.

## Body

| Field | Type | Description |
|--|--|--|
| `username` | string | The unique username of the user. Must be 4–12 characters, letters and numbers only. |
| `password` | string | The user password. Must pass Django's default password validators. |
| `password_confirmation` | string | Must match the `password` field exactly. |

## Response

### 201 Created

| Field | Type | Description |
|--|--|--|
| `id` | integer | The unique identifier of the created user. |
| `username` | string | The user username. |
| `role` | string | The assigned role — defaults to `User` on creation. |
| `created` | datetime | Account creation timestamp in ISO 8601 format. |
| `updated` | datetime | Last update timestamp in ISO 8601 format. |

```json
{
    "id": 7,
    "username": "rhman",
    "role": "User",
    "created": "2026-05-11T15:19:18.612756Z",
    "updated": "2026-05-11T15:19:18.613434Z"
}
```

## Errors to Expect

| Code | Field | Condition |
|--|--|--|
| 400 | `username` | Missing, blank, shorter than 4 characters, longer than 12 characters, or contains non-alphanumeric characters. |
| 400 | `password` | Missing, blank, or fails Django password validation — too short, too common, entirely numeric, or too similar to the username. |
| 400 | `password_confirmation` | Does not match the `password` field. |
| 409 | `username` | Username is already taken or has been blacklisted from a previously deleted user. |

## Notes

- Creating a user automatically creates an associated profile instance within the same database transaction. If profile creation fails, the user record is rolled back and no partial data is persisted.

- On failure after the transaction begins, the following queries are performed and rolled back: `BEGIN`, `INSERT user`. On success: `BEGIN`, `INSERT user`, `INSERT profile`.
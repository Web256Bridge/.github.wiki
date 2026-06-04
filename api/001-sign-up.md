---
id: 001
title: Sign Up
method: POST
path: /identities
auth_required: false
tags: [authentication, registration, user, profile]
category: Identity
---

# Sign Up

POST

## Description

Creates a new user and its associated profile instance. The endpoint is public and requires no authentication.

## Path

`POST /identities`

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

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 400 | `username` | Missing, blank, shorter than 4 characters, longer than 12 characters, or contains non-alphanumeric characters. | Provide a username between 4–12 alphanumeric characters. |
| 400 | `password` | Missing, blank, or fails Django password validation — too short, too common, entirely numeric, or too similar to the username. | Provide a password that meets Django's default validators. |
| 400 | `password_confirmation` | Does not match the `password` field. | Ensure both fields are identical. |
| 409 | `username` | Username is already taken or has been blacklisted from a previously deleted account. | Choose a different username. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `BEGIN` | Opens the transaction. |
| `INSERT` | Creates the user record. |
| `INSERT` | Creates the associated profile instance. |
| `COMMIT` | Commits the transaction. |

### Failure

| Command | Description |
|--|--|
| `BEGIN` | Opens the transaction. |
| `INSERT` | Creates the user record — fails on the subsequent profile insert or constraint violation. |
| `ROLLBACK` | Rolls back all changes — no partial data is persisted. |

## Related

- `003-sign-in.md` — sign in after a successful registration.

## Notes

Creating a user automatically creates an associated profile instance within the same database transaction. If profile creation fails, the user record is rolled back and no partial data is persisted.
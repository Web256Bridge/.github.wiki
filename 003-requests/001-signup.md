# Sign Up

POST

## Description

Creates a new account instance and its associated profile instance.

## Path

/identity/auctor/

## Headers

This request does not expect additional defined headers.

## Query Parameters

This request does not expect query parameters.

## Body

| Field | Type | Description |
|--|--|--|
| username | string | The unique username of the account. |
| password | string | The account password. |
| confirmation | string | Must match the password field. |

## Response

### 201 Created

```json
{
    "id": 7,
    "username": "rhman",
    "role": "User",
    "is_active": true,
    "created": "2026-05-11T15:19:18.612756Z",
    "updated": "2026-05-11T15:19:18.613434Z",
    "last_login": null
}
```

## Errors to Expect

| Code | Description |
|--|--|
| 400 | Validation failure such as password mismatch or invalid password format. |
| 409 | The provided username is already reserved or unavailable. |

## Notes

- Creating an account instance automatically creates an associated profile instance.
- Username uniqueness is enforced at the database level.
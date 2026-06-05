---
id: 013
title: Get Profile
method: GET
path: identities/profile
auth_required: true
tags: [profile, user]
category: Identity
---

# Get Profile

GET

## Description

Returns the full profile of the authenticated user, including picture URL, gender, name fields, and about text.

## Path

`GET identities/profile`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | A valid JWT access token. |

## Query Parameters

This request does not expect query parameters.

## Body

This request does not expect a body.

## Response

### 200 OK

| Field | Type | Description |
|--|--|--|
| `id` | integer | The unique identifier of the profile. |
| `user` | integer | The user ID this profile belongs to. |
| `picture` | string | The URL of the profile picture. Returns the default picture URL if none has been set. |
| `gender` | string | The user's gender. Possible values: `Male`, `Female`, `Withheld`. Defaults to `Withheld`. |
| `firstname` | string | The user's first name. `null` if not set. |
| `lastname` | string | The user's last name. `null` if not set. |
| `about` | string | A short bio. `null` if not set. |
| `created` | datetime | Profile creation timestamp in ISO 8601 format. |
| `updated` | datetime | Last update timestamp in ISO 8601 format. |

```json
{
    "id": 1,
    "user": 7,
    "picture": "/media/profile_pictures/default.jpg",
    "gender": "Withheld",
    "firstname": null,
    "lastname": null,
    "about": null,
    "created": "2026-05-11T15:19:18.612756Z",
    "updated": "2026-05-11T15:19:18.612756Z"
}
```

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 401 | `detail` | No token provided or token is invalid. | Include a valid `Authorization` header with a Bearer token. |
| 401 | `detail` | The authenticated account has been deactivated. | Contact support. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Fetches the profile record for the authenticated user. |

### Failure

| Command | Description |
|--|--|
| `SELECT` | Authentication fails — no profile query is made. |

## Related

- `014-clear-profile.md` — reset the full profile to its default state.
- `015-get-profile-info.md` — retrieve only the text fields.
- `017-get-profile-picture.md` — retrieve only the picture URL.

## Notes

The profile is created automatically alongside the user account within the same transaction. A profile will always exist for any authenticated user.

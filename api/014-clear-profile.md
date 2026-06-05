---
id: 014
title: Clear Profile
method: DELETE
path: identities/profile
auth_required: true
tags: [profile, user, reset]
category: Identity
---

# Clear Profile

DELETE

## Description

Resets the authenticated user's full profile to its default state. All fields are cleared — the picture reverts to the default, gender reverts to `Withheld`, and all text fields are set to `null`.

## Path

`DELETE identities/profile`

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

Returns the full profile in its reset state.

| Field | Type | Description |
|--|--|--|
| `id` | integer | The unique identifier of the profile. |
| `user` | integer | The user ID this profile belongs to. |
| `picture` | string | The default picture URL. |
| `gender` | string | Reverts to `Withheld`. |
| `firstname` | string | `null` after reset. |
| `lastname` | string | `null` after reset. |
| `about` | string | `null` after reset. |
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
| `UPDATE` | Resets all profile fields to their default values. |

### Failure

| Command | Description |
|--|--|
| `SELECT` | Authentication fails — no profile query is made. |

## Related

- `013-get-profile.md` — retrieve the full profile.
- `016-clear-profile-info.md` — reset only the text fields.
- `019-clear-profile-picture.md` — reset only the picture.

## Notes

This operation resets the entire profile in a single `UPDATE`. It is equivalent to calling both clear info and clear picture in one request.

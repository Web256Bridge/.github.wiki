---
id: 015
title: Get Profile Info
method: GET
path: identities/profile/info
auth_required: true
tags: [profile, info, user]
category: Identity
---

# Get Profile Info

GET

## Description

Returns only the text fields of the authenticated user's profile — gender, first name, last name, and about. Does not include the profile picture.

## Path

`GET identities/profile/info`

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
| `gender` | string | The user's gender. Possible values: `Male`, `Female`, `Withheld`. |
| `firstname` | string | The user's first name. `null` if not set. |
| `lastname` | string | The user's last name. `null` if not set. |
| `about` | string | A short bio. `null` if not set. |

```json
{
    "gender": "Withheld",
    "firstname": null,
    "lastname": null,
    "about": null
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

- `016-update-profile-info.md` — update the text fields.
- `017-clear-profile-info.md` — reset the text fields to their defaults.
- `013-get-profile.md` — retrieve the full profile including the picture.

## Notes

This endpoint uses `ProfileInfoSerializer` which exposes only the four text fields. Use the full profile endpoint to retrieve the picture URL alongside these fields.

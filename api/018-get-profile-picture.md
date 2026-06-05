---
id: 018
title: Get Profile Picture
method: GET
path: identities/profile/picture
auth_required: true
tags: [profile, picture, user]
category: Identity
---

# Get Profile Picture

GET

## Description

Returns the profile picture URL of the authenticated user.

## Path

`GET identities/profile/picture`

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
| `picture` | string | The URL of the profile picture. Returns the default picture URL if none has been set. |

```json
{
    "picture": "/media/profile_pictures/default.jpg"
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

- `019-update-profile-picture.md` — upload a new profile picture.
- `020-clear-profile-picture.md` — reset the picture to the default.
- `013-get-profile.md` — retrieve the full profile including all text fields.

## Notes

The picture field always returns a URL — never `null`. If no picture has been uploaded, the default picture URL is returned.

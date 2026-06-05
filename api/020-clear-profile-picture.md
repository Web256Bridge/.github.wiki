---
id: 020
title: Clear Profile Picture
method: DELETE
path: identities/profile/picture
auth_required: true
tags: [profile, picture, reset, user]
category: Identity
---

# Clear Profile Picture

DELETE

## Description

Resets the authenticated user's profile picture to the default image.

## Path

`DELETE identities/profile/picture`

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
| `picture` | string | The default picture URL. |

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
| `UPDATE` | Resets the picture field to the default image path. |

### Failure

| Command | Description |
|--|--|
| `SELECT` | Authentication fails — no profile query is made. |

## Related

- `019-update-profile-picture.md` — upload a new picture.
- `018-get-profile-picture.md` — retrieve the current picture URL.
- `014-clear-profile.md` — reset the full profile including all text fields.

## Notes

Clearing the picture sets the picture field to `profile_pictures/default.jpg`. The previously uploaded file is not deleted from the filesystem — storage cleanup is handled separately.

---
id: 017
title: Clear Profile Info
method: DELETE
path: identities/profile/info
auth_required: true
tags: [profile, info, reset, user]
category: Identity
---

# Clear Profile Info

DELETE

## Description

Resets all text fields of the authenticated user's profile to their default state. Gender reverts to `Withheld` and all name and about fields are set to `null`.

## Path

`DELETE identities/profile/info`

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

Returns the profile info in its reset state.

| Field | Type | Description |
|--|--|--|
| `gender` | string | Reverts to `Withheld`. |
| `firstname` | string | `null` after reset. |
| `lastname` | string | `null` after reset. |
| `about` | string | `null` after reset. |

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
| `UPDATE` | Resets gender, firstname, lastname, and about to their default values. |

### Failure

| Command | Description |
|--|--|
| `SELECT` | Authentication fails — no profile query is made. |

## Related

- `016-update-profile-info.md` — update the text fields.
- `015-get-profile-info.md` — retrieve the current text fields.
- `014-clear-profile.md` — reset the full profile including the picture.

## Notes

This operation does not affect the profile picture. Use the full profile clear endpoint to reset everything in a single request.

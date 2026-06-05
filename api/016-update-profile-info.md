---
id: 016
title: Update Profile Info
method: PUT
path: identities/profile/info
auth_required: true
tags: [profile, info, update, user]
category: Identity
---

# Update Profile Info

PUT

## Description

Updates one or more text fields of the authenticated user's profile. At least one field must be provided. Only the submitted fields are updated — omitted fields remain unchanged.

## Path

`PUT identities/profile/info`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | A valid JWT access token. |

## Query Parameters

This request does not expect query parameters.

## Body

All fields are optional but at least one must be provided.

| Field | Type | Description |
|--|--|--|
| `firstname` | string | The user's first name. Maximum 50 characters. |
| `lastname` | string | The user's last name. Maximum 50 characters. |
| `gender` | string | The user's gender. Accepted values: `Male`, `Female`, `Withheld`. |
| `about` | string | A short bio. Maximum 256 characters. Can be blank to clear the field. |

## Response

### 200 OK

Returns the full profile info in its updated state.

| Field | Type | Description |
|--|--|--|
| `gender` | string | The updated gender value. |
| `firstname` | string | The updated first name. `null` if not set. |
| `lastname` | string | The updated last name. `null` if not set. |
| `about` | string | The updated bio. `null` if not set. |

```json
{
    "gender": "Male",
    "firstname": "Rhman",
    "lastname": "Ibrahim",
    "about": "Software developer."
}
```

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 400 | `non_field_errors` | No fields provided in the request body. | Provide at least one field to update. |
| 400 | `gender` | Value is not one of the accepted choices. | Use `Male`, `Female`, or `Withheld`. |
| 400 | `about` | Exceeds 256 characters. | Shorten the text to 256 characters or less. |
| 401 | `detail` | No token provided or token is invalid. | Include a valid `Authorization` header with a Bearer token. |
| 401 | `detail` | The authenticated account has been deactivated. | Contact support. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Fetches the profile record for the authenticated user. |
| `UPDATE` | Saves the updated field values. |

### Failure

| Command | Description |
|--|--|
| `SELECT` | Authentication fails — no profile query is made. |

## Related

- `015-get-profile-info.md` — retrieve the current text fields before updating.
- `017-clear-profile-info.md` — reset all text fields to their defaults.

## Notes

Only the fields present in the request body are applied. This is handled by iterating over `validated_data` with `setattr` — fields not submitted are untouched on the model instance.

---
id: 019
title: Update Profile Picture
method: PUT
path: identities/profile/picture
auth_required: true
tags: [profile, picture, update, upload, user]
category: Identity
---

# Update Profile Picture

PUT

## Description

Uploads and sets a new profile picture for the authenticated user. The image must be a JPG, JPEG, or PNG file and must not exceed 5 MB.

## Path

`PUT identities/profile/picture`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | A valid JWT access token. |
| `Content-Type` | `multipart/form-data` | Required for file upload. |

## Query Parameters

This request does not expect query parameters.

## Body

| Field | Type | Description |
|--|--|--|
| `picture` | file | The image file to upload. Must be JPG, JPEG, or PNG. Maximum size 5 MB. |

## Response

### 200 OK

| Field | Type | Description |
|--|--|--|
| `gender` | string | The current gender value. |
| `firstname` | string | The current first name. `null` if not set. |
| `lastname` | string | The current last name. `null` if not set. |
| `about` | string | The current bio. `null` if not set. |

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 400 | `picture` | No file provided. | Include a `picture` file in the request. |
| 400 | `picture` | File exceeds 5 MB. | Upload an image smaller than 5 MB. |
| 400 | `picture` | File format is not JPG, JPEG, or PNG. | Convert the image to an accepted format. |
| 400 | `picture` | File is not a valid image. | Ensure the file is a valid image. |
| 401 | `detail` | No token provided or token is invalid. | Include a valid `Authorization` header with a Bearer token. |
| 401 | `detail` | The authenticated account has been deactivated. | Contact support. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Fetches the profile record for the authenticated user. |
| `UPDATE` | Saves the new picture path. |

### Failure

| Command | Description |
|--|--|
| `SELECT` | Authentication fails — no profile query is made. |

## Related

- `018-get-profile-picture.md` — retrieve the current picture URL.
- `020-clear-profile-picture.md` — reset the picture to the default.

## Notes

Image format validation is performed by opening the file with Pillow and checking the detected format against the allowed list. A file with a valid extension but corrupt or mismatched content will fail validation.

The previous picture file is replaced on the filesystem when a new one is uploaded. Old files are not automatically deleted — storage cleanup is handled separately.

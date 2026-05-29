# Sign Out

DELETE

## Description

Invalidates the current refresh token by blacklisting it and clears the refresh token cookie. The access token is not invalidated — it remains valid until it expires naturally.

## Path

`DELETE identities/authenticate/`

## Headers

This request does not expect additional defined headers.

## Query Parameters

This request does not expect query parameters.

## Body

This request does not expect a body.

## Response

### 204 No Content

This request does not return a response body on success. The refresh token cookie is cleared.

## Errors to Expect

| Code | Field | Condition |
|--|--|--|
| 401 | `detail` | Refresh token cookie is missing. |
| 401 | `detail` | Refresh token is invalid or has expired. |

## Notes

Sign out does not require a valid access token — only the refresh token cookie is needed. This allows sign out to succeed even after the access token has expired.

The access token cannot be invalidated server-side since it is stateless. Clients must discard the access token locally on sign out. The token will expire naturally after its 15 minute lifetime.

Blacklisting is handled by `rest_framework_simplejwt.token_blacklist`. The blacklisted token remains in the database until it expires, after which it can be pruned via simplejwt's `flushexpiredtokens` management command.
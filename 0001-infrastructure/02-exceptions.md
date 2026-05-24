# Arbiter

## Description

Arbiter is the global exception handler for the RBAC API. It intercepts all unhandled exceptions raised during request processing and converts them into standardized JSON responses. Every viewset in the system relies on Arbiter — no failure response is returned directly from a view. Instead, views either return a success response or raise an exception, and Arbiter handles the rest.

Arbiter is registered in Django settings as the `EXCEPTION_HANDLER` for DRF and is invoked automatically on every raised exception before the response reaches the client.

## Preconditions

The following must be true for Arbiter to operate correctly:

- Arbiter must be registered in `REST_FRAMEWORK` settings as the exception handler
- The raising view must not catch and suppress exceptions internally
- All exceptions must be raised, not returned as error responses

## Postconditions

After Arbiter processes an exception:

- The client always receives a structured JSON response
- Unhandled server exceptions are logged via the Python `logging` module
- No raw Django or DRF exception detail is exposed to the client on server errors

## Flow

| Step | Actor | Action | Result |
|--|--|--|--|
| 1 | View | Raises an exception instead of returning a response | Exception propagates to DRF's exception handling layer |
| 2 | DRF | Invokes the registered exception handler — Arbiter | Arbiter receives the exception and its context |
| 3 | Arbiter | Calls `flatten_message` to extract the detail from the exception | Returns a normalized message — string, list, or dict depending on the exception type |
| 4 | Arbiter | Matches the exception type against known handlers | Selects the appropriate HTTP status code and response structure |
| 5 | Arbiter | Constructs and returns a `Response` object | Client receives a structured JSON error response |

## Exception Map

| Exception | Status Code | Notes |
|--|--|--|
| `ValidationError` | 400 | `error` may be a dict of field errors or a list of messages |
| `NotAuthenticated` | 401 | Triggered when a request requires authentication and none is provided |
| `AuthenticationFailed` | 401 | Triggered when credentials are present but invalid |
| `PermissionDenied` | 403 | Logged as a warning |
| `NotFound` | 404 | Also handles `ObjectDoesNotExist` and `FileNotFoundError` |
| `MethodNotAllowed` | 405 | HTTP method not supported on the endpoint |
| `IntegrityError` | 409 | Database constraint violation — typically a duplicate entry |
| `InvalidToken` | 422 | Also handles `TokenBackendError` and `TokenError` |
| `Throttled` | 429 | Includes a `wait` field in seconds indicating when to retry |
| `APIException` | varies | Catches any remaining DRF exceptions using their own status code |
| `Exception` | 500 | Catches all unhandled exceptions — logged with full traceback |

## Response Shape

All Arbiter responses follow this structure:

```json
{
    "error": "message, list, or field error dict"
}
```

The `error` value is one of three shapes depending on the exception:

**String** — for non-field errors:
```json
{ "error": "Authentication credentials were not provided." }
```

**List** — for multiple non-field messages:
```json
{ "error": ["This field is required.", "Enter a valid value."] }
```

**Dict** — for field-level validation errors:
```json
{
    "error": {
        "username": "A user with that username already exists.",
        "password": "This field may not be blank."
    }
}
```

**Throttled** — includes an additional `wait` field:
```json
{
    "error": "Request was throttled.",
    "wait": 30
}
```

## Related Endpoints

Arbiter applies globally to all endpoints in the system.

## Related Flows

Arbiter is invoked as part of every request flow where an exception is raised.

## Notes

Arbiter uses `flatten_message` to normalize the exception detail before constructing the response. DRF exceptions expose their detail via the `detail` attribute. Django exceptions expose messages via `messages`. For anything else, `str(default_detail)` is used as a fallback.

The `wait` field on throttled responses is cast to `int` — fractional seconds are dropped. If `exc.wait` is `None`, `wait` is returned as `null`.

Server exceptions at the `Exception` level are logged with full traceback via `logger.exception`. The client receives only a generic message to avoid leaking implementation details.
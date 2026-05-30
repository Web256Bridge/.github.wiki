# Health Check

GET

## Description

Returns the current operational status of the system and its dependencies. The endpoint requires authentication and is intended for monitoring the availability of the server, database, and Redis cache.

## Path

`/health`

## Headers

| Header | Type | Description |
|--|--|--|
| `Authorization` | string | A valid session or token credential. Required — the endpoint is protected by `Sentinel`. |

## Query Parameters

This request does not expect query parameters.

## Body

This request does not expect a body.

## Response

### 200 OK

| Field | Type | Description |
|--|--|--|
| `status` | string | Overall server status. Returns `Online` when the server is reachable. |
| `database` | string | Database connectivity state. Possible values: `Up`, `Down`, `Degraded`, `Error`. |
| `redis` | string | Redis cache connectivity state. Possible values: `Up`, `Down`, `Degraded`. |
| `timestamp` | datetime | Server time at the moment of the check in ISO 8601 format. |

```json
{
    "status": "Online",
    "database": "Up",
    "redis": "Up",
    "timestamp": "2026-05-11T15:19:18.612756Z"
}
```

## Errors to Expect

| Code | Field | Condition |
|--|--|--|
| 401 | — | Request is unauthenticated. |
| 403 | — | Authenticated user does not meet the rank required by `Sentinel`. |

## Notes

- A `200 OK` response does not guarantee full system health. The `database` and `redis` fields must be individually inspected — the server can be `Online` while either dependency is `Down` or `Degraded`.

- `database` reflects connection-level health only. `Up` means the connection was successfully ensured via `ensure_connection()`. `Degraded` indicates the connection exists but is in an unstable interface state. `Error` covers any unexpected exception not classified as an `OperationalError` or `InterfaceError`.

- `redis` is checked by writing a key with a 5-second TTL and immediately reading it back. `Up` confirms both write and read succeeded. `Degraded` means the cache operation completed without raising an exception but the retrieved value did not match — indicating a potential cache inconsistency. `Down` means an exception was raised during the operation.
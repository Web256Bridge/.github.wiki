---
id: 000
title: Health Check
method: GET
path: /health
auth_required: true
tags: [health, monitoring, redis, database]
category: System
---

# Health Check

GET

## Description

Returns the current operational status of the system and its dependencies. Intended for monitoring the availability of the server, database, and Redis cache.

## Path

`GET /health`

## Headers

| Header | Value | Description |
|--|--|--|
| `Authorization` | `Bearer <access_token>` | A valid JWT access token. Required — the endpoint is protected by `Sentinel`. |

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

## Errors

| Code | Field | Condition | Resolution |
|--|--|--|--|
| 401 | — | Request is unauthenticated. | Include a valid `Authorization` header with a Bearer token. |
| 403 | — | Authenticated user does not meet the rank required by `Sentinel`. | Use an account with sufficient privileges. |

## Database Queries

### Success

| Command | Description |
|--|--|
| `SELECT` | Verifies the database connection via `ensure_connection()`. |

### Failure

| Command | Description |
|--|--|
| `SELECT` | Connection attempt fails — no transaction to roll back. |

## Related

- `002-sign-in.md` — obtain the access token required by this endpoint.
- `003-refresh-jwt.md` — refresh an expired access token.

## Notes

A `200 OK` response does not guarantee full system health. The `database` and `redis` fields must be individually inspected — the server can be `Online` while either dependency is `Down` or `Degraded`.

`database` reflects connection-level health only. `Up` means the connection was successfully ensured via `ensure_connection()`. `Degraded` indicates the connection exists but is in an unstable interface state. `Error` covers any unexpected exception not classified as an `OperationalError` or `InterfaceError`.

`redis` is checked by writing a key with a 5-second TTL and immediately reading it back. `Up` confirms both write and read succeeded. `Degraded` means the cache operation completed without raising an exception but the retrieved value did not match — indicating a potential cache inconsistency. `Down` means an exception was raised during the operation.
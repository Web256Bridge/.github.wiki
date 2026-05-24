# Throttler

## Description

Throttler is a Redis-backed rate limiter implemented as a Python decorator. It controls how frequently a client can access a specific endpoint within a defined time window. When the limit is exceeded, Throttler raises a `Throttled` exception which is handled by Arbiter and returned to the client as a structured error response.

Throttler is applied per view method using the decorator pattern. It is currently disabled globally via `_ENABLED = False` and can be enabled per deployment without modifying individual views.

## Preconditions

- Redis must be available and configured as the default cache backend via `django-redis`
- Throttler must be applied as a decorator on the target view method
- `_ENABLED` must be set to `True` for rate limiting to take effect — when disabled, all requests pass through unconditionally

## Postconditions

- Allowed requests pass through to the view and receive `X-RateLimit-*` headers in the response
- Rejected requests never reach the view — a `Throttled` exception is raised immediately
- Redis holds the request count per client per rate hash, expiring automatically after the defined window

## Flow

| Step | Actor | Action | Result |
|--|--|--|--|
| 1 | View | Decorated method is called | Throttler wrapper intercepts the request before the view executes |
| 2 | Throttler | Checks `_ENABLED` | If disabled, request passes through immediately with no rate checking |
| 3 | Throttler | Calls `allow_request` | Identifies the client and checks their request count in Redis |
| 4 | Redis | Atomically increments the request counter via `INCR` | Returns the current count for this client within the active window |
| 5 | Throttler | Compares count against `max_requests` | If within limit, request is allowed — if exceeded, `ttl` is read from Redis as `wait_time` |
| 6 | Throttler | Raises `Throttled(wait=wait_time)` if limit exceeded | Arbiter intercepts the exception and returns a 429 response to the client |
| 7 | Throttler | If allowed, calls the view and receives the response | Adds `X-RateLimit-*` headers to the response before returning |

## Rate Format

Throttler accepts a rate string in the format `"max_requests/NUnit"` where `N` is a positive integer multiplier and `Unit` is one of `minute`, `hour`, or `day`.

| Example | Max Requests | Window |
|--|--|--|
| `"1/4minute"` | 1 | 240 seconds |
| `"5/1minute"` | 5 | 60 seconds |
| `"100/2hour"` | 100 | 7200 seconds |
| `"1000/1day"` | 1000 | 86400 seconds |

The default rate is `"1/4minute"` — 1 request per 4 minutes.

## Client Identification

Throttler identifies clients using a two-tier strategy:

| Client Type | Identifier | Notes |
|--|--|--|
| Authenticated | `account:{id}` | Uses `request.account.id` — hashed with SHA-256 for privacy |
| Anonymous | `anon:{ip}` | Uses `X-Forwarded-For` if present, falls back to `REMOTE_ADDR` — hashed with SHA-256 |

The final Redis cache key follows the pattern:

```
throttle:{rate_hash}:{client_hash}
```

Where `rate_hash` is the first 8 characters of the MD5 hash of the rate string — ensuring different rates produce independent counters for the same client.

## Response Headers

Every allowed request receives the following headers in its response:

| Header | Value | Description |
|--|--|--|
| `X-RateLimit-Limit` | integer | Maximum requests allowed in the window |
| `X-RateLimit-Remaining` | integer | Requests remaining in the current window |
| `X-RateLimit-Reset` | integer | Seconds until the current window resets |

## Wait Time

When a request is rejected, `wait_time` is read from `redis.ttl(cache_key)` — the remaining TTL of the counter key in **seconds**. This value is passed to `Throttled(wait=wait_time)` and ultimately returned to the client via Arbiter.

The retry timestamp can be computed as:

```python
import time
retry_at = int(time.time()) + wait_time
```

## Fail Open Behavior

If Redis is unavailable or raises an exception during `allow_request`, Throttler fails open — the request is allowed through and no headers are added. This prevents Redis downtime from blocking all traffic.

## Related Endpoints

Throttler is applied per endpoint via decorator. Relevant endpoints will reference Throttler in their individual documentation.

## Related Flows

- Arbiter — handles the `Throttled` exception raised by Throttler and returns the structured 429 response to the client

## Errors to Expect

| Condition | Exception | Status | Notes |
|--|--|--|--|
| Rate limit exceeded | `Throttled` | 429 | `wait` and `retry_at` included in response body |
| Redis unavailable | none | — | Throttler fails open — request passes through |
| Invalid rate format | `ValueError` | — | Raised at instantiation time, not at request time |

## Notes

Throttler is currently disabled globally via `_ENABLED = False`. Enabling it requires only flipping this flag — no changes to individual views are needed.

The rate hash uses MD5 truncated to 8 characters. This is not used for security — it is only a compact key component to namespace counters by rate configuration.

The `_add_rate_limit_headers` method reads the current count from Django's cache layer rather than Redis directly. If the cache and Redis are out of sync, header values may be slightly inaccurate — this is an acceptable tradeoff for header convenience.
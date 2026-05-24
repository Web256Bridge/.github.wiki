# Sentinel

## Description

Sentinel is a JWT authentication and authorization decorator applied per view method. It intercepts requests before the view executes, verifies the JWT token, checks the user's active state, and enforces optional role, permission, and group requirements. If any check fails, Sentinel raises the appropriate exception which Arbiter handles and returns to the client.

Sentinel can be used with or without arguments — applied as `@Sentinel` for authentication only, or as `@Sentinel(role=2)`, `@Sentinel(permission="can_edit")`, or `@Sentinel(group="editors")` for additional authorization checks. Multiple checks can be combined in a single decorator call.

## Preconditions

- A valid JWT access token must be present in the request — typically in the `Authorization: Bearer <token>` header
- `JWTAuthentication` must be configured in DRF settings
- `RoleOperations.check_authority` must be available for role-based checks
- The `User` model must expose `is_active`, `has_perm`, and `groups`

## Postconditions

- On success, `request.user` is set to the authenticated `User` instance and the view executes normally
- On failure, the appropriate exception is raised and Arbiter returns the structured error response — the view never executes

## Flow

| Step | Actor | Action | Result |
|--|--|--|--|
| 1 | View | Decorated method is called | Sentinel wrapper intercepts the request |
| 2 | Sentinel | Calls `JWTAuthentication.authenticate(request)` | Returns `(user, token)` on success or `None` if no token is present |
| 3 | Sentinel | Checks if `auth` is `None` | Raises `NotAuthenticated` if no valid token was found |
| 4 | Sentinel | Checks `user.is_active` | Raises `AuthenticationFailed` if the account has been deactivated |
| 5 | Sentinel | Checks `role` if provided | Raises `PermissionDenied` if `RoleOperations.check_authority` returns `False` |
| 6 | Sentinel | Checks `permission` if provided | Raises `PermissionDenied` if `user.has_perm` returns `False` |
| 7 | Sentinel | Checks `group` if provided | Raises `PermissionDenied` if the user does not belong to the named group |
| 8 | Sentinel | Sets `request.user = user` | Authenticated user is available to the view |
| 9 | View | Executes normally | Response is returned to the client |

## Usage

**Authentication only — no arguments:**
```python
@Sentinel
def post(self, request):
    ...
```

**With role check:**
```python
@Sentinel(role=2)
def delete(self, request):
    ...
```

**With permission check:**
```python
@Sentinel(permission="identities.delete_user")
def delete(self, request):
    ...
```

**With group check:**
```python
@Sentinel(group="editors")
def patch(self, request):
    ...
```

**Combined checks:**
```python
@Sentinel(role=2, permission="identities.delete_user")
def delete(self, request):
    ...
```

## Authorization Parameters

| Parameter | Type | Description |
|--|--|--|
| `role` | `int \| None` | Minimum role level required — checked via `RoleOperations.check_authority` |
| `permission` | `str \| None` | Django permission codename required — checked via `user.has_perm` |
| `group` | `str \| None` | Group name the user must belong to — checked via `user.groups.filter` |

All parameters are optional. When none are provided, Sentinel enforces authentication and active state only.

## Related Endpoints

Sentinel is applied per endpoint via decorator. Relevant endpoints will reference Sentinel in their individual documentation.

## Related Flows

- Arbiter — handles all exceptions raised by Sentinel and returns structured error responses to the client
- Throttler — may be applied alongside Sentinel on the same view method

## Errors to Expect

| Condition | Exception | Status | Message |
|--|--|--|--|
| No token or invalid token | `NotAuthenticated` | 401 | Authentication failed, please check your credentials |
| Account is deactivated | `AuthenticationFailed` | 401 | This user has been deactivated |
| Role requirement not met | `PermissionDenied` | 403 | Unauthorized access, insufficient rank |
| Permission requirement not met | `PermissionDenied` | 403 | Unauthorized access, missing permission |
| Group requirement not met | `PermissionDenied` | 403 | Unauthorized access, missing group membership |

## Notes

Sentinel uses a dual-call pattern — it can be used with or without arguments. When called with no arguments as `@Sentinel`, Python passes the decorated function directly to `__call__`. When called with arguments as `@Sentinel(role=2)`, `__call__` receives the arguments and returns `_decorate` as the actual decorator. Both paths converge at `_decorate`.

Authorization checks are ordered — role is checked before permission, permission before group. If any check fails, subsequent checks are not evaluated and the exception is raised immediately.

`request.user` is set only after all checks pass. Views decorated with Sentinel can safely access `request.user` as a fully authenticated and authorized `User` instance.
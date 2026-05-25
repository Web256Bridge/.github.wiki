# RBAC API

## Health

1. `health/`

A lightweight endpoint to verify the API is reachable and core services are operational. Equivalent to a Redis PING/PONG.

|##| Method | Description |
|--|--|--|
|01| GET | Returns the current health status of the API |

## Authentication

### Authenticate

2. `identities/authenticate/`

Handles all JWT authentication operations — signin, token refresh, and signout.

|##| Method | Description |
|--|--|--|
|02| POST | Sign-in — issue access and refresh tokens |
|03| PUT | Refresh — issue a new access token using a valid refresh token |
|04| DELETE | Sign-out — invalidate the current refresh token |

### Recovery

3. `identities/recovery/`

Manages user recovery keys.

|##| Method | Description |
|--|--|--|
|05| GET | Get status |
|06| POST | Issue a new keys batch |
|07| PUT | Rotate the existing keys batch |
|08| DELETE | Blacklist current keys batch |

## Identities

### Users

4. `identities/`

Core identity management — user creation and deletion.

|##| Method | Description |
|--|--|--|
|09| POST | Sign-up — create a new user |
|10| DELETE | Delete a user |

### Profile

5. `identities/profile/`

Manages personal data attached to a user identity, separate from credentials.

|##| Method | Description |
|--|--|--|
|11| PATCH | Update profile data |
|12| DELETE | Clear profile data |

### Password

6. `identities/password/`

Handles all password-related operations.

|##| Method | Description |
|--|--|--|
|13| POST | Confirm current password |
|14| PATCH | Update password |
|15| PUT | Reset password |

## Authority

### Users

7. `identities/authorize/`

Manages user-level permission and group assignments.

|##| Method | Description |
|--|--|--|
|16| PATCH | Assign permissions or groups to a user |
|17| DELETE | Remove permissions or groups from a user |

#### Activation

8. `identities/activation/`

Controls the user active state — managed by superusers.

|##| Method | Description |
|--|--|--|
|18| POST | Activate a user |
|19| DELETE | Deactivate a user |

#### Roles

9. `identities/roles/`

Handles role promotion and demotion within the privilege hierarchy.

|##| Method | Description |
|--|--|--|
|20| PATCH | Promote or demote the user (provide the role directly) |
|21| POST | Promote a user: user → staff → admin → superuser |
|22| DELETE | Demote a user: superuser → admin → staff → user |

### Permissions

10. `permissions/`

Manages permissions.

|##| Method | Description |
|--|--|--|
|23| POST | Create a new permission |
|24| DELETE | Delete a permission |

#### Permissions Authority

11. `permissions/authorize/`

Manages permission assignments to users and groups.

|##| Method | Description |
|--|--|--|
|25| PATCH | Assign users or groups to a permission |
|26| DELETE | Remove users or groups from a permission |

### Groups

12. `groups/`

Manages group records.

|##| Method | Description |
|--|--|--|
|27| POST | Create a new group |
|28| DELETE | Delete a group |

#### Groups Authority

13. `groups/authorize/`

Manages group assignments to users and permissions.

|##| Method | Description |
|--|--|--|
|29| PATCH | Assign users or permissions to a group |
|30| DELETE | Remove users or permissions from a group |
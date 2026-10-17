The backend is a **stateless REST API** secured with **Spring Security** and **JWT (JSON Web Tokens)**. Users sign in once, receive a signed token and send it in every protected request:

```
Authorization: Bearer <token>
```

## Overview

| Topic | Implementation |
| --- | --- |
| Authentication | Email + password, checked by Spring Security's `AuthenticationManager` |
| Password storage | **BCrypt** hash; the plain-text password is never stored or returned |
| Token | JWT signed with **HMAC SHA-256 (HS256)**, valid for **15 minutes** (900 seconds) |
| Authorization | Roles **`USER`** and **`ADMIN`**, read from the `roles` claim of the JWT |
| Sessions | **Stateless**: no server session and no cookies |
| CSRF | Disabled, because authentication uses the `Authorization` header and not browser cookies |
| CORS | Only the frontend origin `http://localhost:5173` is allowed |
| Errors | Short JSON messages (`401`, `403`, `400`, `404`, `409`), no stack traces |

## Authentication flow

1. The user sends `POST /api/v1/auth/login` with email and password.
2. Spring Security loads the user by email (case-insensitive) and checks the password against the **BCrypt** hash.
3. If the credentials are valid, `JWTService` creates a signed token with:
   - `sub`: the user id
   - `iss`: `lessons-of-wellbeing`
   - `iat` / `exp`: issue and expiry time (15 minutes)
   - `roles`: `["USER"]` or `["ADMIN"]`
4. The response contains `accessToken`, `tokenType: "Bearer"`, `expiresIn` and the public user data.
5. For every protected request, the token is decoded and validated: **signature, expiry and issuer**. Its `roles` are converted to `ROLE_USER` / `ROLE_ADMIN`.

<!-- Diagram or screenshot of the login flow (optional) -->

> 📸 _Screenshot to be added._

## Passwords

- Passwords are hashed with `BCryptPasswordEncoder` before they are saved.
- Registration requires at least **8 characters**, and passwords are limited to **72 bytes** (the BCrypt limit). Longer passwords are rejected instead of being silently cut.
- A wrong password and an unknown email return **the same message** (`Invalid email or password.`), so the API does not reveal which emails are registered.
- Email addresses are trimmed and stored in lower case, and must be unique (also checked by a database constraint).
- `UserDTOResponse` never contains the password or its hash.

## JWT configuration

| Setting | Value / source |
| --- | --- |
| Algorithm | HS256 |
| Secret | `JWT_SECRET` in `.env`, **Base64**, at least **32 random bytes** (the application refuses to start with a shorter secret) |
| Issuer | `jwt.issuer=lessons-of-wellbeing` (tokens from another issuer are rejected) |
| Lifetime | `jwt.expires-in-seconds=900` (must be between 1 second and 24 hours) |

The secret is never committed: `.env` is listed in `.gitignore`, and only `.env.example` (keys without values) is in the repository.

## Roles and access rules

| Endpoint | Public | `USER` | `ADMIN` |
| --- | :---: | :---: | :---: |
| `POST /auth/register`, `POST /auth/login` | ✅ | ✅ | ✅ |
| `GET /sessions` (calendar) | ✅ | ✅ | ✅ |
| `GET /auth/me`, `GET /sessions/{id}` | ❌ 401 | ✅ | ✅ |
| `POST /bookings` | ❌ 401 | ✅ | ❌ 403 |
| `GET /bookings/me`, `DELETE /bookings/{id}` | ❌ 401 | ✅ own bookings only | ✅ own bookings only |
| `/admin/**` (dashboard, all reservations, create / edit / delete sessions) | ❌ 401 | ❌ 403 | ✅ |

The `/admin/**` rule is enforced in `SecurityConfiguration` with `hasRole("ADMIN")`:

```java
.requestMatchers(HttpMethod.POST, endpoint + "/auth/login", endpoint + "/auth/register").permitAll()
.requestMatchers(HttpMethod.GET, endpoint + "/sessions").permitAll()
.requestMatchers(endpoint + "/admin/**").hasRole("ADMIN")
.anyRequest().authenticated();
```

## Data ownership

Besides the role checks, the services make sure users only touch their own data:

- **The user always comes from the JWT** (`sub` claim), never from the request body, so nobody can book in another user's name.
- `GET /bookings/me` returns only the bookings of the signed-in user.
- Cancelling another user's booking returns **404** (not 403), so the API does not reveal that the booking exists.
- **Admins cannot book sessions** (403 `Admins cannot book sessions.`); they manage them.
- The same user cannot book the same class twice: a `unique (user_id, class_id)` constraint protects it, also for simultaneous requests (409).
- Deleted sessions are hidden and cannot be booked, edited or opened (404).

## Input validation

- All request bodies are validated with **Bean Validation** (`@Valid`, `@NotBlank`, `@Email`, `@Size`, `@Pattern`, `@Future`, etc.).
- Invalid input returns `400` with a general message, without internal details.
- Business rules are also checked on the server, not only in the frontend: for example, notes are mandatory for Kombucha/Tea bookings, and new sessions must start in the future.

## Error responses

Errors are handled by `GlobalExceptionHandler` and the security entry points, always as short JSON:

```json
{ "status": 401, "message": "Please sign in again." }
```

| Status | When |
| --- | --- |
| `400` | Invalid input or a broken business rule |
| `401` | Missing, invalid or expired token, or wrong credentials |
| `403` | The user's role does not allow the action |
| `404` | Resource not found (or not owned by the user) |
| `409` | Duplicate email, duplicate booking, booking already cancelled |
| `500` | Unexpected error, with a generic message; only the exception type is logged |

## Other protections

- **No caching of sensitive responses:** login, register and `/auth/me` send `Cache-Control: no-store`.
- **H2 console** is only available in the local `h2` profile and is disabled in the `mysql` profile.
- **Frame options** are set to `sameOrigin`.
- **Demo accounts** (demo user and demo admin) are created only in the `h2` profile and only when their passwords are set in `.env` (at least 12 characters).

## Security tests

Security is covered by automated tests (see [Testing](Testing)):

- `AuthIntegrationTest`: valid, missing, malformed, expired, wrong-issuer and tampered tokens; BCrypt hashing; same error for wrong password and unknown email.
- `AdminIntegrationTest`: the `ADMIN` role in the JWT, and 403 for users on admin endpoints.
- `BookingIntegrationTest`: users only see and cancel their own bookings.
- `*ControllerTest`: 401 / 403 for every protected endpoint.

<!-- Screenshot: e.g. a 401 / 403 response in Postman -->

> 📸 _Screenshot to be added._

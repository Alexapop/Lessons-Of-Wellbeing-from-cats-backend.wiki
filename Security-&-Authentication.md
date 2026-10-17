### Authentication

The backend uses **Spring Security** and **JWT Bearer authentication**. Authentication is stateless: the server does not create an HTTP session to remember the signed-in user.

All API endpoints use the `/api/v1` prefix.

The authentication flow works as follows:

1. The client sends an email and password to `POST /api/v1/auth/login`.
2. `AuthenticationManager` delegates authentication to `DaoAuthenticationProvider`.
3. `CustomUserDetailsService` finds the user by email, ignoring letter case.
4. `BCryptPasswordEncoder` verifies the password against the stored hash.
5. `JWTService` generates a signed access token.
6. The response contains `accessToken`, `tokenType`, `expiresIn`, and `user`.

Protected requests must include:

`Authorization: Bearer <accessToken>`

Spring Security's OAuth2 Resource Server support validates the JWT before allowing access to protected endpoints.

---

### JWT Generation and Validation

JWT configuration is implemented in `JwtConfiguration.java` and `JWTService.java`.

| Property | Current implementation |
|---|---|
| Signing algorithm | `HS256` |
| Secret | Loaded from `JWT_SECRET` |
| Secret format | Base64-encoded key containing at least 32 decoded bytes |
| Issuer | `lessons-of-wellbeing` |
| Token lifetime | 900 seconds — 15 minutes |
| Allowed configured lifetime | Between 1 and 86,400 seconds |
| Subject | User ID |
| Authorities source | JWT `roles` claim |

Each generated token includes:

- `iss`: token issuer.
- `sub`: authenticated user ID.
- `iat`: issue time.
- `exp`: expiration time.
- `roles`: the user's role.

The decoder verifies the signature, issuer, and token timestamps. Timestamp validation is configured with zero clock-skew allowance.

The JWT does not contain the user's password, password hash, address, or phone number.

---

### Password Storage and Validation

Passwords are hashed using **BCrypt** before being stored in the database. Authentication compares the submitted password with the stored hash through `BCryptPasswordEncoder`.

The current password requirements differ between registration and development demo accounts:

| Account creation flow | Minimum length | Maximum UTF-8 size |
|---|---:|---:|
| Public registration | 8 characters | 72 bytes |
| Demo account initialization | 12 characters | 72 bytes |

`RegisterDTORequest` validates the registration password with `@NotBlank` and `@Size(min = 8, max = 72)`. `AuthService` additionally checks the UTF-8 byte length before hashing.

The byte limit matters because some characters occupy more than one UTF-8 byte.

Login also rejects passwords exceeding 72 UTF-8 bytes.

---

### Registration

`POST /api/v1/auth/register` is publicly accessible.

Registration requires:

- First name.
- Last name.
- Email.
- Phone number.
- Address.
- Password.

The backend validates the request using Jakarta Bean Validation and additional service checks.

During registration:

1. The email is trimmed and converted to lowercase.
2. An existing account with the same email is checked using a case-insensitive lookup.
3. Password byte length and phone digit count are validated.
4. The password is hashed with BCrypt.
5. The user is saved with the default `USER` role.
6. The endpoint returns `201 Created` with a `UserDTOResponse`.

The registration DTO does not provide a role field, so public registration does not allow clients to choose `ADMIN`.

The email column has a unique database constraint. Duplicate-email conflicts are also handled when simultaneous registration requests reach the database.

Registration returns user data; it does not issue an access token.

---

### Authorization

Access rules are defined in `SecurityConfiguration.java`.

| Endpoint | Access rule |
|---|---|
| `POST /api/v1/auth/register` | Public |
| `POST /api/v1/auth/login` | Public |
| `GET /api/v1/sessions` | Public |
| `/api/v1/admin/**` | Requires `ADMIN` |
| All remaining requests | Require authentication |
| `/h2-console/**` | Public through the security filter when the H2 console is enabled |

The public sessions rule applies to the collection endpoint. A session-detail request such as `GET /api/v1/sessions/{id}` requires authentication.

The JWT `roles` claim is converted into Spring Security authorities with the `ROLE_` prefix:

- `USER` becomes `ROLE_USER`.
- `ADMIN` becomes `ROLE_ADMIN`.

Admin endpoints use `hasRole("ADMIN")`.

These rules are enforced by the backend independently of frontend route guards.

---

### Booking Ownership and Access

Booking operations identify the signed-in user through the validated JWT subject, rather than accepting an owner ID from the request body.

`BookingController` passes `jwt.getSubject()` to `BookingService`.

The service applies the following rules:

- **Create a booking:** the booking belongs to the authenticated user.
- **Administrator restriction:** administrators cannot create bookings; the service returns `403 Forbidden`.
- **List personal bookings:** `GET /api/v1/bookings/me` retrieves only the authenticated user's bookings.
- **Cancel a booking:** `DELETE /api/v1/bookings/{id}` searches using both the booking ID and the authenticated user's ID.
- **Another user's booking:** cancellation returns `404 Not Found`, rather than exposing whether that booking exists.

Cancellation changes the booking status to `CANCELLED`; it does not delete the database row.

Duplicate bookings are checked in the service and protected by a database uniqueness constraint on the user/session pair.

---

### Current User and Response Data

`GET /api/v1/auth/me` reads the user ID from the JWT subject and retrieves the corresponding user from the database.

`UserDTOResponse` exposes:

- ID.
- First name and last name.
- Email.
- Phone number.
- Address.
- Role.

It does not expose the password hash.

Successful login, registration, and current-user responses include `Cache-Control: no-store`.

---

### CORS and CSRF Configuration

The current CORS configuration allows:

| Setting | Value |
|---|---|
| Origin | `http://localhost:5173` |
| Methods | `GET`, `POST`, `PUT`, `DELETE` |
| Request headers | All headers |
| Configuration scope | All paths |

Credentialed cross-origin cookie requests are not enabled.

CSRF protection is disabled in the current security configuration. The authentication flow uses an explicitly supplied Bearer header, rather than authentication cookies automatically attached by the browser.

The backend also configures:

- `SessionCreationPolicy.STATELESS`.
- Disabled request caching.
- `X-Frame-Options: SAMEORIGIN`.

---

### Security Error Responses

Security filter handlers and `GlobalExceptionHandler` return JSON errors containing `status` and `message`.

| Situation | HTTP status | Response behavior |
|---|---:|---|
| Invalid login credentials | `401` | `Invalid email or password.` |
| Missing, invalid, or expired authentication on a protected endpoint | `401` | `Please sign in again.` |
| Insufficient permissions | `403` | Access-denied message |
| Invalid DTO input or malformed request body | `400` | `Please provide valid input.` |
| Duplicate registration email | `409` | Conflict response |
| Booking unavailable to the current owner | `404` | Not-found response |
| Unexpected application error | `500` | Generic error message |

Security-filter `401` responses also include `WWW-Authenticate: Bearer`.

Unexpected exceptions are not returned as stack traces in the JSON response. The exception handler logs the exception class and sends a generic message to the client.

---

### Development Configuration

The checked-in configuration activates the `h2` profile.

In this profile:

- The H2 console is enabled at `/h2-console`.
- The security configuration permits requests to the console.
- Optional demo user and administrator accounts can be initialized.
- Demo passwords are read from `DEMO_USER_PASSWORD` and `DEMO_ADMIN_PASSWORD`.
- Account creation is skipped when the corresponding password is blank or the email already exists.
- Demo passwords must contain at least 12 characters and no more than 72 UTF-8 bytes.

The JWT signing secret is supplied through `JWT_SECRET`. The application supports loading configuration from an optional local `.env` file.

---

### Token Expiration and Logout

The backend currently provides access-token authentication without a refresh-token or logout endpoint.

- Access tokens expire after the configured lifetime.
- The client must authenticate again to obtain a new token.
- Frontend logout discards the client's authentication state.
- Frontend logout does not revoke an already-issued JWT on the server.
- Admin authorization uses the role stored in the token, so a database role change is not automatically reflected in an existing token.

There is no token-revocation mechanism in the current authentication implementation.
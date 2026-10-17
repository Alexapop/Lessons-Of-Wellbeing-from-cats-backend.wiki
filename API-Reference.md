The backend exposes a REST API under `/api/v1`.

**Local base URL:** `http://localhost:8080/api/v1`

Requests with a body use `Content-Type: application/json`. Protected endpoints require:

```http
Authorization: Bearer <accessToken>
```

All paths below are relative to the base URL. Examples use illustrative values; resource IDs must exist in the database.

---

### Authentication

| Method | Endpoint | Access | Success response |
|---|---|---|---|
| POST | `/auth/register` | Public | `201 Created` — user profile |
| POST | `/auth/login` | Public | `200 OK` — access token and user profile |
| GET | `/auth/me` | Authenticated | `200 OK` — current user profile |

#### Register

```json
{
  "firstName": "Elena",
  "lastName": "Garcia",
  "email": "elena@example.com",
  "phoneNumber": "+34 612345678",
  "address": "Calle Luna 12",
  "password": "ExamplePassword123!"
}
```

All fields are required.

- Names, email, and address: maximum 255 characters.
- Phone: maximum 20 characters, with 7–15 digits and accepted phone-format characters.
- Password: minimum 8 characters and maximum 72 UTF-8 bytes.
- Email is normalized to lowercase and must be unique.
- New accounts receive the `USER` role.

Returns the created profile without issuing a token. Duplicate email returns `409 Conflict`.

#### Login

```json
{
  "email": "elena@example.com",
  "password": "ExamplePassword123!"
}
```

Example response:

```json
{
  "accessToken": "<JWT>",
  "tokenType": "Bearer",
  "expiresIn": 900,
  "user": {
    "id": 1,
    "firstName": "Elena",
    "lastName": "Garcia",
    "email": "elena@example.com",
    "phoneNumber": "+34 612345678",
    "address": "Calle Luna 12",
    "role": "USER"
  }
}
```

`expiresIn` is expressed in seconds. Invalid credentials return `401 Unauthorized`.

`GET /auth/me` returns the same user-profile structure shown inside `user`.

Successful authentication-controller responses include `Cache-Control: no-store`. No refresh-token or logout endpoint is implemented.

---

### Sessions

| Method | Endpoint | Access | Success response |
|---|---|---|---|
| GET | `/sessions` | Public | `200 OK` — array of upcoming sessions |
| GET | `/sessions/{id}` | Authenticated | `200 OK` — session details |

`{id}` is the session ID.

The collection returns upcoming sessions ordered by start date and time. It returns a JSON array, without pagination.

Session response structure:

| Field | Content |
|---|---|
| `id` | Session ID |
| `title`, `description` | Session information |
| `level` | Class-level enum |
| `location` | Session location |
| `startDateTime` | Local date-time, such as `2026-12-01T10:00:00` |
| `durationMinutes` | Duration in minutes |
| `category` | Object containing `id` and `name` |
| `guide` | Object containing `id` and `name` |
| `hosts` | Array of objects containing `id` and `name` |
| `drinks` | Array of drink labels |

An unavailable session returns `404 Not Found`.

---

### Bookings

| Method | Endpoint | Access | Success response |
|---|---|---|---|
| POST | `/bookings` | USER | `201 Created` — created booking |
| GET | `/bookings/me` | Authenticated | `200 OK` — own bookings |
| DELETE | `/bookings/{id}` | Authenticated owner | `200 OK` — cancelled booking |

For cancellation, `{id}` is the **booking ID**, not the session ID.

#### Create a Booking

```json
{
  "sessionId": 1,
  "name": "Elena Garcia",
  "email": "elena@example.com",
  "phone": "+34 612345678",
  "notes": "I would prefer herbal tea."
}
```

- `sessionId` must be positive and identify an available session.
- Name, email, and phone are required.
- Name and email have a maximum length of 255 characters.
- Phone has a maximum length of 20 characters and must match the accepted phone format.
- Notes have a maximum length of 500 characters.
- Nonblank notes are required for `KOMBUCHA_TEA_LOUNGE` sessions.
- The booking owner is taken from the JWT.
- Administrators cannot create bookings.
- A duplicate user/session booking returns `409 Conflict`.

The creation response contains:

`id`, `sessionId`, `sessionTitle`, `sessionStartDateTime`, `userId`, `status`, `notes`, and `createdAt`.

#### List and Cancel Bookings

`GET /bookings/me` returns only the authenticated user's bookings, ordered by session start date descending.

Each item contains:

`id`, `status`, `notes`, `createdAt`, and a nested `session` object.

`DELETE /bookings/{id}` changes the status to `CANCELLED` and returns the updated item. The record remains in the database.

- Unknown booking or booking belonging to another user: `404 Not Found`.
- Already-cancelled booking: `409 Conflict`.

---

### Reservation Validation

| Method | Endpoint | Access | Success response |
|---|---|---|---|
| POST | `/sessions/{id}/reservations` | Authenticated | `200 OK` — validated reservation details |

This endpoint validates details but **does not create a stored booking**. Use `POST /bookings` to save a booking.

The request contains `name`, `email`, `phone`, and optional `notes`, using the same contact-field validation as booking creation. Drink preferences are required for Kombucha & Tea Lounge sessions.

The response contains:

`sessionId`, `sessionTitle`, `name`, `email`, `phone`, and `notes`.

---

### Administration

All `/admin/**` endpoints require the `ADMIN` role.

| Method | Endpoint | Success response |
|---|---|---|
| GET | `/admin/dashboard` | `200 OK` — dashboard statistics |
| GET | `/admin/bookings` | `200 OK` — all bookings with user and session details |
| GET | `/admin/session-options` | `200 OK` — categories, levels, guides, and hosts |
| POST | `/admin/sessions` | `201 Created` — created session |
| PUT | `/admin/sessions/{id}` | `200 OK` — updated session |
| DELETE | `/admin/sessions/{id}` | `204 No Content` |

#### Dashboard and Form Options

The dashboard response contains:

- `totalSessions`: active sessions.
- `upcomingSessions`: upcoming sessions.
- `confirmedReservations`: confirmed bookings.
- `cancelledReservations`: cancelled bookings.
- `registeredUsers`: accounts with the `USER` role.

`GET /admin/session-options` returns category and level enum lists, plus guide and host options containing `id` and `name`.

`GET /admin/bookings` returns booking details with a nested session and user contact data. Password hashes are never included.

#### Create or Update a Session

Both operations use the same request structure:

```json
{
  "title": "Morning Yoga",
  "description": "A gentle session to start the day.",
  "category": "YOGA",
  "level": "BEGINNERS",
  "location": "Sanctuary Studio",
  "startDateTime": "2026-12-01T10:00:00",
  "durationMinutes": 60,
  "guideId": 1,
  "hostIds": [1, 2]
}
```

Validation rules:

- Title: required, maximum 255 characters.
- Description: required, maximum 500 characters.
- Location: required, maximum 100 characters.
- Category and level: required enum values.
- Start date-time: required and in the future.
- Duration: between 15 and 480 minutes.
- Guide: positive ID referencing an existing guide.
- Hosts: at least one existing host, identified by a positive ID.

Choose a future date when using the example. Invalid category, guide, or host references return `400 Bad Request`.

Both operations return the session structure documented above.

#### Delete a Session

Deletion is logical: the session is hidden from the calendar, and its confirmed bookings become `CANCELLED`. Historical records are retained.

An unknown or already-deleted session returns `404 Not Found`.

---

### Enum Values

| Field | Accepted values |
|---|---|
| Role | `USER`, `ADMIN` |
| Category | `YOGA`, `AYURVEDA`, `KOMBUCHA_TEA_LOUNGE` |
| Level | `GENTLE_RESTORATIVE`, `ALL_LEVELS`, `ENERGETIC_FLOW`, `BEGINNERS` |
| Booking status | `CONFIRMED`, `CANCELLED` |

---

### Error Responses

Errors use a JSON object containing `status` and `message`.

```json
{
  "status": 401,
  "message": "Please sign in again."
}
```

| Status | Meaning |
|---|---|
| `400 Bad Request` | Invalid input, malformed body, missing drink preferences, or invalid session references |
| `401 Unauthorized` | Missing, invalid, or expired authentication; invalid login credentials |
| `403 Forbidden` | Insufficient role permissions or administrator attempting to book |
| `404 Not Found` | Resource unavailable or booking not owned by the authenticated user |
| `409 Conflict` | Duplicate email, duplicate booking, or booking already cancelled |
| `500 Internal Server Error` | Unexpected server failure |

Messages depend on the operation. Unexpected failures return a generic message rather than a stack trace.
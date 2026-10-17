The backend is tested with **JUnit 5**, **Mockito**, **Spring Boot Test**, **MockMvc** and **Spring Security Test**. Integration tests use an in-memory **H2** database, so no external database is needed.

## Summary

| Test type | Annotation / tool | Classes | Tests |
| --- | --- | --- | --- |
| Unit tests (services and mapper) | `@ExtendWith(MockitoExtension.class)`, plain JUnit | 5 | **29** |
| Web layer tests (controllers + security) | `@WebMvcTest` + `SecurityConfiguration` | 4 | **24** |
| Integration tests | `@SpringBootTest`, `@DataJpaTest` | 5 | **27** |
| **Total** | | **14** | **80** ✅ all passing |


## Unit tests

Services are tested in isolation: repositories and other dependencies are replaced with Mockito mocks.

| Class | Tests | What is covered |
| --- | --- | --- |
| `BookingServiceTest` | 13 | Saving a booking for the signed-in user, `CONFIRMED` status, empty notes stored as `null`, no booking without notes for Kombucha/Tea, duplicate booking (409), unknown user, listing the user's bookings, cancelling (status becomes `CANCELLED`), cancelling another user's booking (404), cancelling twice (409) |
| `ReservationServiceTest` | 5 | Notes are mandatory for Kombucha/Tea sessions, optional for other categories, unknown session (404) |
| `ClassServiceTest` | 5 | Upcoming classes in Madrid time, sorted by start date, empty list, class by id, 404 for unknown class |
| `ClassMapperTest` | 5 | Mapping a class to the API response: category, guide, hosts, drinks for the Kombucha Tea Lounge |
| `AdminServiceTest` | 1 | Admin overview counters (sessions, upcoming sessions, confirmed/cancelled reservations, users) |

## Web layer tests

Each controller is loaded with the real `SecurityConfiguration`, so these tests also check **who can call each endpoint** (401 / 403) and the JSON returned.

| Class | Tests | What is covered |
| --- | --- | --- |
| `BookingControllerTest` | 11 | `POST /bookings` (201, 400 for missing notes or invalid fields, 409 duplicate, 401 without login), `GET /bookings/me`, `DELETE /bookings/{id}` (200, 404, 409, 401) |
| `ClassControllerTest` | 6 | Public `GET /sessions`, `GET /sessions/{id}` only for signed-in users, 404 for unknown session, 401 for protected endpoints |
| `ReservationControllerTest` | 4 | Reservation validation endpoint: valid data, missing Kombucha/Tea notes (400 with message), invalid contact data, 401 without login |
| `AdminControllerTest` | 3 | `GET /admin/dashboard`: 200 for `ROLE_ADMIN`, **403 for `ROLE_USER`**, 401 without login |

## Integration tests

Integration tests start the Spring context with a real H2 database and send real HTTP requests through MockMvc, including real login and real JWT tokens.

| Class | Tests | What is tested end to end |
| --- | --- | --- |
| `AuthIntegrationTest` | 11 | **Authentication and JWT:** login and `/auth/me` with a signed token, same error for wrong password and unknown email, invalid input (400), missing / malformed / expired / wrong-issuer tokens are rejected, tampered signature is rejected, deleted user cannot load the profile, email is case-insensitive, public calendar and CORS preflight stay accessible, registration stores a **BCrypt-hashed** password, duplicate email (409), invalid registration is not saved |
| `BookingIntegrationTest` | 8 | **Bookings with the database:** booking is saved and linked to the signed-in user, the same class cannot be booked twice, `GET /bookings/me` returns only the user's own bookings, cancelling keeps the booking with status `CANCELLED`, another user's booking cannot be cancelled (404), notes optional for Yoga, mandatory for Kombucha/Tea, unknown session (404) |
| `AdminIntegrationTest` | 4 | **Roles:** the demo admin is created with `ADMIN` role, admin login puts `ADMIN` in the JWT `roles` claim and opens the admin dashboard, a `USER` token gets **403** on admin endpoints, admin endpoints require login (401) |
| `ClassRepositoryTest` (`@DataJpaTest`) | 3 | **JPA queries:** only upcoming classes are returned, sorted by start date, with category, guide and hosts loaded; empty list when all classes are in the past |
| `LessonsOfWellbeingApplicationTests` | 1 | The full application context starts correctly |

### Test results

<!-- Screenshot: output of `mvnw test` (Tests run: 80, Failures: 0, Errors: 0) -->

> 📸 _Screenshot to be added._

## Coverage

Coverage is measured with **JaCoCo** (`jacoco-maven-plugin` 0.8.14).

| Metric | Coverage |
| --- | --- |
| Lines | **79.2%** (366 / 462) |
| Instructions | 76.4% (1763 / 2308) |
| Methods | 81.6% (115 / 141) |
| Branches | 62.9% (44 / 70) |

### Coverage report

<!-- Screenshot: target/site/jacoco/index.html -->

> 📸 _Screenshot to be added._

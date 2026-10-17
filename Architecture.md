
The backend is a **Spring Boot REST API** built as a **monolithic application with a layered architecture**. Code is grouped into feature packages, with controllers handling HTTP requests, services implementing business rules, and repositories accessing the database through **Spring Data JPA**.

**DTOs** separate API data from persistence entities. **Spring Security** manages JWT authentication and role-based access, while a global exception handler provides consistent error responses. The frontend communicates with the API through `/api/v1`.

#### Project Structure

The main application code is organized as follows:

```
src/main/
├── java/dev/ioana/lessons_of_wellbeing/
│   ├── admin/          # Administration endpoints, services, and DTOs
│   ├── auth/           # Login, registration, current user, and demo accounts
│   ├── booking/        # Booking creation, listing, cancellation, and persistence
│   ├── category/       # Category entity and repository
│   ├── classes/        # Session endpoints, business logic, DTOs, and mapping
│   ├── contracts/      # Service interfaces
│   ├── enums/          # Roles, categories, levels, and reservation statuses
│   ├── exceptions/     # Global exception handling and API error format
│   ├── guide/          # Guide entity and repository
│   ├── host/           # Host entity and repository
│   ├── reservation/    # Reservation validation, endpoints, and DTOs
│   ├── security/       # JWT, password encoding, CORS, and access rules
│   ├── user/           # User entity, repository, and response DTO
│   └── LessonsOfWellbeingApplication.java
└── resources/
    ├── application.properties         # Shared application configuration
    ├── application-h2.properties      # H2 profile configuration
    └── application-mysql.properties   # MySQL profile configuration
```
# Auth Service

Authentication and user-management microservice for the **Design and Implementation of a Web-Based Academic Digital Repository and Collaboration System**.

This service is responsible for user registration, authentication, JWT lifecycle management, account verification, password recovery, user profiles, administrative user management, account-status controls, audit-related persistence, and authentication events used by the wider microservice system.

The service is implemented as a Spring Boot application and registers with Eureka as `AUTH-SERVICE`. It is designed to be called directly during development or through the project API Gateway.

> **Current scope:** This repository does **not** currently include Docker, Docker Compose, Kubernetes manifests, Helm charts, or container deployment configuration. Containerization and orchestration can be added in a future phase.

## Related repositories

- [API Gateway](https://github.com/Gideon0123/final-year-project-api-gateway) — the system entry point that routes `/auth/**`, `/users/**`, and `/admin/users/**` requests to this service through the `AUTH-SERVICE` Eureka service ID.

The authentication service also expects the wider platform infrastructure represented by its configuration:

- A Spring Cloud Config Server at `http://localhost:8888` when external configuration is used.
- A Eureka discovery server at `http://localhost:8761/eureka`.
- MySQL for relational persistence.
- Redis for caching, rate limiting, and Redis-backed authentication support.
- RabbitMQ for authentication-related domain events.

The Config Server import is optional in the committed properties file, but the service may still require externally supplied values such as database, Redis, RabbitMQ, mail, and JWT settings in order to run successfully in a complete environment.

## What this service provides

### Authentication and account lifecycle

The service includes the following authentication capabilities:

- User registration.
- Login using the configured authentication provider.
- JWT access-token and refresh-token generation.
- Refresh-token rotation through the refresh-token endpoint.
- Logout from the current session.
- Logout from all devices by invalidating the user’s stored refresh tokens.
- JWT token extraction and blacklist support.
- Password change for authenticated users.
- Forgot-password workflow.
- Password-reset workflow.
- Email verification.
- Resending verification credentials.
- Retrieval of the currently authenticated user.
- Role updates restricted to administrators.

### User management

The service manages user records containing identity, contact, academic, authentication, and account-state information. The `User` entity includes fields for:

- User ID.
- First name and last name.
- Username.
- Email address.
- Password.
- Phone number.
- Department.
- Faculty.
- Institution.
- Profile image URL.
- Role.
- Account status.
- Email-verification state.
- Enabled state.
- Account-lock state.
- Failed-login-attempt count.
- Lock time.
- Registration time.
- Last-login time.
- Suspension expiry.
- Deletion time.

Email, username, and phone number are represented as unique user attributes at the persistence layer.

### Administrative controls

Administrators can:

- Fetch an individual user.
- Enable a user account.
- Disable a user account.
- Lock a user account.
- Unlock a user account.
- Suspend a user for a specified number of days.
- Search users with multiple optional filters.
- Update a user’s role.
- Retrieve paginated user lists.

### Internal user information

The service exposes internal user-information endpoints intended for communication between platform services. These provide:

- User profiles.
- Lightweight user summaries.
- Reviewer summaries.
- Internal user searching with pagination and filters.

These endpoints are separate from the public authentication flow and are used by other services that need user information while the system is split into microservices.

## Technology stack

- **Language:** Java 21
- **Runtime/framework:** Spring Boot `4.0.6`
- **Cloud framework:** Spring Cloud `2025.1.1`
- **Build tool:** Maven with Maven Wrapper
- **Web:** Spring MVC / Spring Web
- **Security:** Spring Security with method-level authorization
- **Persistence:** Spring Data JPA and MySQL Connector/J
- **Authentication tokens:** JJWT `0.12.5`
- **Caching and distributed support:** Spring Cache and Spring Data Redis
- **Messaging:** Spring AMQP / RabbitMQ
- **Validation:** Jakarta Bean Validation through Spring Boot validation support
- **Email support:** Spring Boot Mail
- **Monitoring dependency:** Spring Boot Actuator
- **Boilerplate reduction:** Lombok
- **Rate limiting:** Bucket4j dependency and Redis-backed rate-limit service/filter support

## Application configuration

The committed `src/main/resources/application.properties` contains the following service-discovery settings:

```properties
spring.application.name=AUTH-SERVICE
server.port=8081
logging.level.org.springframework.security=TRACE
spring.config.import=optional:configserver:http://localhost:8888
eureka.client.service-url.defaultZone=http://localhost:8761/eureka
eureka.instance.prefer-ip-address=true
```

### Default service identity

- **Application name:** `AUTH-SERVICE`
- **Default port:** `8081`
- **Config Server:** `http://localhost:8888`
- **Eureka Server:** `http://localhost:8761/eureka`
- **Eureka instance preference:** IP address registration is enabled.

### Configuration supplied outside this repository

The repository contains a `JwtProperties` configuration class with the `jwt` prefix. JWT configuration includes:

- `jwt.secret`
- `jwt.access.expiration`
- `jwt.refresh.expiration`

The database, Redis, RabbitMQ, mail, and JWT values are not fully defined in the committed `application.properties` file. They should be supplied through the Config Server or another environment-specific Spring configuration source.

The application currently logs Spring Security at `TRACE` level, which is useful while diagnosing authentication but can be very verbose and should be reviewed for production use.

## HTTP API

Unless otherwise stated, successful controller responses use the project’s `ApiResponse` wrapper. Responses generally contain fields such as:

- `success`
- `message`
- `status`
- `data`
- `errors`
- `path`
- `traceId`
- `timestamp`

Error responses are handled through the global exception handler and custom Spring Security entry-point/access-denied handlers.

### Authentication routes

Base path: `/auth`

| Method | Route | Authentication | Purpose |
|---|---|---|---|
| `POST` | `/auth/register` | Public | Registers a new user and returns the registration result/token data produced by the authentication service. |
| `POST` | `/auth/login` | Public | Authenticates a user and returns login information. Access and refresh tokens are also written as HTTP-only cookies. |
| `POST` | `/auth/refresh-token` | Public | Reads the `refreshToken` cookie, validates the refresh request, and issues new access and refresh tokens. |
| `POST` | `/auth/logout` | Authenticated flow | Logs out the current session, processes token invalidation/blacklisting, and clears authentication cookies. |
| `POST` | `/auth/logout-all` | Authenticated | Invalidates the user’s sessions/tokens across devices and clears authentication cookies. |
| `POST` | `/auth/change-password` | Authenticated | Changes the password of the current authenticated user. |
| `GET` | `/auth/me` | Authenticated | Returns the profile of the currently authenticated user. |
| `GET` | `/auth/verify-email?token={token}` | Public | Verifies a user’s email using the supplied verification token. |
| `POST` | `/auth/resend-verification` | Public | Starts the email-verification resend flow. |
| `POST` | `/auth/forgot-password` | Public | Starts the password-reset flow. |
| `POST` | `/auth/reset-password` | Public | Resets a password using the supplied reset request. |
| `PATCH` | `/auth/users/{id}/role` | Administrator | Updates a user role. Requires `ADMIN`. |

### User routes

Base path: `/users`

| Method | Route | Authentication | Purpose |
|---|---|---|---|
| `GET` | `/users` | Administrator | Returns a paginated list of users. Defaults to page `1`, size `5`, sorted by `id`. |
| `GET` | `/users/{id}` | Authenticated | Retrieves a user profile by ID. |
| `PUT` | `/users/{id}` | Authenticated flow | Updates a user using the validated update request. |
| `DELETE` | `/users/{id}` | Authenticated flow | Deletes a user through the user service. |
| `GET` | `/users/internal/{id}` | Public in local security configuration | Returns a lightweight user summary for internal service use. |
| `GET` | `/users/internals/{id}` | Public in local security configuration | Returns a user profile for internal service use. |
| `GET` | `/users/internal/reviewers/{id}` | Public in local security configuration | Returns reviewer-oriented summary information. |
| `GET` | `/users/internal/search` | Authenticated flow | Performs internal user searching with optional filters, pagination, and sorting. |

The internal search supports optional filters including:

- `keyword`
- `id`
- `firstName`
- `lastName`
- `username`
- `email`
- `phoneNo`
- `role`
- `status`
- `emailVerified`
- `accountNonLocked`
- `createdAfter`
- `createdBefore`
- `page`
- `size`
- `sortBy`

Date filters use ISO date-time values.

### Administrator routes

Base path: `/admin/users`

All routes in this controller require the `ADMIN` role.

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/admin/users/{id}` | Fetches a complete user profile. |
| `PATCH` | `/admin/users/{id}/enable` | Enables a user account. |
| `PATCH` | `/admin/users/{id}/disable` | Disables a user account. |
| `PATCH` | `/admin/users/{id}/lock` | Locks a user account. |
| `PATCH` | `/admin/users/{id}/unlock` | Unlocks a user account. |
| `PATCH` | `/admin/users/{id}/suspend` | Suspends a user for the number of days supplied in the request body. |
| `GET` | `/admin/users/search` | Searches users using optional identity, role, status, verification, lock, and creation-date filters. |

Administrator search supports the same filter family as internal search and defaults to page `1`, size `10`, sorted by `id`.

## Authentication model

### Stateless Spring Security

`SecurityConfig` configures the service as a stateless Spring Security application:

- CSRF is disabled.
- Sessions use `SessionCreationPolicy.STATELESS`.
- Authentication is provided through a DAO authentication provider.
- Passwords are handled through the configured `PasswordEncoder`.
- JWT authentication runs before the username/password authentication filter.
- Rate limiting runs after the JWT authentication filter.
- Method security is enabled for annotations such as `@PreAuthorize`.

The following routes are explicitly permitted without authentication:

- Registration and login routes.
- Refresh-token route.
- Email verification and resend-verification routes.
- Forgot-password and reset-password routes.
- Actuator routes.
- Internal user profile routes under `/users/internal/**` and `/users/internals/**`.

All other routes require authentication unless access is further restricted by method-level authorization.

### JWT and cookies

The service uses JJWT for JWT creation and validation. `JwtProperties` defines separate access-token and refresh-token expiration settings.

The `CookieUtil` class manages two HTTP cookies:

- `accessToken`
  - HTTP-only.
  - Path `/`.
  - Maximum age of 15 minutes in the current implementation.
- `refreshToken`
  - HTTP-only.
  - Path `/auth/refresh-token`.
  - Maximum age of 7 days in the current implementation.

The current cookie configuration uses `secure(false)`, with a code comment indicating that `secure` should be enabled for HTTPS production deployments. Cookies use `SameSite=Lax`.

Logout clears both cookies. The logout implementation also supports blacklisting the bearer token found in the `Authorization` header.

### Roles

The service defines the following roles:

- `STUDENT`
- `RESEARCHER`
- `REVIEWER`
- `LECTURER`
- `ADMIN`

New users default to the `STUDENT` role in the `User` entity unless the registration/service flow assigns another valid role. Administrative operations such as user-state changes, administrator searching, and role updates require `ADMIN`.

### Account states

The service models account state through fields and the `AccountStatus` enum. The user entity tracks whether an account is enabled, email verified, non-locked, suspended, or deleted, together with failed-login and time-related fields used by the authentication and cleanup logic.

The repository includes dedicated exception types for conditions such as:

- Disabled accounts.
- Locked accounts.
- Suspended accounts.
- Deleted accounts.
- Unverified emails.
- Invalid credentials.
- Invalid or expired tokens.
- Duplicate email, username, or phone number.
- Unauthorized and forbidden requests.
- Rate-limit violations.
- Missing users/resources.

## Persistence model

The application uses Spring Data JPA and MySQL Connector/J. The persistence layer includes repositories and entities for:

- `User`
- `RefreshToken`
- `EmailVerificationToken`
- `PasswordResetToken`
- `AuditLog`
- `LoginAudit`

`UserRepository` is supported by specification classes for dynamic filtering and searching. This allows administrator and internal-service searches to combine optional criteria such as names, contact fields, roles, account states, verification state, lock state, and creation-date ranges.

The user entity has a one-to-many relationship with refresh tokens, using cascading and orphan removal.

### JPA auditing

`JpaAuditConfig` enables JPA auditing. The current authenticated principal is used as the auditor where available; unauthenticated/system activity is attributed to `SYSTEM`.

## Redis support

Redis is used through Spring Data Redis and Spring Cache.

Implemented Redis-related components include:

- A Redis cache manager.
- A configured `RedisTemplate<String, Object>`.
- JSON serialization for Redis values.
- Java time support in the Redis serializer.
- Cache-key helpers for users.
- A Redis-backed rate-limit service.
- Authentication/token-related Redis service support.

The `RateLimitService` increments keys using the `rate_limit:` prefix, applies an expiry to a new counter, calculates remaining requests, and returns a `RateLimitResponseDTO`.

The service also contains a rate-limiting servlet filter that participates in the Spring Security filter chain.

## RabbitMQ events

The service configures a topic exchange, durable queues, bindings, a Jackson JSON message converter, and a `RabbitTemplate`.

The configured event categories include:

- User registered.
- User verified.
- User deleted.
- Verification requested.
- Password reset requested.

Event DTOs are located under `dto/events`, and `AuthEventPublisher` publishes authentication-related events using the RabbitMQ constants defined by the project.

The messaging layer allows other services, such as notification-related components, to react to authentication events without coupling directly to the authentication service’s internal database operations.

## Scheduled maintenance

The repository includes scheduled cleanup components for authentication data and user states:

- `PasswordResetTokenCleanupScheduler`
- `VerificationTokenCleanupScheduler`
- `TokenCleanupScheduler`
- `SuspendedUserCleanupScheduler`
- `UserStatusScheduler`

These schedulers support removal or transition of expired authentication records and time-based account states. Their exact execution intervals and supporting properties should be reviewed in the implementation/configuration used by the running environment.

## Response and error handling

The service standardizes controller responses through `ApiResponse` and generates a UUID trace ID with `TraceIdUtil` for most controller responses.

Error handling is implemented through:

- `GlobalExceptionHandler` for application/domain exceptions.
- `AuthEntryPoint` for unauthenticated requests.
- `AccessDeniedHandlerImpl` for authenticated users without sufficient permissions.
- `SecurityResponseUtil` for security-related response writing.
- Dedicated exception classes for authentication, account, validation, resource, token, and rate-limit failures.

This gives callers a consistent JSON response shape for both successful and unsuccessful requests.

## Project structure

```text
.
├── .mvn/
│   └── wrapper/                         Maven Wrapper configuration
├── pom.xml                              Maven dependencies and build configuration
├── mvnw                                  Maven Wrapper for Linux/macOS
├── mvnw.cmd                              Maven Wrapper for Windows
├── src/
│   ├── main/
│   │   ├── java/com/example/auth_service/
│   │   │   ├── AuthServiceApplication.java
│   │   │   ├── config/                  Spring, security, JWT, Redis, RabbitMQ, cache, and audit config
│   │   │   ├── controller/              Authentication and user-management HTTP controllers
│   │   │   ├── dto/                     Request, response, authentication, and event DTOs
│   │   │   ├── entity/                  JPA entities
│   │   │   ├── enums/                   Roles and account statuses
│   │   │   ├── exception/                Domain exceptions and global exception handling
│   │   │   ├── filter/                   JWT and rate-limiting filters
│   │   │   ├── mapper/                   Entity/DTO mapping components
│   │   │   ├── payload/                  Shared paginated response payloads
│   │   │   ├── publisher/                Authentication event publisher
│   │   │   ├── repository/               JPA repositories and dynamic specifications
│   │   │   ├── security/                 Principal and security response handlers
│   │   │   ├── service/                  Authentication, JWT, user, audit, Redis, and rate-limit services
│   │   │   └── util/                     Cookies, schedulers, trace IDs, cache keys, and helpers
│   │   └── resources/
│   │       └── application.properties   Local service/discovery configuration
│   └── test/
│       └── java/com/example/auth_service/
│           └── AuthServiceApplicationTests.java
└── README.md
```

## Request flow

A typical authenticated request follows this flow:

1. A client sends a request directly to this service or through the API Gateway.
2. The API Gateway can route authentication and user paths to the Eureka service ID `AUTH-SERVICE`.
3. Spring Security receives the request using a stateless security filter chain.
4. `JwtAuthenticationFilter` extracts and validates the JWT.
5. The user is loaded through `CustomUserDetailsService` and `UserRepository` when required.
6. The rate-limiting filter/service evaluates request usage through Redis.
7. Controller-level and method-level authorization rules are applied.
8. The controller delegates business operations to `AuthenticationService` or `UserService`.
9. Persistence operations use Spring Data JPA repositories.
10. Authentication lifecycle events can be published through RabbitMQ.
11. The controller returns a standardized `ApiResponse`, normally including a generated trace ID.

## Running locally

### Prerequisites

For the application to build and for the complete service to operate, install or provide:

- Java 21.
- A compatible Maven environment, or use the included Maven Wrapper.
- A MySQL database and connection configuration.
- Redis.
- RabbitMQ for event publishing and queue infrastructure.
- Eureka Server at `http://localhost:8761/eureka`, unless discovery configuration is changed.
- Optional Config Server at `http://localhost:8888`.
- JWT secret and access/refresh expiration configuration.
- Any required mail configuration for verification and password-reset workflows.

### Start the application

From the repository root:

#### macOS/Linux

```bash
./mvnw spring-boot:run
```

#### Windows PowerShell

```powershell
.\mvnw.cmd spring-boot:run
```

The service is configured to start on port `8081` unless overridden by external configuration.

### Build the project

```bash
./mvnw clean package
```

On Windows:

```powershell
.\mvnw.cmd clean package
```

### Run tests

```bash
./mvnw test
```

On Windows:

```powershell
.\mvnw.cmd test
```

## Testing status

The repository currently contains a Spring Boot context-load test:

```text
src/test/java/com/example/auth_service/AuthServiceApplicationTests.java
```

The test verifies that the Spring application context can load. The repository does not currently contain a comprehensive controller, service, repository, security, messaging, or end-to-end test suite.

## API Gateway integration

The related [API Gateway](https://github.com/Gideon0123/final-year-project-api-gateway) uses Eureka-based load-balanced routing. Its authentication route forwards these path groups to `AUTH-SERVICE`:

- `/auth/**`
- `/users/**`
- `/admin/users/**`

When the gateway and this service are both registered with Eureka, clients can use the gateway as the public entry point while this service remains responsible for authentication and user-management behavior.

The API Gateway is a separate application. Gateway concerns such as global routing, gateway-level JWT validation, Redis request limiting, circuit breakers, retries, correlation IDs, and downstream fallbacks are implemented in that repository rather than in this service.

## Current limitations and future work

The following items are intentionally not described as implemented features because they are not present in this repository:

- Docker containerization.
- Docker Compose configuration.
- Kubernetes manifests.
- Helm charts.
- Container deployment instructions.
- A production deployment pipeline.
- A comprehensive automated API/integration test suite.

These can be addressed in future development phases as the broader Academic Digital Repository and Collaboration System is expanded.

## Repository information

- **Repository:** [final-year-project-auth-microservice](https://github.com/Gideon0123/final-year-project-auth-microservice)
- **Service name:** `AUTH-SERVICE`
- **Default port:** `8081`
- **Primary language:** Java
- **Build system:** Maven
- **Default branch:** `main`

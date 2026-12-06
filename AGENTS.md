# Kanby — Agent Instructions

Backend for Kanby: a Spring Boot 4 / Kotlin modular monolith serving mobile and web clients over a versioned REST API described by an OpenAPI contract.

`CLAUDE.md` is a symlink to this file. Edit `AGENTS.md` only.

The `spring-*` skills in `.claude/skills/` hold the detailed conventions. This file holds the project-level architecture, the decisions that are already made, and every place where Kanby deviates from the skills. **When this file and a skill disagree, this file wins.**

---

## 1. Working Rules: Decisions Belong to the User

- **Never make a product decision the user hasn't made.** That covers features, endpoints, request and response fields, business rules, validation limits, TTLs, rate-limit numbers, client-visible error behavior, user-facing names and texts, and which module a new capability belongs to. If something isn't specified here, in the code, or by the user in the current session, ask.
- **Never fill a gap with an assumption.** If a requirement is ambiguous, stop and ask one precise question. Don't implement a guess and mention it afterwards.
- **Disagree openly, but never decide.** If an alternative to something the user decided looks better, propose it: what you would change, why, and the trade-offs. Then wait for the user's decision. Until they choose, keep building their version or pause. Never implement your alternative in the meantime.
- **You may decide** purely technical details that the skills and this file fully determine: class names that follow the naming tables, package placement, test structure, internal helpers.
- **Raise conflicts.** If the code contradicts this file or a skill, point it out and ask which side is right. Don't silently "fix" either side.
- **Open decisions** (§9) are not yours to settle. When work reaches one, ask.
- When the user makes a new project-wide decision, propose adding it to this file.
- Two choices exist **to limit complexity at the current size**, not because the alternatives are wrong: tokens are issued locally instead of by an external identity provider, and events stay in-process instead of going through a message broker. Don't reintroduce those alternatives unprompted. If requirements or scale change, say so and propose a re-evaluation.

---

## 2. Tech Stack

| Concern | Choice |
|---|---|
| Language / runtime | Kotlin 2.4, JDK 25 toolchain, Gradle 9 (Kotlin DSL, version catalog, convention plugins) |
| Framework | Spring Boot 4.x, Spring MVC (blocking) on virtual threads. No WebFlux, no coroutines in request handling. |
| JSON | Jackson 3 (`tools.jackson.*`) |
| Database | Supabase-hosted Postgres 17, used **only as a Postgres database** |
| Persistence | JPA/Hibernate + Spring Data JPA + Flyway (§5) |
| Auth | Own auth with Spring Security. The app **issues (`JwtEncoder`) and validates (`JwtDecoder`, OAuth2 resource server) its HMAC-signed JWT access tokens locally**. Refresh tokens are opaque, stored hashed, and rotated. No external identity provider: no Auth0, no Keycloak, no **Supabase Auth**. (§6) |
| Rate limiting | bucket4j, in-memory, **keyed by email** (§6) |
| Events | Spring `ApplicationEventPublisher` (in-process) + Spring Modulith event publication registry (JPA). No message broker. (§3.6) |
| API contract | REST under `/api/v1`, OpenAPI 3, code-first with springdoc (§7) |
| Tests | JUnit 5, AssertK, hand-written fakes, Testcontainers Postgres, WireMock, Awaitility, Konsist (§8) |

No other Supabase feature is in use: no Storage, Realtime, Data API/PostgREST, Edge Functions, or Auth. That changes only if the user decides otherwise.

---

## 3. Architecture

### 3.1 Module Layout

```
kanby/
├── app/                  ← @SpringBootApplication, application*.yml, SecurityFilterChain,
│                           cross-cutting config (Clock, async, scheduling, OpenAPI),
│                           E2E tests, OpenAPI contract test, Konsist architecture tests
├── common/               ← Shared kernel: ID typealiases, cross-module events, base exceptions,
│                           ProblemDetail helpers, requestUserId, JwtDecoder; test fixtures
├── <feature>/            ← One Gradle module per business capability (repeat per feature)
├── build-logic/          ← Convention plugins: kanby.kotlin.jvm, kanby.spring.module,
│                           kanby.spring.jpa, kanby.spring.application
├── gradle/libs.versions.toml
└── openapi/openapi.yaml  ← Committed, generated API contract
```

- Business modules depend **only on `:common`**, never on each other. `:app` depends on every module.
- At runtime, modules talk to each other only through events declared in `common.domain.event.<publisher>` (§3.6).
- Each module owns one Postgres schema, `<feature>_service`, and its own Flyway migrations.
- The skills call the module that owns users and authentication `:user`. Confirm the name with the user when you create it.

### 3.2 Package Template (Every Business Module)

Root package: `com.zwonne.rk.kanby.<feature>`

```
com.zwonne.rk.kanby.<feature>
├── api
│   ├── controller/       <Resource>Controller
│   ├── dto/              <Action><Resource>Request, <Resource>Dto, <Name>Dto enums
│   ├── mapper/           <Resource>DtoMappers.kt  (fun X.toXDto())
│   ├── exception/        <Feature>ExceptionHandler  (@RestControllerAdvice)
│   ├── validation/       Custom constraint annotations
│   └── event/            Listeners for OTHER modules' events (<Publisher>EventListener)
├── service/              <Concept>Service — business rules, @Transactional, publishes events
├── domain
│   ├── model/            Immutable data classes; no Spring, no persistence imports
│   ├── repository/       <Model>Repository interfaces (and other outbound ports)
│   ├── exception/        <Thing><Problem>Exception
│   └── event/            Module-internal events (<Thing><PastTenseVerb>Event)
└── infra
    ├── database/
    │   ├── entity/       <Model>Entity  (JPA, plain class, internal)
    │   ├── repository/   SpringData<Model>Repository (internal) + Jpa<Model>Repository (adapter)
    │   └── mapper/       <Model>EntityMappers.kt
    ├── http/<provider>/  @HttpExchange clients, provider DTOs, adapters
    └── config/           <Concern>Config, <Concern>Properties

<feature>/src/main/resources/db/migration/<feature>/V<yyyy_MM_dd_HHmm>__<description>.sql
```

`:common` uses the same layer names under `com.zwonne.rk.kanby.common`: `api/`, `domain/type`, `domain/event`, `domain/exception`, `infra/`.

### 3.3 Layer Rules

| Layer | May depend on | Never contains |
|---|---|---|
| `domain` | Kotlin, `java.*`, `common.domain` | Spring, `jakarta.persistence`, or HTTP types |
| `service` | `domain` | `infra` classes, DTOs, HTTP types |
| `infra` | `domain` | Business rules |
| `api` | `service`, `domain` | Repositories, `@Transactional`, business rules |

Konsist architecture tests in `:app` enforce these rules: layer dependencies, no Spring or persistence imports in `domain`, no HTTP types outside `api`, entities only in `infra`, no repositories injected into controllers, and the naming suffixes. The tests run as part of `./gradlew build`. **Never weaken or delete an architecture rule to make a build pass.** If a rule seems wrong, ask.

### 3.4 Request Flow

```
Client (mobile / web)
  │  HTTPS, Authorization: Bearer <access JWT>
  ▼
SecurityFilterChain (:app) ── public auth routes ──► per-email rate limit (§6)
  ▼
<Resource>Controller (api) ── validates the request DTO, reads requestUserId
  ▼
<Concept>Service (service) ── @Transactional, authorization, business rules, publishes events
  ▼
<Model>Repository (domain interface)
  ▲ implemented by
Jpa<Model>Repository (infra) ──► Spring Data JPA / Hibernate ──► Supabase Postgres (<feature>_service)

Cross-module:
  service publishes common.domain.event.<Publisher>Event inside its transaction
    → Spring Modulith registry stores the publication in that same transaction
    → after commit: consumer's api/event listener (@ApplicationModuleListener)
    → consumer's own service
```

### 3.5 Where Does It Go?

| You're adding… | Put it in |
|---|---|
| Endpoint | `<feature>/api/controller`, DTOs in `api/dto`, mapper in `api/mapper` |
| Business rule / use case | `<feature>/service` |
| Table / column / index | Flyway migration in `<feature>/src/main/resources/db/migration/<feature>`, plus entity and adapter in `infra/database` |
| Error a client must handle | Exception in `domain/exception`, mapped with a stable `code` in `api/exception/<Feature>ExceptionHandler` |
| Reaction to another module | Event in `common.domain.event.<publisher>`, `@ApplicationModuleListener` in the consumer's `api/event` |
| Third-party API call | Port interface in `domain`, `@HttpExchange` client and adapter in `infra/http/<provider>` |
| Config value | `<Concern>Properties` (prefix `kanby.<feature>.<concern>`), values in `app/src/main/resources/application*.yml` |
| Public route / security rule | `SecurityConfig` in `:app` |
| Shared ID type, base exception, cross-module event | `:common` |
| Fake used by several modules | `common/src/testFixtures` |
| Architecture rule | Konsist test in `app/src/test/.../architecture` |

### 3.6 Cross-Module Events (Deviation from `spring-service-layer`)

- Events are in-process Spring application events, published with `ApplicationEventPublisher`. **There is no message broker** (no RabbitMQ, no Kafka).
- The **Spring Modulith event publication registry** (the JPA variant, in a version compatible with Boot 4) records each publication for a transactional listener inside the publisher's transaction. It marks the publication completed once the listener succeeds, and republishes outstanding publications on restart (`spring.modulith.events.republish-outstanding-events-on-restart: true`).
- Cross-module listeners use `@ApplicationModuleListener`, which bundles async execution, a new transaction, and after-commit delivery. It **replaces** the skill's `@Async @TransactionalEventListener`. Module-internal after-commit side effects may keep using a plain `@TransactionalEventListener`.
- Delivery is **at-least-once**, so every listener must be idempotent.
- The registry's table is created by a **Flyway migration**, because `ddl-auto` is `validate`.
- Only the events part of Spring Modulith is used. Kanby's modules are Gradle modules, not Modulith's package-based application modules.

---

## 4. Supabase and the Supabase MCP

- Dev project ref: `nueqfcudhostgpumfxaa` (Postgres 17). The MCP server is configured in `.mcp.json`.
- Connection values (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, …) come from environment variables. Locally they come from `.env`, which `application.yaml` imports. **Never read, print, log, or commit `.env` or any secret.**
- Connect directly or through the session-mode pooler. The transaction-mode pooler (port 6543) doesn't support the prepared statements the JDBC driver uses.
- App tables live only in the `<feature>_service` schemas. Never create tables in `public`. Never read or write Supabase's own `auth`, `storage`, or `realtime` schemas.

**Use the Supabase MCP freely on the dev database** to:

- query data (`execute_sql` with `SELECT`, `list_tables`) to inspect state or debug;
- seed or reset sample data with plain SQL that matches the current migrations;
- inspect config, extensions, logs, and advisors (`list_extensions`, `get_logs`, `get_advisors`), and search the Supabase docs (`search_docs`).

**Don't use it to:**

- **change the schema.** Tables, columns, indexes, and constraints change only through Flyway migrations in the repo. Never call `apply_migration` or run DDL through the MCP, because it would drift the dev DB away from the migrations.
- **run tests.** Tests never touch Supabase (§8).

Ask before you create, merge, reset, or delete Supabase branches, and before you delete data you didn't seed yourself.

---

## 5. Persistence: JPA/Hibernate + Flyway

Follow `spring-persistence-jpa`. The essentials:

- Entities are plain classes (never `data class`), `internal`, and never leave `infra`. `Jpa<Model>Repository` adapters implement the domain repository interfaces and map entities to domain models.
- Flyway owns the schema. Set `spring.jpa.hibernate.ddl-auto: validate` in every environment, including tests. Each module gets one schema. Migrations use timestamp versions and are never edited once merged. Every change must be backward compatible, and indexes are declared in SQL.
- IDs are UUIDs assigned by the app (no `@GeneratedValue`). Every aggregate root has `@Version`. Every `Instant` is stored as `TIMESTAMPTZ`. Enums use `EnumType.STRING`. `open-in-view` is `false`.
- Every association is `LAZY`, never `EAGER`. Queries `JOIN FETCH` exactly what their mapper reads. Never call a repository inside a loop. Paginate with keysets, not offsets.
- Another module's data is referenced by a plain ID column, never by an association. No foreign keys cross schemas.

---

## 6. Authentication and Rate Limiting

- Follow `spring-security` for JWT access tokens, rotating hashed refresh tokens, password hashing, the filter chain in `:app`, and `requestUserId`. Tokens are issued and validated locally (§2).
- **Rate limiting deviates from the skill. There are no IP-based limits.** Public auth endpoints that take an email (register, login, forgot password, resend verification) are limited **per email** with bucket4j:
  - Buckets live in memory (`bucket4j-core`), in a bounded Caffeine cache keyed by the **trimmed, lowercased** email.
  - Services call a domain port (for example `AuthRateLimiter`). The bucket4j implementation lives in `infra`, so services stay unit-testable with a fake.
  - Exceeding a limit throws a domain exception that maps to `429` with code `RATE_LIMIT_EXCEEDED` and a `Retry-After` header.
  - Capacities and refill periods come from a `<Concern>Properties` class. **The numbers themselves are the user's decision.**
  - In-memory buckets are only correct on a single instance. If Kanby is ever deployed with more than one instance, raise this with the user.

---

## 7. API Contract: OpenAPI, Code-First, Type-Safe

**Versioning:** every route lives under `/api/v1/...`, for example `/api/v1/auth/**` in `SecurityConfig`. This deviates from the skills' `/api/...`. A breaking change ships as a new version next to the old one, and only with the user's approval. The old version stays until the user retires it.

**Source of truth:** controllers and DTOs. springdoc generates the spec, and the spec is committed as `openapi/openapi.yaml`. A test in `:app` fails when the generated spec differs from the committed file. Regenerate the file deliberately and review its diff as a contract change.

Mobile clients generate strictly typed code from this spec. Web clients rely on it too. So:

- **Nullability is the contract.** A non-null Kotlin property must appear as `required` in the spec, and a nullable one as optional. Verify this in the generated spec.
- No `Any`, `Map<String, Any>`, `JsonNode`, or other untyped payloads. Every request and response body is a named DTO.
- Enums are dedicated `<Name>Dto` enums, so they show up as schema enums.
- Polymorphic payloads are sealed DTO hierarchies with an explicit discriminator (`@JsonTypeInfo` plus `@Schema(oneOf = …, discriminatorProperty = …)`), so client generators produce sealed types.
- IDs are `format: uuid`. Timestamps are `format: date-time` (ISO-8601, UTC).
- Every endpoint has a unique, stable `operationId` and documents its error responses: the ProblemDetail schema and the `code` values it can return.
- Errors follow `spring-api-layer`: RFC 9457 ProblemDetail with a stable `SCREAMING_SNAKE_CASE` `code`.
- **Breaking changes need the user's approval.** These include removing or renaming a field, changing a type, making an optional request field required, removing an endpoint or an enum constant, and adding an enum constant to a response.

---

## 8. Testing

All levels are required, following `spring-unit-testing` and `spring-integration-testing`:

| Level | What | Database |
|---|---|---|
| Unit | Services, domain models, mappers, validators. Hand-written fakes and `MutableClock`; no Spring context, no I/O. | none |
| Integration | `@DataJpaTest` adapters, module `@SpringBootTest` (transactions, events), WireMock HTTP clients | Testcontainers Postgres |
| E2E | Whole app in `:app` on a random port with `RestTestClient`, using real tokens from the real auth flow | Testcontainers Postgres |
| Architecture | Konsist rules across all modules (§3.3) | none |

- **Tests never use the Supabase instance.** Any test that needs a database uses a Testcontainers `postgres:17-alpine` container with the real Flyway migrations.
- Assertions use AssertK only. No Mockito, MockK, AssertJ, or `kotlin.test`.
- Testcontainers needs a running Docker-compatible runtime.
- Commands: `./gradlew :<module>:test` for one module, `./gradlew :app:test` for E2E, `./gradlew build` for everything.

---

## 9. Open Decisions (Ask the User Before Implementing)

- How web clients carry tokens: bearer tokens in headers and bodies like mobile, or the refresh token in an HttpOnly cookie for web, which would need CSRF protection on refresh.
- Rate limiting for refresh and logout, which carry no email.
- Rate-limit capacities and refill periods.
- Access and refresh token TTLs (the skill's defaults are not confirmed).
- Whether email verification and password reset are in scope, and which email provider sends the mails.
- The cleanup policy for completed Spring Modulith event publications.
- Whether Swagger UI and `/v3/api-docs` are exposed, and in which environments.
- The names of the business modules.

---

## 10. Git Workflow

- **Commit as soon as each logical chunk of work is done.** First run `./gradlew build`. If it compiles and **all tests pass**, commit right away.
- **Never commit** when something doesn't compile, a test fails, or the tests couldn't run (for example because Docker is down). Fix the problem first, or tell the user.
- **Commits stay local. Never `git push`;** the user pushes. Don't amend, rebase, or force-change existing commits unless asked.
- Use Conventional Commits: `type(scope): summary`, imperative, lowercase, no trailing period.
  - Types: `feat`, `fix`, `refactor`, `test`, `build`, `docs`, `chore`, `perf`.
  - Scope: the module or concern, such as `user`, `common`, `app`, `build`, `openapi`, or `<feature>`.
  - Examples: `feat(user): add refresh token rotation`, `build: introduce convention plugins`, `test(common): add database cleaner`.
- Stage only the files that belong to the chunk. Never stage `.env`, secrets, or `.claude/settings.local.json`.

---

## 11. Skills Map

Load the matching skill before you start work in its area. Where a skill differs from this file, this file wins. The differences are the Modulith event registry and `@ApplicationModuleListener` (§3.6), email-only rate limits (§6), and `/api/v1` plus the OpenAPI rules (§7).

| Skill | Invoke when… |
|---|---|
| `spring-module-structure` | Setting up or restructuring the build, adding a module, deciding where a class lives, adding a dependency, touching `build-logic` or `libs.versions.toml` |
| `spring-di-configuration` | Creating beans, `@Configuration`, `@ConfigurationProperties`, `application*.yml`, profiles, secrets, the injected `Clock` |
| `spring-api-layer` | Controllers, request/response DTOs, validation, API mappers, pagination, the ProblemDetail error contract and error codes |
| `spring-service-layer` | Business logic, domain models, domain exceptions, transactions, events and listeners (read with §3.6), scheduled jobs, logging |
| `spring-persistence-jpa` | Tables, columns, indexes, Flyway migrations, entities, Spring Data repositories, JPQL and fetch joins, N+1 and lazy-loading problems |
| `spring-security` | Login, registration, tokens, the filter chain, public vs. protected routes, the current user, passwords, CORS, 401/403 (read with §6 for rate limits) |
| `spring-rest-client` | Calling a third-party HTTP API: `@HttpExchange`, timeouts, error translation, retries |
| `spring-unit-testing` | Unit tests of services, domain models, mappers, and validators with fakes |
| `spring-integration-testing` | Repository, module, WireMock, and E2E tests with Testcontainers |

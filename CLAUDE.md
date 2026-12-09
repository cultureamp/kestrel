# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Kestrel is a Kotlin framework for building event-sourced, CQRS applications. It implements event sourcing where application state is stored as an immutable sequence of domain events, combined with Command/Query Responsibility Segregation (CQRS).

## Essential Commands

### Building and Testing
```bash
# Run all tests
./gradlew test

# Run specific test class
./gradlew test --tests ClassName

# Run specific test method
./gradlew test --tests "ClassName.test name"

# Build project (compile + test)
./gradlew build

# Clean build
./gradlew clean build
```

### Publishing
Releases are automatic: bumping `base_version` in `gradle.properties` and merging to `master` makes
`.github/workflows/release.yaml` publish to Maven Central, tag `v<version>` and cut a GitHub release.
See CONTRIBUTING.md.

```bash
# Local development (no GPG signing required)
SKIP_SIGNING=true ./gradlew publishToMavenLocal

# Manual release, only needed if the workflow is unavailable
export CENTRAL_TOKEN_USERNAME=<username>
export CENTRAL_TOKEN_PASSWORD=<password>
./gradlew publishToSonatype closeAndReleaseSonatypeStagingRepository
```

### Security and CI
```bash
# OWASP dependency vulnerability scan (local only; needs an NVD API key in practice)
./gradlew dependencyCheckAnalyze

# CI build script
bin/ci_build
```

CI does not run `dependencyCheckAnalyze`: without an NVD API key the NVD download fails and the
check cannot open its database. Vulnerability scanning is left to Culture Amp's org-level tooling,
and Renovate raises the fixes.

`check` (and so `build` and `bin/ci_build`) fails if JaCoCo line coverage drops below 65%, the
Medium-tier floor. The report is at `build/reports/jacoco/test/html/index.html`.

## Core Architecture

### Event Sourcing + CQRS Pattern
- **Aggregates** contain business logic and handle commands to produce events
- **Commands** represent requests to change system state (Creation/Update)
- **Events** are immutable facts stored in sequence, forming the source of truth
- **EventStore** persists and retrieves events (PostgreSQL/H2 implementation)
- **CommandGateway** routes commands to aggregates, orchestrates loading/saving
- **EventProcessors** build projections (Projector) or trigger side effects (Reactor)

### Key Domain Concepts

**Aggregate Interfaces** (from simplest to most flexible):
- `SimpleAggregate[Constructor]` - Basic interface, recommended starting point
- `SimpleAggregate[Constructor]WithProjection` - With dependency injection
- `Aggregate[Constructor]` - Explicit error and self types
- `Aggregate[Constructor]WithProjection` - With dependencies and explicit types
- Function-based approach - Maximum flexibility using functions instead of interfaces

**Error Handling with Either Monad**:
- `Left(error)` - failure case, no exceptions for domain errors
- `Right(value)` - success case
- `RetriableError` interface for automatic retries

**Event Processing Patterns**:
- **AsyncEventProcessor** reads events, processes them, maintains bookmark for progress
- **BookmarkStore** tracks last processed sequence number per processor
- **BatchedAsyncEventProcessor** for efficient async processing with backpressure

## Database Schema

### Events Table (Primary)
```sql
events (
  sequence BIGINT AUTO_INCREMENT PRIMARY KEY,  -- Global ordering
  id UUID,                                    -- Event ID
  aggregate_sequence BIGINT,                  -- Per-aggregate ordering
  aggregate_id UUID,                          -- Aggregate identifier
  aggregate_type VARCHAR(128),                -- Aggregate type
  event_type VARCHAR(256),                    -- Event type for filtering
  created_at DATETIME,                        -- Creation timestamp
  json_body JSONB,                           -- Event data as JSON
  metadata JSONB,                            -- Event metadata
  UNIQUE(aggregate_id, aggregate_sequence)   -- Optimistic concurrency
)
```

### Supporting Tables
- `bookmarks` - Event processor progress tracking
- `events_sequence_stats` - Last sequence per event type (optimization)

## Technology Stack

### Core Technologies
- **Kotlin 2.5.0** with Java 21 target
- **PostgreSQL** (production) / **H2 2.x** (testing) for event storage
- **Jetbrains Exposed 1.6.1** - Kotlin SQL DSL for database access
- **Jackson 3.3.0** - JSON serialization with snake_case naming
- **Joda-Time** - Date/time handling on the event-sourcing side; the entity-processor side uses
  `java.time.LocalDateTime`, naive and holding UTC
- **Kotest 6.2.7** - Testing framework with assertions
- **Testcontainers** - PostgreSQL integration testing

Versions live in `gradle.properties` (`kotlin_version`, `exposed_version`, `jackson_version`);
the rest are declared inline in `build.gradle`.

### Important Dependencies
```kotlin
// Database
exposed-core, exposed-jdbc, exposed-jodatime, exposed-java-time, exposed-json  // 1.6.1
postgresql:42.7.15

// Serialization
jackson-module-kotlin, jackson-datatype-joda  // 3.3.0

// Testing
kotest-runner-junit5-jvm:6.2.7, testcontainers-postgresql:2.0.5, h2:2.5.252
```

Two version constraints are coupled and not freely changeable:
- A Kotlin compiler reads metadata up to one minor version ahead of itself, and any older
  version. So Exposed, built with Kotlin 2.3, never caps Kestrel's Kotlin version; it only
  requires consumers to be on 2.2 or later. Kestrel's own Kotlin version sets the stricter
  floor: built with 2.5, it requires consumers to be on Kotlin 2.4 or later. Bumping
  `kotlin_version` a minor version raises that floor for every consumer, so it is a breaking
  change to record in `CHANGELOG.md`.
- Exposed 1.x rejects H2 1.4 at runtime with `Unsupported H2 version`, so tests need H2 2.x.

### Jackson and Exposed package notes
- Jackson 3 lives under `tools.jackson.*`, **not** `com.fasterxml.jackson.*`.
- Exposed 1.x lives under `org.jetbrains.exposed.v1.*`, split into `v1.core` (`Table`, `Column`,
  `ResultRow`, expressions, and the top-level `eq`/`inList`/`greater` operators) and `v1.jdbc`
  (`Database`, `SchemaUtils`, `transaction`, `JdbcTransaction`, and statements like
  `insert`/`update`/`upsert`/`selectAll`).
- Query idioms differ from 0.49: use `selectAll().where { ... }` (there is no `select { predicate }`)
  and `select(columns).where { ... }` (there is no `slice(...)`). `where { }` does **not** have
  `SqlExpressionBuilder` as its receiver.
- Use `javaUUID("col")` for `java.util.UUID` columns. Plain `uuid(...)` now maps to
  `kotlin.uuid.Uuid`, which would change the column's Kotlin type.

## Development Patterns

### Adding New Aggregates
1. Define sealed command classes (Creation/Update extending appropriate base)
2. Define sealed event classes (Creation/Update extending appropriate base)
3. Define error sealed classes extending DomainError
4. Implement aggregate using chosen pattern (interface or function-based)
5. Register with CommandGateway via Route configuration

### Event Processor Setup
```kotlin
// Create processor
val processor = EventProcessor.from { event -> /* handle event */ }

// Wrap for async processing
val asyncProcessor = BatchedAsyncEventProcessor(
    eventSource = eventStore,
    eventProcessor = processor,
    bookmarkStore = bookmarkStore,
    name = "processor-name"
)

// Start with retry logic
asyncProcessor.start(ExponentialBackoff())
```

### Concurrency and Reliability
- **Optimistic Concurrency**: Uses aggregate_sequence for conflict detection
- **Advisory Locks**: PostgreSQL session locks coordinate bookmark updates
- **Retry Strategy**: Automatic retries (up to 5) for RetriableError types
- **Idempotency**: Processors designed for at-least-once delivery

## Configuration Management

### Version Management
- Update `base_version` in `gradle.properties` for releases - this bump is the release trigger
- Follow semantic versioning
- Update CHANGELOG.md for breaking changes, under a `# <version>` heading, which the release
  workflow uses as the GitHub release notes

### Environment Variables
- `CENTRAL_TOKEN_USERNAME` / `CENTRAL_TOKEN_PASSWORD` - Sonatype Central Portal publishing
- `GPG_SIGNING_KEY` / `GPG_SIGNING_PASSPHRASE` - armoured signing key, used by CI; when unset the
  build falls back to the local gpg agent via `useGpgCmd()`
- `SKIP_SIGNING=true` - Bypass GPG signing for local development

## Testing Strategy

### Test Organization
- Unit and integration tests use both H2 and PostgreSQL
- Example aggregates in `src/test/.../example/` (Survey, Pizza, Thing, etc.)
- Testcontainers for PostgreSQL integration tests

### Running Specific Tests
```bash
# Integration test example
./gradlew test --tests CommandGatewayIntegrationTest

# With verbose output
./gradlew test --info
```

## Key Architectural Insights

### Design Philosophy
- **Immutable Events**: Once persisted, events never change
- **Type Safety**: Heavy use of Kotlin generics for compile-time correctness
- **Functional Error Handling**: Either monad instead of exceptions
- **Event Upcasting**: Support schema evolution via `@UpcastEvent` annotation

### Concurrency Model
- Single events table with global sequence provides total ordering
- Unique constraint on (aggregate_id, aggregate_sequence) prevents conflicts
- Advisory locks ensure bookmark coordination across processor instances
- 500ms delay between automatic retries

### Repository Context
- Main branch: `master` (PRs target this)
- Check `git log` and `CHANGELOG.md` for recent work rather than relying on notes here,
  which go stale quickly.
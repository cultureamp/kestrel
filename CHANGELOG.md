# 0.22.0

## Breaking changes

This release moves makes the updating of `EventsSequenceStats` during `RelationalDatabaseEventStore#sink` optional, 
so that applications can choose to not to this synchronously and update these 
stats asynchronously.

This moves the `#lastSequence(...)` method out of the `EventSource` interface and onto a new
`EventsSequenceStats` class. To migrate, just switch over to calling the method
in its new location.

# 0.25.0

## Breaking changes

The interface for `EventTypeResolver` has changed to support the event-store filtering by `aggregate-type` 
along side `event-type`. This will only affect codebases that provided a custom implementation of this interface.
See `PackageRemovingEventTypeResolver` for an example of how to work with the new interface.

# 0.30.0

## Breaking changes

Exposed has been upgraded from `0.49.0` to `1.3.1`. This is a breaking upgrade for consuming
applications, which will need to make the equivalent changes themselves.

Kestrel is now built with Kotlin `2.2.21`, up from `2.1.0`. Exposed 1.3.1 is published with
Kotlin 2.3 metadata, and a 2.1 compiler cannot read it (`Module was compiled with an
incompatible version of Kotlin`); a 2.2 compiler can, since the compiler reads metadata up to
one minor version ahead. 2.2.21 is therefore the lowest version that can build against Exposed
1.3.1, chosen so that Kestrel imposes no floor of its own beyond the Kotlin `2.2` that Exposed
1.3.1 already requires of anything using it.

Anything testing against H2 also needs H2 `2.x`, as Exposed 1.x rejects H2 1.4 at runtime with
`Unsupported H2 version`.

The stored schema is unchanged, so no data migration is required.

Notable upgrade steps, all of which apply to consuming code too:

- Exposed packages moved from `org.jetbrains.exposed.sql.*` to `org.jetbrains.exposed.v1.*`,
  split into `org.jetbrains.exposed.v1.core` (tables, columns, expressions) and
  `org.jetbrains.exposed.v1.jdbc` (`Database`, `SchemaUtils`, `transaction`, statements).
- `Table.uuid(...)` now maps to `kotlin.uuid.Uuid` rather than `java.util.UUID`. Kestrel's tables
  use `javaUUID(...)` (from `org.jetbrains.exposed.v1.core.java`) to keep the existing
  `java.util.UUID` types and the same `uuid` SQL column type.
- `Table.select { predicate }` is gone: use `selectAll().where { predicate }`. `slice(columns)`
  is replaced by `select(columns)`, optionally followed by `.where { ... }`.
- Comparison operators (`eq`, `neq`, `inList`, `greater`, ...) are now top-level functions in
  `org.jetbrains.exposed.v1.core` rather than `SqlExpressionBuilder` members, and `where { ... }`
  no longer has `SqlExpressionBuilder` as its receiver. Importing
  `org.jetbrains.exposed.v1.core.SqlExpressionBuilder.eq` is now a deprecation error.

The one Kestrel API signature this changes is the lock hook: `blockingLockUntilTransactionEnd`
and `pgAdvisoryXactLock` are now extensions on `JdbcTransaction` rather than `Transaction`,
because `exec` moved to the JDBC-specific transaction type.
# 0.31.0

## Dependencies that appear in the public API are now `api` scope

Kestrel exposes types from several of its dependencies in its own public signatures, but declared
every one of them as `implementation`. Gradle publishes `implementation` as Maven `runtime` scope,
so those types were missing from the compile classpath of anything depending on Kestrel. Consumers
had to redeclare the dependency themselves just to compile against Kestrel's API.

The affected types:

- `Database` (`org.jetbrains.exposed.v1.jdbc`) in `RelationalDatabaseBookmarkStore` and
  `RelationalDatabaseEventStore.create`, and `JdbcTransaction` in `blockingLockUntilTransactionEnd`
  — from `exposed-jdbc`.
- `Table`, `Column` and `ResultRow` in the `Events` table and the `jsonBody` hook — from
  `exposed-core`.
- `ObjectMapper` (`tools.jackson.databind`) in `RelationalDatabaseEventStore.create` and
  `defaultObjectMapper` — reachable through `jackson-module-kotlin`.
- `DateTime` in `Event.createdAt` — from `joda-time`.

These four are now `api`, which the generated POM publishes at `compile` scope. `exposed-jodatime`,
`exposed-json` and `jackson-datatype-joda` stay `implementation`, because only Kestrel's own
internals reference them.

This needs the `java-library` plugin rather than `java`, since the plain `java` plugin has no `api`
configuration.

Nothing is removed or renamed, so this is source and binary compatible. Consumers that already
declare these dependencies can drop them, but nothing breaks if they keep them.

# 0.32.0

## New features

Adds an entity-processor stack, mirroring the event-processor stack for the case where the thing you
want to project from is rows in a table rather than an event stream. Rows are read in `updated_at`
order and tiebroken on a `uuid` id, as the Confluent JDBC source connector does in its
"timestamp+incrementing" mode: see `EntitySource`, `EntityProcessor`, `EntityBookmarkStore`,
`BatchedAsyncEntityProcessor`, `AsyncEntityProcessorMonitor` and `SafeBoundary`, and the
[README](README.md#entity-processors-projecting-from-a-table-rather-than-an-event-stream) for how
they fit together.

Nothing existing changes behaviour. `BookmarkLock` gains a `tryLock(bookmarkName: String)` overload
with a default implementation, so existing implementations are unaffected.

Two things to know before adopting it.

**Positions are naive timestamps holding UTC.** An `EntityPosition` carries a
`java.time.LocalDateTime`, read from a `timestamp without time zone` column and carried around
unconverted, so it means whatever the column holds — and the convention, here as in the events table,
is that it holds UTC. Nothing in the library converts between zones. Map the column with Exposed's
`datetime`, which needs `exposed-java-time`.

**Reading by `updated_at` needs a `SafeBoundary`.** That column does not record commit order:
Postgres `now()` is fixed when a transaction *starts*, so a transaction beginning at 12:00 and
committing at 12:30 makes rows visible half an hour after the timestamp they carry, and a reader
whose bookmark has meanwhile passed 12:00 never sees them again, with nothing to alert on.
`BatchedAsyncEntityProcessor` therefore requires one, with no default because no single value is safe
for every table. Pass `PostgresXactStartSafeBoundary`, which closes the race by construction from
`pg_stat_activity`, with nothing to tune.

Its cost is a liveness one: any long-running transaction in the same database holds the reader up.
Once rows have been piling up unreadable behind one for longer than `stallThreshold` (an hour by
default), `BatchedAsyncEntityProcessor` throws `SafeBoundaryStalledException` naming the session to
go and close — or logs it and keeps polling, if `stallBehaviour` says so.

The `SafeBoundary` KDoc carries the reasoning: why the boundary must be read in its own transaction,
why the comparison is exclusive, and why it refuses to report at all rather than report a boundary it
cannot trust.

# 0.33.0

## Fixes to the entity-processors added in 0.32.0

Each of these closes a way a row change could go unpublished with nothing to alert on. None changes
the API for a caller using named arguments and defaults.

**Positions no longer pass through the JVM's default time zone.** Exposed's `datetime` type converts
every read and every bound parameter through `java.sql.Timestamp`, which shifts any value falling in
the hour a DST transition skips: on a JVM in a zone observing DST, a column value of `02:30` read back
as `03:30`, and a position of `02:30` reached Postgres as `03:30`, so a bookmark saved from a row in
that hour jumped an hour ahead of real time and the following hour of rows was skipped.
`RelationalDatabaseEntitySource` and `RelationalDatabaseEntityBookmarkStore` now read and bind
positions through the new `UtcLocalDateTimeColumnType`, whatever type the polled column is mapped
with. Map the column with the new `utcDatetime(...)` so that `rowToEntity` reads it the same way; a
hand-written `EntitySource` has to bind zone-free itself (see the `EntitySource` contract). The
bookmark table's schema is unchanged.

**The database clock stepping backwards is now covered by the recommended trigger, and reported.**
A backwards step between transactions left every transaction after it stamping rows below the
bookmark for the length of the step, with nothing to alert on. The README's trigger now floors each
stamp at the table's current maximum plus a microsecond, which keeps every new row above every
bookmark whatever the clock says, and it puts `AT TIME ZONE 'UTC'` on each clock reading rather than
around the `GREATEST`, since the floor is already naive. Adopt both changes. `BatchedAsyncEntityProcessor`
reports through a new `clockStepLog` when it finds the database clock reading earlier than its
bookmark, which is the one sign of a step it can see; with the floor in place that is a pause of the
step's length, and without it the same pause is a loss.

**`PostgresXactStartSafeBoundary` refuses three more configurations that would fail open.** A
connection to a standby (`pg_is_in_recovery()`), whose `pg_stat_activity` does not contain the
primary's writers, throws `SafeBoundaryUnsupportedException`; a session in the database running with
`track_activities = off`, which publishes no `xact_start`, throws `SafeBoundaryUnreliableException`;
and calling `read()` inside a transaction of the caller's own, which Exposed would join so that the
rows could be read from a snapshot older than the boundary, throws `SafeBoundaryException`. Call
`processOneBatch()` outside any transaction, as the README example always did.

# Unreleased

## Breaking changes

Kestrel now targets Java 21, up from Java 17, so consuming applications must run on Java 21 or later.

Kestrel is now built with Kotlin `2.5.0`, up from `2.2.21`. A Kotlin compiler reads metadata only up to one
minor version ahead of itself, so consuming applications must compile with Kotlin `2.4` or later, up from
`2.2`.

Exposed is now `1.6.1`, up from `1.3.1`, and Jackson is now `3.3.0`, up from `3.1.0`. Both are minor releases
within the same major version, and Kestrel's own code needed no changes for them.

## The recommended trigger no longer floors at the table's maximum

Documentation only; no code changed. The `max(updated_at) + 1 microsecond` term that 0.33.0 added to the
README's trigger is now presented as an option to weigh rather than part of the recommendation, because it
makes one bad row much worse: a single stamp in the future pins every later stamp a microsecond above it,
so the whole table sits above the safe boundary, nothing is publishable, and recovery means rewriting every
stamp rather than one row. Any write that bypasses the trigger can put one there.

`clockStepLog` already fires on exactly the loss condition, so a backwards step is not silent without the
floor either. Where a republish is idempotent, wiring that report to an alert and recovering with a bookmark
rewind is the cheaper trade. The floor is still documented, with its cost measured and its failure mode
stated, for callers who would rather have the pause.

## Dependency updates

Nothing in Kestrel's API changes, so this is source and binary compatible. These versions now reach consuming
applications:

- `joda-time` 2.10.10 → 2.15.1. It is `api` scope, so consumers compile against it.
- `kotlinx-coroutines-core` 1.5.2 → 1.11.0, `postgresql` 42.7.3 → 42.7.15 and `slf4j-api` 2.0.9 → 2.0.20, on the
  runtime classpath. `slf4j-api` is now declared directly, since Kestrel logs through it; it previously arrived only
  through Exposed.
- `io.github.microutils:kotlin-logging` 2.0.11 is no longer a dependency. Kestrel never used it, and it was only
  ever on consumers' runtime classpath, so code that imports `mu.KotlinLogging` would already have had to declare
  it.

Test-only dependencies were also updated, which consumers never see: Kotest 4.6.2 → 6.2.7, Testcontainers
1.19.4 → 2.0.5 (now the `testcontainers-postgresql` artifact), H2 2.3.232 → 2.5.252 and `slf4j-simple`
2.0.9 → 2.0.20.

Renovate now raises dependency updates, configured by `renovate.json5` from the shared
`cultureamp/renovate-presets` preset.

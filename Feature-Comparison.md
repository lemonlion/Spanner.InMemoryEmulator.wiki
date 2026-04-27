# Feature Comparison

> **Applies to**: Spanner.InMemoryEmulator v1.0.5+

## In-Memory Emulator vs Docker Emulator vs Cloud Spanner

| Feature | In-Memory Emulator | Docker Emulator | Cloud Spanner |
|---------|-------------------|-----------------|---------------|
| **Startup time** | ~1ms | 5–15s | N/A (always on) |
| **Dependencies** | None | Docker Desktop | GCP account |
| **Cost** | Free | Free | Pay per use |
| **CI suitability** | Excellent | Requires Docker | Requires GCP credentials |
| **Reliability** | Deterministic | Occasional crashes | High (SLA) |
| **Thread safety** | Full (in-process) | N/A (separate process) | N/A (network) |
| **Fault injection** | Built-in (4 factory methods + custom lambda) | Not available | Not available |
| **Request logging** | Built-in (RequestLog + SqlLog) | Not available | Cloud Logging |
| **DDL support** | Comprehensive (tables, indexes, views, sequences, constraints) | Comprehensive | Full |
| **DML support** | Comprehensive (INSERT, UPDATE, DELETE, Batch DML) | Comprehensive | Full |
| **Query support** | Comprehensive (160+ functions, JOINs, CTEs, window functions, subqueries, set ops) | Comprehensive | Full |
| **Transactions** | Read-write, read-only, partitioned DML | Read-write, read-only | All modes |
| **Consistency** | Always serializable | Emulated | TrueTime-based |
| **Multiple databases** | Supported | Supported | Supported |
| **State persistence** | Export/Import JSON, auto-persist | N/A (Docker volumes) | Managed |
| **Change streams** | Planned | Supported | Supported |
| **Graph queries** | Not planned | Limited | Supported |
| **Stale reads** | Planned | Supported | Supported |

## Detailed Feature Parity

| Category | In-Memory | Docker Emulator | Notes |
|----------|-----------|-----------------|-------|
| **Session management** | ✅ All 5 RPCs + multiplexed | ✅ | |
| **CREATE TABLE** | ✅ Full (NOT NULL, DEFAULT, generated columns, interleaving) | ✅ | |
| **ALTER TABLE** | ✅ ADD/DROP COLUMN | ✅ | |
| **Indexes** | ✅ UNIQUE, NULL_FILTERED, sort direction | ✅ | |
| **Views** | ✅ CREATE OR REPLACE | ✅ | |
| **Sequences** | ✅ | ✅ | |
| **CHECK constraints** | ✅ | ✅ | |
| **FOREIGN KEY** | ✅ With referential actions | ✅ | |
| **Mutations** | ✅ All 5 types + key range delete | ✅ | |
| **SQL JOINs** | ✅ All 5 types | ✅ | |
| **GROUP BY / HAVING** | ✅ 15+ aggregate functions | ✅ | |
| **CTEs (WITH)** | ✅ | ✅ | |
| **Set operations** | ✅ UNION/INTERSECT/EXCEPT (ALL/DISTINCT) | ✅ | |
| **Window functions** | ✅ 9 functions (incl. IS_FIRST) | ⚠️ Gaps | Some functions missing in Go emulator |
| **UNNEST** | ✅ | ✅ | |
| **Subqueries** | ✅ Scalar, EXISTS, IN, ARRAY, correlated | ✅ | |
| **STRUCT** | ✅ | ✅ | |
| **INFORMATION_SCHEMA** | ✅ 9+ virtual tables | ✅ | |
| **Batch DML** | ✅ | ✅ | |
| **BatchWrite** | ✅ | ✅ | |
| **Read (key range)** | ✅ StreamingRead | ✅ | |
| **Partitioning** | ⚠️ Stub (single partition) | ✅ | |
| **String functions** | ✅ 30+ | ⚠️ Gaps | Go emulator missing LEFT, RIGHT, INITCAP, etc. |
| **Math functions** | ✅ 25+ | ⚠️ Gaps | Go emulator missing RANGE_BUCKET |
| **Date/time functions** | ✅ 25+ | ✅ | |
| **JSON functions** | ✅ 6 functions | ✅ | |
| **Type system** | ✅ All 13 types | ✅ | |

## When to Use Each

### In-Memory Emulator

- Unit tests and integration tests in CI
- Local development without Docker
- Testing retry logic via fault injection
- Fast feedback loops (~1ms startup)
- Deterministic, reproducible test runs
- No external dependencies

### Docker Emulator

- Parity verification (ensure in-memory matches real behavior)
- Testing features not yet in the in-memory emulator (change streams, stale reads)
- End-to-end testing with multiple services
- When you need partitioning behavior

### Cloud Spanner

- Final acceptance testing
- Performance benchmarking
- Testing with production-like data volumes
- Verifying TrueTime-dependent behavior

## See Also

- [Migration Guide](Migration-Guide) — How to switch from Docker to in-memory
- [Known Limitations](Known-Limitations) — What the in-memory emulator doesn't support
- [Features](Features) — Full feature matrix

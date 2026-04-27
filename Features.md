# Feature Matrix

> **Applies to**: Spanner.InMemoryEmulator v1.0.10+

## Overview

This page tracks the implementation status of Spanner features in the in-memory emulator. The emulator covers the vast majority of the Google Cloud Spanner gRPC surface area, with over 5,000 integration tests and 300+ unit tests verifying behavioral parity.

| Status | Meaning |
|--------|---------|
| ✅ Supported | Fully implemented and tested |
| ⚠️ Partial | Basic functionality works, some edge cases pending |
| 🔲 Planned | On the roadmap, not yet implemented |
| N/A | Not applicable to an in-memory emulator |

---

## Session Management

| Feature | Status | Notes |
|---------|--------|-------|
| CreateSession | ✅ Supported | |
| BatchCreateSessions | ✅ Supported | Multiplexed sessions supported |
| GetSession | ✅ Supported | |
| DeleteSession | ✅ Supported | |
| ListSessions | ✅ Supported | |

## DDL (Schema)

### Tables

| Feature | Status | Notes |
|---------|--------|-------|
| CREATE TABLE | ✅ Supported | Full column defs, NOT NULL, DEFAULT, MAX_LENGTH, generated columns |
| CREATE TABLE IF NOT EXISTS | ✅ Supported | No-op if table already exists |
| DROP TABLE | ✅ Supported | |
| DROP TABLE IF EXISTS | ✅ Supported | No-op if table doesn't exist |
| ALTER TABLE ADD COLUMN | ✅ Supported | |
| ALTER TABLE ALTER COLUMN | ✅ Supported | Change type, nullability, default, generated expression |
| ALTER TABLE DROP COLUMN | ✅ Supported | |
| ALTER TABLE SET ON DELETE | ✅ Supported | Change cascade behavior on interleaved tables |
| Interleaved tables | ✅ Supported | Parent–child relationships, ON DELETE CASCADE/NO ACTION |
| ALLOW_COMMIT_TIMESTAMP | ✅ Supported | |
| Generated columns (stored) | ✅ Supported | Expression evaluation at write time |
| Default values | ✅ Supported | DEFAULT expressions on columns |

### Indexes

| Feature | Status | Notes |
|---------|--------|-------|
| CREATE INDEX | ✅ Supported | Including sort direction (ASC/DESC) |
| CREATE INDEX IF NOT EXISTS | ✅ Supported | No-op if index already exists |
| CREATE UNIQUE INDEX | ✅ Supported | Constraint enforcement on writes |
| CREATE NULL_FILTERED INDEX | ✅ Supported | |
| DROP INDEX | ✅ Supported | |
| DROP INDEX IF EXISTS | ✅ Supported | No-op if index doesn't exist |

### Views & Sequences

| Feature | Status | Notes |
|---------|--------|-------|
| CREATE VIEW | ✅ Supported | SQL_SECURITY_INVOKER, CREATE OR REPLACE |
| DROP VIEW | ✅ Supported | |
| CREATE SEQUENCE | ✅ Supported | |
| DROP SEQUENCE | ✅ Supported | |

### Constraints

| Feature | Status | Notes |
|---------|--------|-------|
| PRIMARY KEY (simple & composite) | ✅ Supported | |
| NOT NULL | ✅ Supported | |
| UNIQUE (via unique indexes) | ✅ Supported | |
| CHECK constraints | ✅ Supported | |
| FOREIGN KEY | ✅ Supported | With referential actions |
| ALTER TABLE ADD CONSTRAINT | ✅ Supported | Add CHECK or FOREIGN KEY constraints |
| ALTER TABLE DROP CONSTRAINT | ✅ Supported | Remove named constraints |

### Not Yet Supported

| Feature | Status |
|---------|--------|
| CREATE CHANGE STREAM | 🔲 Planned |

## Mutations (gRPC Write API)

| Feature | Status | Notes |
|---------|--------|-------|
| Insert | ✅ Supported | Fails if PK exists |
| Update | ✅ Supported | Fails if PK doesn't exist |
| Delete | ✅ Supported | By primary key |
| InsertOrUpdate | ✅ Supported | Upsert semantics |
| Replace | ✅ Supported | Full row replacement |
| Delete (key range) | ✅ Supported | start_closed/open, end_closed/open |

## SQL Queries

### Core Clauses

| Feature | Status | Notes |
|---------|--------|-------|
| SELECT / SELECT * | ✅ Supported | Column aliasing (AS) |
| SELECT DISTINCT | ✅ Supported | |
| FROM | ✅ Supported | Single and multiple tables, table aliases |
| WHERE | ✅ Supported | Full predicate support |
| ORDER BY | ✅ Supported | ASC/DESC, multiple columns |
| LIMIT / OFFSET | ✅ Supported | |
| Parameterized queries | ✅ Supported | @param syntax |
| INFORMATION_SCHEMA | ✅ Supported | TABLES, COLUMNS, INDEXES, INDEX_COLUMNS, TABLE_CONSTRAINTS, CHECK_CONSTRAINTS, SCHEMATA, VIEWS, SEQUENCES, and more |

### Operators

| Category | Operators |
|----------|----------|
| Comparison | `=`, `!=`, `<>`, `<`, `>`, `<=`, `>=` |
| Logical | `AND`, `OR`, `NOT` |
| Arithmetic | `+`, `-`, `*`, `/` |
| String | `\|\|` (concatenation) |
| Null | `IS NULL`, `IS NOT NULL`, `IS TRUE`, `IS FALSE` |
| Range | `BETWEEN ... AND ...` |
| Set | `IN (...)`, `NOT IN (...)` |
| Pattern | `LIKE` |
| Null coalesce | `??` |
| Ternary | `IF(cond, a, b)`, `CASE WHEN ... THEN ... END` |

### JOINs

| Feature | Status | Notes |
|---------|--------|-------|
| INNER JOIN | ✅ Supported | |
| LEFT [OUTER] JOIN | ✅ Supported | |
| RIGHT [OUTER] JOIN | ✅ Supported | |
| FULL OUTER JOIN | ✅ Supported | |
| CROSS JOIN | ✅ Supported | |

### Aggregation

| Feature | Status | Notes |
|---------|--------|-------|
| GROUP BY | ✅ Supported | |
| HAVING | ✅ Supported | |
| COUNT / COUNT(*) / COUNT(DISTINCT) | ✅ Supported | |
| SUM | ✅ Supported | |
| AVG | ✅ Supported | |
| MIN / MAX | ✅ Supported | |
| ANY_VALUE | ✅ Supported | |
| ARRAY_AGG | ✅ Supported | |
| STRING_AGG | ✅ Supported | |
| COUNTIF | ✅ Supported | |
| LOGICAL_AND / LOGICAL_OR | ✅ Supported | |
| BIT_AND / BIT_OR / BIT_XOR | ✅ Supported | |

### Advanced Queries

| Feature | Status | Notes |
|---------|--------|-------|
| Subqueries (scalar, EXISTS, IN, ARRAY) | ✅ Supported | Including correlated subqueries |
| WITH / CTE | ✅ Supported | Common Table Expressions |
| UNION ALL / UNION DISTINCT | ✅ Supported | |
| INTERSECT ALL / INTERSECT DISTINCT | ✅ Supported | |
| EXCEPT ALL / EXCEPT DISTINCT | ✅ Supported | |
| Window functions | ✅ Supported | ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, FIRST_VALUE, LAST_VALUE, SUM/AVG/COUNT/MIN/MAX OVER |
| QUALIFY | ✅ Supported | Filter rows after window function evaluation |
| UNNEST | ✅ Supported | Array expansion, IN UNNEST |
| STRUCT constructors | ✅ Supported | Named and positional fields |
| Array subscript access | ✅ Supported | `arr[OFFSET(0)]`, `arr[ORDINAL(1)]` |

## DML

| Feature | Status | Notes |
|---------|--------|-------|
| INSERT INTO ... VALUES | ✅ Supported | |
| INSERT INTO ... SELECT | ✅ Supported | |
| UPDATE ... SET ... WHERE | ✅ Supported | |
| DELETE FROM ... WHERE | ✅ Supported | |
| INSERT OR UPDATE | ✅ Supported | |
| Batch DML (ExecuteBatchDml) | ✅ Supported | Ordered statement execution |
| Transaction-level rollback | ✅ Supported | DML undo log on Rollback |

### Not Yet Supported

| Feature | Status |
|---------|--------|
| THEN RETURN | 🔲 Planned |

## Transactions

| Feature | Status | Notes |
|---------|--------|-------|
| Read-write transactions | ✅ Supported | Full commit/rollback, buffered mutations |
| Read-only transactions | ✅ Supported | Consistent snapshot reads |
| Partitioned DML | ✅ Supported | |
| BeginTransaction | ✅ Supported | Inline and explicit |
| Commit | ✅ Supported | Auto-generated commit timestamp |
| Rollback | ✅ Supported | DML changes undone |
| Commit timestamps | ✅ Supported | ALLOW_COMMIT_TIMESTAMP + PENDING_COMMIT_TIMESTAMP() |
| Retry-on-abort | ✅ Supported | SDK `RunWithRetriableTransactionAsync` works correctly |

### Not Yet Supported

| Feature | Status |
|---------|--------|
| Stale reads (exact/max staleness) | 🔲 Planned |

## Read API

| Feature | Status | Notes |
|---------|--------|-------|
| ExecuteSql | ✅ Supported | |
| ExecuteStreamingSql | ✅ Supported | Async streaming query results |
| Read (by key set / key range) | ✅ Supported | Column projection |
| StreamingRead | ✅ Supported | Async streaming reads |
| PartitionQuery | ⚠️ Partial | Returns single partition (stub) |
| PartitionRead | ⚠️ Partial | Returns single partition (stub) |

## Batch Operations

| Feature | Status | Notes |
|---------|--------|-------|
| ExecuteBatchDml | ✅ Supported | Multiple DML statements in one call |
| BatchWrite | ✅ Supported | Streaming batch mutations |

## DI Integration

| Feature | Status | Notes |
|---------|--------|-------|
| `AddInMemorySpanner()` | ✅ Supported | Extension method on IServiceCollection |
| ProjectId / InstanceId / DatabaseId | ✅ Supported | Configurable connection options |
| `OnServerCreated` callback | ✅ Supported | Access to FakeSpannerServer for fault injection |
| `OnDatabaseCreated` callback | ✅ Supported | Schema/data seeding |
| Multiple databases | ✅ Supported | `AdditionalDatabases` option |
| `StatePersistenceDirectory` | ✅ Supported | Auto-persist state on dispose |

## Observability & Testing

| Feature | Status | Notes |
|---------|--------|-------|
| `FaultInjector.Always()` | ✅ Supported | Fail all calls with a status code |
| `FaultInjector.ForMethod()` | ✅ Supported | Fail specific gRPC methods |
| `FaultInjector.NTimes()` | ✅ Supported | Fail N times then succeed |
| `FaultInjector.ForMethodNTimes()` | ✅ Supported | Target method + count |
| Custom fault lambda | ✅ Supported | `(methodName, request) => RpcException?` |
| `RequestLog` | ✅ Supported | All gRPC calls recorded |
| `SqlLog` | ✅ Supported | All executed SQL statements recorded |
| `ClearLogs()` | ✅ Supported | Reset between tests |
| `ExportState()` / `ImportState()` | ✅ Supported | JSON state export/import |
| `ExportStateToFile()` / `ImportStateFromFile()` | ✅ Supported | File-based convenience |
| Auto-persist on dispose | ✅ Supported | Via `StatePersistenceDirectory` |

## SQL Functions (100+)

### String Functions (30+)

| Function | Status |
|----------|--------|
| LENGTH, CHAR_LENGTH, CHARACTER_LENGTH | ✅ |
| BYTE_LENGTH | ✅ |
| LOWER, UPPER | ✅ |
| TRIM, LTRIM, RTRIM | ✅ |
| CONCAT | ✅ |
| STARTS_WITH, ENDS_WITH | ✅ |
| CONTAINS_SUBSTR | ✅ |
| SUBSTR, SUBSTRING | ✅ |
| REPLACE | ✅ |
| REVERSE | ✅ |
| STRPOS, INSTR | ✅ |
| SPLIT | ✅ |
| SPLIT_SUBSTR | ✅ |
| LPAD, RPAD | ✅ |
| REPEAT | ✅ |
| FORMAT | ✅ |
| REGEXP_CONTAINS, REGEXP_EXTRACT, REGEXP_REPLACE | ✅ |
| LEFT, RIGHT | ✅ |
| TO_HEX, FROM_HEX | ✅ |
| ASCII, CHR, UNICODE | ✅ |
| SOUNDEX | ✅ |
| INITCAP | ✅ |
| TRANSLATE | ✅ |

### Math Functions (25+)

| Function | Status |
|----------|--------|
| ABS, MOD, SIGN | ✅ |
| CEIL, FLOOR, ROUND, TRUNC | ✅ |
| GREATEST, LEAST | ✅ |
| DIV, IEEE_DIVIDE | ✅ |
| SAFE_DIVIDE, SAFE_NEGATE, SAFE_ADD, SAFE_SUBTRACT, SAFE_MULTIPLY | ✅ |
| SIN, COS, TAN, ASIN, ACOS, ATAN, ATAN2 | ✅ |
| SINH, COSH, TANH, ASINH, ACOSH, ATANH | ✅ |
| SQRT, POW, EXP | ✅ |
| LN, LOG, LOG10 | ✅ |
| IS_NAN, IS_INF | ✅ |
| RAND | ✅ |
| RANGE_BUCKET | ✅ |
| BIT_REVERSE | ✅ |

### Date/Time Functions (25+)

| Function | Status |
|----------|--------|
| CURRENT_TIMESTAMP, CURRENT_DATE | ✅ |
| TIMESTAMP(), DATE() (constructors) | ✅ |
| EXTRACT | ✅ |
| TIMESTAMP_ADD, TIMESTAMP_SUB | ✅ |
| TIMESTAMP_DIFF, DATE_DIFF | ✅ |
| TIMESTAMP_TRUNC, DATE_TRUNC | ✅ |
| DATE_ADD, DATE_SUB | ✅ |
| ADDDATE (alias for DATE_ADD) | ✅ |
| SUBDATE (alias for DATE_SUB) | ✅ |
| FORMAT_TIMESTAMP, FORMAT_DATE | ✅ |
| PARSE_TIMESTAMP, PARSE_DATE | ✅ |
| UNIX_SECONDS, UNIX_MILLIS, UNIX_MICROS | ✅ |
| TIMESTAMP_SECONDS, TIMESTAMP_MILLIS, TIMESTAMP_MICROS | ✅ |
| PENDING_COMMIT_TIMESTAMP | ✅ |

### Aggregate Functions (15+)

| Function | Status |
|----------|--------|
| COUNT, COUNT(*), COUNT(DISTINCT) | ✅ |
| SUM, AVG, MIN, MAX | ✅ |
| ANY_VALUE | ✅ |
| ARRAY_AGG | ✅ |
| STRING_AGG | ✅ |
| COUNTIF | ✅ |
| LOGICAL_AND, LOGICAL_OR | ✅ |
| BIT_AND, BIT_OR, BIT_XOR | ✅ |
| STDDEV, STDDEV_SAMP | ✅ |
| VAR_SAMP, VARIANCE | ✅ |
| ARRAY_CONCAT_AGG | ✅ |

### Array Functions

| Function | Status |
|----------|--------|
| ARRAY_LENGTH | ✅ |
| ARRAY_CONCAT | ✅ |
| ARRAY_TO_STRING | ✅ |
| ARRAY_REVERSE | ✅ |
| GENERATE_ARRAY | ✅ |
| ARRAY_INCLUDES | ✅ |
| ARRAY_IS_DISTINCT | ✅ |

### JSON Functions

| Function | Status |
|----------|--------|
| JSON_VALUE | ✅ |
| JSON_QUERY | ✅ |
| JSON_QUERY_ARRAY | ✅ |
| JSON_TYPE | ✅ |
| TO_JSON, TO_JSON_STRING | ✅ |
| PARSE_JSON | ✅ |
| BOOL (JSON conversion) | ✅ |
| INT64 (JSON conversion) | ✅ |
| FLOAT64 (JSON conversion) | ✅ |
| STRING (JSON conversion) | ✅ |
| LAX_BOOL, LAX_INT64, LAX_FLOAT64, LAX_STRING | ✅ |
| JSON_ARRAY | ✅ |
| JSON_OBJECT | ✅ |
| JSON_STRIP_NULLS | ✅ |
| JSON_VALUE_ARRAY | ✅ |
| JSON_ARRAY_APPEND | ✅ |
| JSON_ARRAY_INSERT | ✅ |
| JSON_CONTAINS | ✅ |
| JSON_REMOVE | ✅ |
| SAFE_TO_JSON | ✅ |
| FLOAT64_ARRAY, FLOAT32_ARRAY | ✅ |
| INT64_ARRAY | ✅ |
| BOOL_ARRAY | ✅ |
| STRING_ARRAY | ✅ |

### Conversion & Conditional Functions

| Function | Status |
|----------|--------|
| CAST, SAFE_CAST | ✅ |
| COALESCE | ✅ |
| IFNULL, NULLIF | ✅ |
| IF | ✅ |
| CASE WHEN ... THEN ... END | ✅ |
| GENERATE_UUID | ✅ |
| TO_BASE64, FROM_BASE64 | ✅ |
| TO_BASE32, FROM_BASE32 | ✅ |
| SAFE. prefix | ✅ |

### Sequence Functions

| Function | Status |
|----------|--------|
| GET_NEXT_SEQUENCE_VALUE | ✅ |
| GET_INTERNAL_SEQUENCE_STATE | ✅ |

### Window Functions

| Function | Status |
|----------|--------|
| ROW_NUMBER() OVER | ✅ |
| RANK() OVER | ✅ |
| DENSE_RANK() OVER | ✅ |
| LAG() OVER | ✅ |
| LEAD() OVER | ✅ |
| FIRST_VALUE() OVER | ✅ |
| LAST_VALUE() OVER | ✅ |
| SUM/AVG/COUNT/MIN/MAX OVER | ✅ |
| IS_FIRST(k) OVER | ✅ |

## Type System

| Type | Status | Notes |
|---------|--------|-------|
| BOOL | ✅ Supported | |
| INT64 | ✅ Supported | |
| FLOAT32 | ✅ Supported | |
| FLOAT64 | ✅ Supported | |
| NUMERIC | ✅ Supported | |
| STRING | ✅ Supported | With MAX_LENGTH enforcement |
| BYTES | ✅ Supported | With MAX_LENGTH enforcement |
| DATE | ✅ Supported | |
| TIMESTAMP | ✅ Supported | |
| JSON | ✅ Supported | |
| ARRAY | ✅ Supported | All element types |
| STRUCT | ✅ Supported | Named and positional fields |
| NULL semantics | ✅ Supported | Three-valued logic (TRUE/FALSE/NULL) |

### NET Functions

| Function | Status |
|----------|--------|
| NET.HOST | ✅ |
| NET.PUBLIC_SUFFIX | ✅ |
| NET.REG_DOMAIN | ✅ |
| NET.IP_FROM_STRING | ✅ |
| NET.IP_TO_STRING | ✅ |
| NET.SAFE_IP_FROM_STRING | ✅ |
| NET.IP_NET_MASK | ✅ |
| NET.IP_TRUNC | ✅ |
| NET.IPV4_FROM_INT64 | ✅ |
| NET.IPV4_TO_INT64 | ✅ |

### Vector Functions

| Function | Status |
|----------|--------|
| COSINE_DISTANCE | ✅ |
| EUCLIDEAN_DISTANCE | ✅ |
| DOT_PRODUCT | ✅ |

## Not Applicable

These features are not relevant to an in-memory test emulator:

| Feature | Reason |
|---------|--------|
| TrueTime / external consistency | In-process; monotonic timestamps used instead |
| RU / throughput throttling | No request units or rate limiting |
| Consistency levels | Always serializable (strongest) |
| Automatic splitting | Single-node in-memory |
| Client encryption | No encryption at rest or in transit |
| IAM / authentication | No auth checks |
| Backup & restore | Not in scope |
| Spanner Graph / GQL | Not in scope |

## See Also

- [Feature Comparison](Feature-Comparison) — In-Memory vs Docker vs Cloud Spanner
- [SQL Queries](SQL-Queries) — GoogleSQL syntax reference
- [Known Limitations](Known-Limitations) — Behavioral divergences

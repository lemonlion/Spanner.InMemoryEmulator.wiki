# What's New in 1.0

> **Applies to**: Spanner.InMemoryEmulator v1.0.0+

## Overview

Version 1.0 marks the first stable release of Spanner.InMemoryEmulator, delivering a comprehensive in-process fake for the Google Cloud Spanner gRPC API with over 5,000 integration tests and 300+ unit tests.

### Highlights

- **Session Management** — CreateSession, BatchCreateSessions, GetSession, DeleteSession, ListSessions, multiplexed sessions
- **DDL** — CREATE/DROP/ALTER TABLE, CREATE/DROP INDEX (UNIQUE, NULL_FILTERED), CREATE/DROP VIEW, CREATE/DROP SEQUENCE, CHECK constraints, FOREIGN KEY, interleaved tables, generated columns, default values
- **Mutations** — Insert, Update, Delete, InsertOrUpdate, Replace, key range deletes
- **SQL Queries** — SELECT with WHERE, ORDER BY, LIMIT/OFFSET, all 5 JOIN types, GROUP BY/HAVING with 15+ aggregate functions, CTEs, subqueries (scalar, EXISTS, IN, ARRAY, correlated), UNION/INTERSECT/EXCEPT, window functions (ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, FIRST_VALUE, LAST_VALUE), UNNEST, STRUCT, INFORMATION_SCHEMA
- **DML** — INSERT INTO, UPDATE SET, DELETE FROM, INSERT OR UPDATE, Batch DML, transaction-level rollback
- **Transactions** — Read-write (with retry-on-abort), read-only, partitioned DML, commit timestamps
- **SQL Functions** — 100+ built-in functions across 10 categories (string, math, date/time, aggregate, array, JSON, conditional, conversion, sequence, window)
- **Read API** — ExecuteSql, ExecuteStreamingSql, Read, StreamingRead, PartitionQuery (stub), PartitionRead (stub), BatchWrite
- **DI Integration** — `AddInMemorySpanner()` drop-in, configurable options, multiple databases, callbacks
- **Observability** — Fault injection (4 factory methods + custom lambda), RequestLog, SqlLog, state persistence (export/import JSON, auto-persist)
- **Type System** — BOOL, INT64, FLOAT32, FLOAT64, NUMERIC, STRING, BYTES, DATE, TIMESTAMP, JSON, ARRAY, STRUCT, full NULL semantics
- **CI** — Tested against in-memory, Go Docker emulator, and real Cloud Spanner

### API Stability

Starting with 1.0, the public API follows [Semantic Versioning](https://semver.org/):
- **Patch** (`1.0.x`): Bug fixes only
- **Minor** (`1.x.0`): New features, backward compatible
- **Major** (`x.0.0`): Breaking changes (with migration guide)

### Patch Releases

| Version | Notes |
|---------|-------|
| 1.0.15 | **CONTAINS_SUBSTR string function**. **Database Admin API**: CreateDatabase, UpdateDatabaseDdl, GetDatabase, ListDatabases, DropDatabase, GetDatabaseDdl. **Instance Admin API**: CreateInstance, GetInstance, ListInstances, UpdateInstance, DeleteInstance |
| 1.0.14 | **Vector distance functions**: APPROX_COSINE_DISTANCE, APPROX_EUCLIDEAN_DISTANCE, APPROX_DOT_PRODUCT (exact brute-force computation; `options` named arg accepted but ignored). Fixed type inference bug where COSINE_DISTANCE/EUCLIDEAN_DISTANCE/DOT_PRODUCT incorrectly inferred as STRING instead of FLOAT64. Improved zero-vector and NULL-magnitude error handling per spec. 40 new integration tests |
| 1.0.13 | **Full-text search**: All 15 FTS functions (SEARCH, SEARCH_SUBSTRING, SEARCH_NGRAMS, SCORE, SCORE_NGRAMS, SNIPPET, TOKEN, TOKENIZE_FULLTEXT/SUBSTRING/NGRAMS/NUMBER/BOOL/JSON, TOKENLIST_CONCAT, DEBUG_TOKENLIST), TOKENLIST type, HIDDEN columns, named argument syntax (`dialect => 'words'`), CREATE/DROP SEARCH INDEX DDL (no-op), 46 new integration tests |
| 1.0.12 | Window functions (NTILE, PERCENT_RANK, CUME_DIST, NTH_VALUE), TABLESAMPLE, INTERVAL type, Row Deletion Policies || 1.0.10 | GCP function parity push: ADDDATE/SUBDATE aliases, SPLIT_SUBSTR, BIT_REVERSE, IS_FIRST window function, JSON_VALUE_ARRAY, JSON_ARRAY_APPEND, JSON_ARRAY_INSERT, JSON_CONTAINS, JSON_REMOVE, SAFE_TO_JSON, typed array converters (FLOAT64_ARRAY, INT64_ARRAY, BOOL_ARRAY, STRING_ARRAY, FLOAT32_ARRAY), NET.IP_NET_MASK, NET.IP_TRUNC, NET.IPV4_FROM_INT64, NET.IPV4_TO_INT64, 57 new integration tests |
| 1.0.9 | Bug fixes, change streams, additional test coverage || 1.0.8 | Major feature parity push: QUALIFY clause, generated/default column enforcement, ALTER TABLE ALTER COLUMN/ADD CONSTRAINT/DROP CONSTRAINT/SET ON DELETE, IF EXISTS/IF NOT EXISTS for CREATE/DROP TABLE/INDEX, JSON conversion functions (BOOL/INT64/FLOAT64/STRING/LAX_*), trig functions, vector distance, NET.* functions, Base32/Base64, GENERATE_UUID, STDDEV/VARIANCE, ARRAY_IS_DISTINCT, JSON_ARRAY/JSON_OBJECT/JSON_STRIP_NULLS, SAFE. prefix, 64 new integration tests |
| 1.0.7 | Added 50+ SQL functions, SAFE prefix, QUALIFY parser, statistical aggregates |
| 1.0.6 | Bug fixes and test coverage improvements |
| 1.0.5 | Fixed EXTRACT/TIMESTAMP_TRUNC timezone defaults, Go emulator trait tagging, CI workflow fixes |
| 1.0.4 | Tagged 114 Go emulator unsupported tests |
| 1.0.3 | CI database creation fix |
| 1.0.2 | EXTRACT and TIMESTAMP_TRUNC timezone bug fixes |
| 1.0.1 | Initial CI pipeline |
| 1.0.0 | Initial stable release |

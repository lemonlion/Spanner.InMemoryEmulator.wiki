# Feature Comparison

> **Applies to**: Spanner.InMemoryEmulator v1.0.19+

## In-Memory Emulator vs Docker Emulator vs Cloud Spanner

| Feature | In-Memory Emulator | Docker (Go) Emulator | Cloud Spanner |
|---------|-------------------|----------------------|---------------|
| **Startup time** | ~1ms | 5–15s | N/A (always on) |
| **Dependencies** | None | Docker Desktop | GCP account |
| **Cost** | Free | Free | Pay per use |
| **CI suitability** | Excellent | Requires Docker | Requires GCP credentials |
| **Reliability** | Deterministic | Occasional crashes | High (SLA) |
| **Thread safety** | Full (in-process) | N/A (separate process) | N/A (network) |
| **Fault injection** | Built-in (4 factory methods + custom lambda) | ❌ Not available | ❌ Not available |
| **Request logging** | Built-in (RequestLog + SqlLog) | ❌ Not available | Cloud Logging |
| **Observer callbacks** | Built-in (OnRequestReceived + OnResponseSent) | ❌ Not available | ❌ Not available |
| **State persistence** | Export/Import JSON, auto-persist | ❌ In-memory only (lost on restart) | Managed |
| **Multiple databases** | ✅ Supported | ✅ Supported | ✅ Supported |
| **PostgreSQL dialect** | ❌ GoogleSQL only | ✅ Supported | ✅ Supported |
| **Consistency** | Always serializable | Emulated (exclusive locking) | TrueTime-based, all levels |

---

## Detailed Feature Parity

Legend:
- ✅ = Full support
- ⚠️ = Partial support (details in Notes)
- ❌ = Not supported
- 🔲 = Planned

### gRPC API (Spanner v1)

| Feature | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|---------|:---:|:---:|:---:|----------------|
| **CreateSession** | ✅ | ✅ | ✅ | |
| **BatchCreateSessions** | ✅ | ✅ | ✅ | |
| **GetSession** | ✅ | ✅ | ✅ | |
| **ListSessions** | ✅ | ✅ | ✅ | Go: No label filtering |
| **DeleteSession** | ✅ | ✅ | ✅ | |
| **Multiplexed sessions** | ✅ | ✅ | ✅ | |
| **ExecuteSql** | ✅ | ✅ | ✅ | |
| **ExecuteStreamingSql** | ✅ | ✅ | ✅ | In-Memory: returns result in single chunk |
| **ExecuteBatchDml** | ✅ | ✅ | ✅ | |
| **Read** | ✅ | ✅ | ✅ | |
| **StreamingRead** | ✅ | ✅ | ✅ | In-Memory: returns result in single chunk |
| **BeginTransaction** | ✅ | ✅ | ✅ | |
| **Commit** | ✅ | ✅ | ✅ | |
| **Rollback** | ✅ | ✅ | ✅ | |
| **PartitionQuery** | ✅ | ✅ | ✅ | In-Memory: stub — returns single partition (echoes transaction) |
| **PartitionRead** | ✅ | ✅ | ✅ | In-Memory: stub — returns single partition (echoes transaction) |
| **BatchWrite** | ✅ | ✅ | ✅ | |
| **Query mode PLAN/PROFILE** | ✅ | ⚠️ | ✅ | Go: returns empty plan; In-Memory: returns empty plan + stats |

### Admin API (Database)

| Feature | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|---------|:---:|:---:|:---:|----------------|
| **CreateDatabase** | ✅ | ✅ | ✅ | |
| **UpdateDatabaseDdl** | ✅ | ✅ | ✅ | |
| **GetDatabase** | ✅ | ✅ | ✅ | |
| **ListDatabases** | ✅ | ✅ | ✅ | |
| **DropDatabase** | ✅ | ✅ | ✅ | |
| **GetDatabaseDdl** | ✅ | ✅ | ✅ | |
| **Backup / Restore** | ❌ | ❌ | ✅ | Neither emulator supports backups |
| **IAM (Get/Set/Test)** | ❌ | ❌ | ✅ | Neither emulator supports IAM |

### Admin API (Instance)

| Feature | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|---------|:---:|:---:|:---:|----------------|
| **CreateInstance** | ✅ | ✅ | ✅ | |
| **GetInstance** | ✅ | ✅ | ✅ | |
| **ListInstances** | ✅ | ✅ | ✅ | Go: no label filtering |
| **UpdateInstance** | ✅ | ✅ | ✅ | |
| **DeleteInstance** | ✅ | ✅ | ✅ | |

### DDL — Schema

| Feature | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|---------|:---:|:---:|:---:|----------------|
| **CREATE TABLE** | ✅ | ✅ | ✅ | |
| ↳ NOT NULL constraints | ✅ | ✅ | ✅ | |
| ↳ DEFAULT expressions | ✅ | ✅ | ✅ | |
| ↳ Generated columns (stored) | ✅ | ✅ | ✅ | |
| ↳ ALLOW_COMMIT_TIMESTAMP | ✅ | ✅ | ✅ | |
| ↳ Table interleaving (INTERLEAVE IN PARENT) | ✅ | ✅ | ✅ | |
| ↳ ON DELETE CASCADE/NO ACTION | ✅ | ✅ | ✅ | |
| ↳ IF NOT EXISTS | ✅ | ✅ | ✅ | |
| ↳ Row deletion policies | ✅ | ✅ | ✅ | |
| **ALTER TABLE** | ✅ | ✅ | ✅ | |
| ↳ ADD COLUMN | ✅ | ✅ | ✅ | |
| ↳ DROP COLUMN | ✅ | ✅ | ✅ | |
| ↳ ALTER COLUMN | ✅ | ✅ | ✅ | |
| ↳ ADD/DROP CONSTRAINT | ✅ | ✅ | ✅ | |
| ↳ SET ON DELETE | ✅ | ✅ | ✅ | |
| **DROP TABLE** | ✅ | ✅ | ✅ | |
| **CREATE INDEX** | ✅ | ✅ | ✅ | |
| ↳ UNIQUE indexes | ✅ | ✅ | ✅ | |
| ↳ NULL_FILTERED indexes | ✅ | ✅ | ✅ | |
| ↳ STORING clause | ✅ | ✅ | ✅ | |
| ↳ Interleaved indexes | ✅ | ✅ | ✅ | |
| **DROP INDEX** | ✅ | ✅ | ✅ | |
| **CREATE VIEW / OR REPLACE** | ✅ | ✅ | ✅ | |
| **DROP VIEW** | ✅ | ✅ | ✅ | |
| **CHECK constraints** | ✅ | ✅ | ✅ | |
| **FOREIGN KEY constraints** | ✅ | ✅ | ✅ | |
| ↳ Referential actions (ON DELETE) | ✅ | ✅ | ✅ | |
| **Sequences (CREATE/DROP)** | ✅ | ✅ | ✅ | |
| **CREATE CHANGE STREAM** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **CREATE SEARCH INDEX** | ⚠️ | ⚠️ | ✅ | In-Memory: DDL accepted (no-op); Go: accepts OPTIONS but no action |
| **Named schemas (CREATE SCHEMA)** | ❌ | ❌ | ✅ | Neither emulator |
| **CREATE MODEL (Spanner AI)** | ❌ | ❌ | ✅ | Neither emulator |
| **Spanner Graph (CREATE PROPERTY GRAPH)** | ⚠️ | ❌ | ✅ | In-Memory: DDL accepted (no-op, no graph query semantics) |

### DML

| Feature | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|---------|:---:|:---:|:---:|----------------|
| **INSERT** | ✅ | ✅ | ✅ | |
| **UPDATE** | ✅ | ✅ | ✅ | |
| **DELETE** | ✅ | ✅ | ✅ | |
| **INSERT OR UPDATE** | ✅ | ✅ | ✅ | |
| **INSERT OR IGNORE** | ✅ | ✅ | ✅ | |
| **REPLACE** | ✅ | ✅ | ✅ | |
| **THEN RETURN clause** | ✅ | ❌ | ✅ | Go emulator does not support THEN RETURN |
| **Batch DML** | ✅ | ✅ | ✅ | |
| **Partitioned DML** | ✅ | ✅ | ✅ | Go: doesn't verify partitionability |

### Mutations

| Feature | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|---------|:---:|:---:|:---:|----------------|
| **Insert** | ✅ | ✅ | ✅ | |
| **Update** | ✅ | ✅ | ✅ | |
| **InsertOrUpdate** | ✅ | ✅ | ✅ | |
| **Replace** | ✅ | ✅ | ✅ | |
| **Delete (by key)** | ✅ | ✅ | ✅ | |
| **Delete (by key range)** | ✅ | ✅ | ✅ | |
| **Commit timestamps** | ✅ | ✅ | ✅ | |

### Transactions

| Feature | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|---------|:---:|:---:|:---:|----------------|
| **Read-write transactions** | ✅ | ✅ | ✅ | Go: exclusive lock (one at a time) |
| **Read-only transactions** | ✅ | ✅ | ✅ | |
| **Single-use transactions** | ✅ | ✅ | ✅ | |
| **Partitioned DML transactions** | ✅ | ✅ | ✅ | |
| **Transaction rollback + undo** | ✅ | ✅ | ✅ | |
| **Stale reads (exact staleness)** | ✅ | ✅ | ✅ | In-Memory: accepts params, returns current data (no MVCC) |
| **Stale reads (max staleness)** | ✅ | ✅ | ✅ | In-Memory: accepts params, returns current data (no MVCC) |
| **Stale reads (min read timestamp)** | ✅ | ✅ | ✅ | In-Memory: accepts params, returns current data (no MVCC) |
| **MVCC / snapshot isolation** | ❌ | ❌ | ✅ | Neither emulator implements true MVCC |

### Type System

| Type | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|------|:---:|:---:|:---:|----------------|
| **BOOL** | ✅ | ✅ | ✅ | |
| **INT64** | ✅ | ✅ | ✅ | |
| **FLOAT32** | ✅ | ✅ | ✅ | |
| **FLOAT64** | ✅ | ✅ | ✅ | |
| **NUMERIC** | ✅ | ✅ | ✅ | |
| **STRING** | ✅ | ✅ | ✅ | |
| **BYTES** | ✅ | ✅ | ✅ | |
| **DATE** | ✅ | ✅ | ✅ | |
| **TIMESTAMP** | ✅ | ✅ | ✅ | |
| **JSON** | ✅ | ✅ | ✅ | |
| **ARRAY\<T>** | ✅ | ✅ | ✅ | |
| **STRUCT** | ✅ | ✅ | ✅ | |
| **PROTO** | ✅ | ❌ | ✅ | In-Memory: DDL, column types with FQN, base64 encoding (no proto descriptors) |
| **ENUM** (proto-based) | ✅ | ❌ | ✅ | In-Memory: DDL, column types with FQN, string encoding (no proto descriptors) |
| **INTERVAL** | ✅ | ✅ | ✅ | |
| **TOKENLIST** | ⚠️ | ✅ | ✅ | In-Memory: approximate (case-insensitive word tokenization) |
| **UUID** | ✅ | ❌ | ✅ | Go emulator: not supported |

### SQL — Query Clauses

| Clause | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|--------|:---:|:---:|:---:|----------------|
| **SELECT / DISTINCT** | ✅ | ✅ | ✅ | |
| **FROM** | ✅ | ✅ | ✅ | |
| **WHERE** | ✅ | ✅ | ✅ | |
| **JOIN (INNER, LEFT, RIGHT, CROSS, FULL)** | ✅ | ✅ | ✅ | |
| **GROUP BY / HAVING** | ✅ | ✅ | ✅ | |
| **ORDER BY** | ✅ | ✅ | ✅ | |
| **LIMIT / OFFSET** | ✅ | ✅ | ✅ | |
| **WITH (CTEs)** | ✅ | ✅ | ✅ | |
| **UNION / INTERSECT / EXCEPT** | ✅ | ✅ | ✅ | |
| **UNNEST** | ✅ | ✅ | ✅ | |
| **Subqueries (scalar, EXISTS, IN, ARRAY)** | ✅ | ✅ | ✅ | |
| **Correlated subqueries** | ✅ | ✅ | ✅ | |
| **QUALIFY** | ✅ | ❌ | ✅ | Go emulator does not support QUALIFY |
| **TABLESAMPLE** | ✅ | ✅ | ✅ | |
| **Query hints (@{...})** | ⚠️ | ✅ | ✅ | In-Memory: parsed and ignored (no optimizer) |
| **Parameterized queries** | ✅ | ✅ | ✅ | |
| **STRUCT constructors** | ✅ | ✅ | ✅ | |

### SQL — String Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **BYTE_LENGTH** | ✅ | ✅ | ✅ | |
| **CHAR_LENGTH / CHARACTER_LENGTH** | ✅ | ✅ | ✅ | |
| **CODE_POINTS_TO_BYTES** | ✅ | ✅ | ✅ | |
| **CODE_POINTS_TO_STRING** | ✅ | ✅ | ✅ | |
| **CONCAT** | ✅ | ✅ | ✅ | |
| **ENDS_WITH** | ✅ | ✅ | ✅ | |
| **FORMAT** | ✅ | ✅ | ✅ | |
| **FROM_BASE32** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **FROM_BASE64** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **FROM_HEX** | ✅ | ✅ | ✅ | |
| **LCASE** | ✅ | ✅ | ✅ | Alias for LOWER |
| **LENGTH** | ✅ | ✅ | ✅ | |
| **LOWER** | ✅ | ✅ | ✅ | |
| **LPAD** | ✅ | ✅ | ✅ | |
| **LTRIM** | ✅ | ✅ | ✅ | |
| **NORMALIZE** | ✅ | ✅ | ✅ | |
| **NORMALIZE_AND_CASEFOLD** | ✅ | ✅ | ✅ | |
| **OCTET_LENGTH** | ✅ | ✅ | ✅ | |
| **REGEXP_CONTAINS** | ✅ | ✅ | ✅ | |
| **REGEXP_EXTRACT** | ✅ | ✅ | ✅ | |
| **REGEXP_EXTRACT_ALL** | ✅ | ✅ | ✅ | |
| **REGEXP_REPLACE** | ✅ | ✅ | ✅ | |
| **REPEAT** | ✅ | ✅ | ✅ | |
| **REPLACE** | ✅ | ✅ | ✅ | |
| **REVERSE** | ✅ | ✅ | ✅ | |
| **RPAD** | ✅ | ✅ | ✅ | |
| **RTRIM** | ✅ | ✅ | ✅ | |
| **SAFE_CONVERT_BYTES_TO_STRING** | ✅ | ✅ | ✅ | |
| **SOUNDEX** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **SPLIT** | ✅ | ✅ | ✅ | |
| **SPLIT_SUBSTR** | ✅ | ❌ | ✅ | Go emulator: "Unsupported built-in function" |
| **STARTS_WITH** | ✅ | ✅ | ✅ | |
| **STRPOS** | ✅ | ✅ | ✅ | |
| **SUBSTR / SUBSTRING** | ✅ | ✅ | ✅ | |
| **TO_BASE32** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **TO_BASE64** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **TO_CODE_POINTS** | ✅ | ✅ | ✅ | |
| **TO_HEX** | ✅ | ✅ | ✅ | |
| **TRIM** | ✅ | ✅ | ✅ | |
| **UCASE** | ✅ | ✅ | ✅ | Alias for UPPER |
| **UPPER** | ✅ | ✅ | ✅ | |
| **LEFT** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **RIGHT** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **ASCII** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **CHR** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **UNICODE** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **INITCAP** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **INSTR** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **TRANSLATE** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **REGEXP_INSTR** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **CONTAINS_SUBSTR** | ✅ | ✅ | ✅ | |

### SQL — Math Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **ABS** | ✅ | ✅ | ✅ | |
| **ACOS** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **ACOSH** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **ASIN** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **ASINH** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **ATAN** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **ATAN2** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **ATANH** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **BIT_COUNT** | ✅ | ✅ | ✅ | |
| **BIT_REVERSE** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **CEIL / CEILING** | ✅ | ✅ | ✅ | |
| **COS** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **COSH** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **DIV** | ✅ | ✅ | ✅ | |
| **EXP** | ✅ | ✅ | ✅ | |
| **FLOOR** | ✅ | ✅ | ✅ | |
| **GREATEST** | ✅ | ✅ | ✅ | |
| **IEEE_DIVIDE** | ✅ | ✅ | ✅ | |
| **IS_INF** | ✅ | ✅ | ✅ | |
| **IS_NAN** | ✅ | ✅ | ✅ | |
| **LEAST** | ✅ | ✅ | ✅ | |
| **LN** | ✅ | ✅ | ✅ | |
| **LOG** | ✅ | ✅ | ✅ | |
| **LOG10** | ✅ | ✅ | ✅ | |
| **MOD** | ✅ | ✅ | ✅ | |
| **POW / POWER** | ✅ | ✅ | ✅ | |
| **ROUND** | ✅ | ✅ | ✅ | |
| **SAFE_ADD** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **SAFE_DIVIDE** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **SAFE_MULTIPLY** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **SAFE_NEGATE** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **SAFE_SUBTRACT** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **SIGN** | ✅ | ✅ | ✅ | |
| **SIN** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **SINH** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **SQRT** | ✅ | ✅ | ✅ | |
| **TAN** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **TANH** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **TRUNC** | ✅ | ✅ | ✅ | |
| **RAND** | ✅ | ✅ | ✅ | |
| **RANGE_BUCKET** | ✅ | ❌ | ✅ | Go emulator: not supported |

### SQL — Date/Time Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **CURRENT_DATE** | ✅ | ✅ | ✅ | |
| **CURRENT_TIMESTAMP** | ✅ | ✅ | ✅ | |
| **DATE()** | ✅ | ✅ | ✅ | |
| **DATE_ADD** | ✅ | ✅ | ✅ | |
| **DATE_DIFF** | ✅ | ✅ | ✅ | |
| **DATE_FROM_UNIX_DATE** | ✅ | ✅ | ✅ | |
| **DATE_SUB** | ✅ | ✅ | ✅ | |
| **DATE_TRUNC** | ✅ | ✅ | ✅ | |
| **EXTRACT** | ✅ | ✅ | ✅ | |
| **FORMAT_DATE** | ✅ | ✅ | ✅ | |
| **FORMAT_TIMESTAMP** | ✅ | ✅ | ✅ | |
| **PARSE_DATE** | ✅ | ✅ | ✅ | |
| **PARSE_TIMESTAMP** | ✅ | ✅ | ✅ | |
| **TIMESTAMP()** | ✅ | ✅ | ✅ | |
| **TIMESTAMP_ADD** | ✅ | ✅ | ✅ | |
| **TIMESTAMP_DIFF** | ✅ | ✅ | ✅ | |
| **TIMESTAMP_MICROS** | ✅ | ✅ | ✅ | |
| **TIMESTAMP_MILLIS** | ✅ | ✅ | ✅ | |
| **TIMESTAMP_SECONDS** | ✅ | ✅ | ✅ | |
| **TIMESTAMP_SUB** | ✅ | ✅ | ✅ | |
| **TIMESTAMP_TRUNC** | ✅ | ✅ | ✅ | |
| **UNIX_DATE** | ✅ | ✅ | ✅ | |
| **UNIX_MICROS** | ✅ | ✅ | ✅ | |
| **UNIX_MILLIS** | ✅ | ✅ | ✅ | |
| **UNIX_SECONDS** | ✅ | ✅ | ✅ | |
| **GENERATE_DATE_ARRAY** | ✅ | ✅ | ✅ | |
| **GENERATE_TIMESTAMP_ARRAY** | ✅ | ✅ | ✅ | |
| **PENDING_COMMIT_TIMESTAMP** | ✅ | ✅ | ✅ | |
| **ADDDATE** | ✅ | ❌ | ✅ | Go emulator: "Function not found" |
| **SUBDATE** | ✅ | ❌ | ✅ | Go emulator: "Function not found" |
| **MAKE_INTERVAL** | ✅ | ✅ | ✅ | |
| **JUSTIFY_DAYS** | ✅ | ✅ | ✅ | |
| **JUSTIFY_HOURS** | ✅ | ✅ | ✅ | |
| **JUSTIFY_INTERVAL** | ✅ | ✅ | ✅ | |
| **STRING(Timestamp)** | ✅ | ✅ | ✅ | |

### SQL — Aggregate Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **ANY_VALUE** | ✅ | ✅ | ✅ | |
| **ARRAY_AGG** | ✅ | ✅ | ✅ | |
| **ARRAY_CONCAT_AGG** | ✅ | ✅ | ✅ | |
| **AVG** | ✅ | ✅ | ✅ | |
| **BIT_AND** | ✅ | ✅ | ✅ | |
| **BIT_OR** | ✅ | ✅ | ✅ | |
| **BIT_XOR** | ✅ | ✅ | ✅ | |
| **COUNT / COUNT(*)** | ✅ | ✅ | ✅ | |
| **COUNTIF** | ✅ | ✅ | ✅ | |
| **LOGICAL_AND** | ✅ | ✅ | ✅ | |
| **LOGICAL_OR** | ✅ | ✅ | ✅ | |
| **MAX** | ✅ | ✅ | ✅ | |
| **MIN** | ✅ | ✅ | ✅ | |
| **STRING_AGG** | ✅ | ✅ | ✅ | |
| **SUM** | ✅ | ✅ | ✅ | |
| **STDDEV / STDDEV_SAMP** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **VAR_SAMP / VARIANCE** | ✅ | ❌ | ✅ | Go emulator: not supported |

### SQL — Window / Numbering Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **ROW_NUMBER** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **RANK** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **DENSE_RANK** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **LAG** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **LEAD** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **FIRST_VALUE** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **LAST_VALUE** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **NTH_VALUE** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **IS_FIRST** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **Aggregate OVER (SUM, AVG, etc.)** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **NTILE** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **PERCENT_RANK** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **CUME_DIST** | ✅ | ❌ | ✅ | Go emulator: not supported |

### SQL — Array Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **ARRAY_CONCAT** | ✅ | ✅ | ✅ | |
| **ARRAY_FILTER** | ✅ | ✅ | ✅ | |
| **ARRAY_FIRST** | ✅ | ✅ | ✅ | |
| **ARRAY_INCLUDES** | ✅ | ✅ | ✅ | |
| **ARRAY_INCLUDES_ALL** | ✅ | ✅ | ✅ | |
| **ARRAY_INCLUDES_ANY** | ✅ | ✅ | ✅ | |
| **ARRAY_IS_DISTINCT** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **ARRAY_LAST** | ✅ | ✅ | ✅ | |
| **ARRAY_LENGTH** | ✅ | ✅ | ✅ | |
| **ARRAY_MAX** | ✅ | ✅ | ✅ | |
| **ARRAY_MIN** | ✅ | ✅ | ✅ | |
| **ARRAY_REVERSE** | ✅ | ✅ | ✅ | |
| **ARRAY_SLICE** | ✅ | ✅ | ✅ | |
| **ARRAY_SUM** | ✅ | ✅ | ✅ | |
| **ARRAY_AVG** | ✅ | ✅ | ✅ | |
| **ARRAY_TO_STRING** | ✅ | ✅ | ✅ | |
| **ARRAY_TRANSFORM** | ✅ | ✅ | ✅ | |
| **GENERATE_ARRAY** | ✅ | ✅ | ✅ | |

### SQL — JSON Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **JSON_VALUE** | ✅ | ✅ | ✅ | |
| **JSON_QUERY** | ✅ | ✅ | ✅ | |
| **JSON_QUERY_ARRAY** | ✅ | ✅ | ✅ | |
| **JSON_VALUE_ARRAY** | ✅ | ✅ | ✅ | |
| **JSON_TYPE** | ✅ | ✅ | ✅ | |
| **JSON_KEYS** | ✅ | ✅ | ✅ | |
| **JSON_ARRAY** | ✅ | ✅ | ✅ | |
| **JSON_OBJECT** | ✅ | ✅ | ✅ | |
| **JSON_SET** | ✅ | ✅ | ✅ | |
| **JSON_STRIP_NULLS** | ✅ | ✅ | ✅ | |
| **JSON_ARRAY_APPEND** | ✅ | ✅ | ✅ | |
| **JSON_ARRAY_INSERT** | ✅ | ✅ | ✅ | |
| **JSON_CONTAINS** | ✅ | ✅ | ✅ | |
| **JSON_REMOVE** | ✅ | ✅ | ✅ | |
| **TO_JSON** | ✅ | ✅ | ✅ | |
| **TO_JSON_STRING** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **SAFE_TO_JSON** | ✅ | ⚠️ | ✅ | Go emulator: SAFE_TO_JSON(NULL) returns "null" not SQL NULL |
| **PARSE_JSON** | ✅ | ✅ | ✅ | |
| **BOOL (JSON→SQL)** | ✅ | ✅ | ✅ | |
| **INT64 (JSON→SQL)** | ✅ | ✅ | ✅ | |
| **INT32 (JSON→SQL)** | ✅ | ✅ | ✅ | |
| **FLOAT64 (JSON→SQL)** | ✅ | ✅ | ✅ | |
| **FLOAT32 (JSON→SQL)** | ✅ | ✅ | ✅ | |
| **STRING (JSON→SQL)** | ✅ | ✅ | ✅ | |
| **LAX_BOOL** | ✅ | ✅ | ✅ | |
| **LAX_INT64** | ✅ | ✅ | ✅ | |
| **LAX_INT32** | ✅ | ✅ | ✅ | |
| **LAX_FLOAT64** | ✅ | ✅ | ✅ | |
| **LAX_FLOAT32** | ✅ | ✅ | ✅ | |
| **LAX_STRING** | ✅ | ✅ | ✅ | |
| **BOOL_ARRAY** | ✅ | ✅ | ✅ | |
| **INT64_ARRAY** | ✅ | ✅ | ✅ | |
| **FLOAT64_ARRAY** | ✅ | ✅ | ✅ | |
| **FLOAT32_ARRAY** | ✅ | ✅ | ✅ | |
| **STRING_ARRAY** | ✅ | ⚠️ | ✅ | Go emulator: rejects null elements in array |

### SQL — Hash Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **SHA1** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **SHA256** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **SHA512** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **MD5** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **FARM_FINGERPRINT** | ✅ | ❌ | ✅ | Go emulator: not supported |

### SQL — NET Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **NET.HOST** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **NET.PUBLIC_SUFFIX** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **NET.REG_DOMAIN** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **NET.IP_FROM_STRING** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **NET.IP_TO_STRING** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **NET.SAFE_IP_FROM_STRING** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **NET.IP_NET_MASK** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **NET.IP_TRUNC** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **NET.IPV4_FROM_INT64** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **NET.IPV4_TO_INT64** | ✅ | ❌ | ✅ | Go emulator: not supported |

### SQL — Vector / Distance Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **COSINE_DISTANCE** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **EUCLIDEAN_DISTANCE** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **DOT_PRODUCT** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **APPROX_COSINE_DISTANCE** | ✅¹ | ❌ | ✅ | Go emulator: not supported. ¹Computes exact (brute-force) result; `options` arg accepted but ignored |
| **APPROX_EUCLIDEAN_DISTANCE** | ✅¹ | ❌ | ✅ | Go emulator: not supported. ¹Computes exact (brute-force) result; `options` arg accepted but ignored |
| **APPROX_DOT_PRODUCT** | ✅¹ | ❌ | ✅ | Go emulator: not supported. ¹Computes exact (brute-force) result; `options` arg accepted but ignored |

### SQL — Conversion & Encoding Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **CAST** | ✅ | ✅ | ✅ | |
| **SAFE_CAST** | ✅ | ✅ | ✅ | |
| **TO_BASE64** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **FROM_BASE64** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **TO_BASE32** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **FROM_BASE32** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **TO_HEX** | ✅ | ✅ | ✅ | |
| **FROM_HEX** | ✅ | ✅ | ✅ | |
| **TO_CODE_POINTS** | ✅ | ✅ | ✅ | |
| **CODE_POINTS_TO_STRING** | ✅ | ✅ | ✅ | |
| **CODE_POINTS_TO_BYTES** | ✅ | ✅ | ✅ | |

### SQL — Conditional / Utility Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **COALESCE** | ✅ | ✅ | ✅ | |
| **IF** | ✅ | ✅ | ✅ | |
| **IFNULL** | ✅ | ✅ | ✅ | |
| **NULLIF** | ✅ | ✅ | ✅ | |
| **CASE** | ✅ | ✅ | ✅ | |
| **ERROR** | ✅ | ✅ | ✅ | |
| **GENERATE_UUID** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **NEW_UUID** (returns UUID type) | ✅ | ❌ | ✅ | Go emulator: not supported |

### SQL — Sequence Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **GET_NEXT_SEQUENCE_VALUE** | ✅ | ✅ | ✅ | |
| **GET_INTERNAL_SEQUENCE_STATE** | ✅ | ✅ | ✅ | |

### SQL — Full-Text Search Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **SEARCH** | ⚠️ | ⚠️ | ✅ | In-Memory: approximate (rquery/words/words_phrase dialects); Go: partial |
| **SEARCH_SUBSTRING** | ⚠️ | ⚠️ | ✅ | In-Memory: approximate (substring match with relative_search_type); Go: partial |
| **SEARCH_NGRAMS** | ⚠️ | ⚠️ | ✅ | In-Memory: approximate (n-gram fuzzy match); Go: partial |
| **SCORE** | ⚠️ | ⚠️ | ✅ | In-Memory: approximate (TF + bigram bonus); Go: accepts `options` but ignores it |
| **SCORE_NGRAMS** | ⚠️ | ⚠️ | ✅ | In-Memory: approximate (Jaccard trigram coefficient); Go: partial |
| **SNIPPET** | ⚠️ | ❌ | ✅ | In-Memory: approximate (JSON with highlights); Go: not supported |
| **TOKEN** | ⚠️ | ⚠️ | ✅ | In-Memory: exact-match tokenization; Go: partial |
| **TOKENIZE_FULLTEXT** | ⚠️ | ⚠️ | ✅ | In-Memory: case-insensitive word splitting; Go: limited content_type/token_category |
| **TOKENIZE_SUBSTRING** | ⚠️ | ⚠️ | ✅ | In-Memory: word-based n-gram generation; Go: limited parameter handling |
| **TOKENIZE_NGRAMS** | ⚠️ | ⚠️ | ✅ | In-Memory: raw-text n-gram generation; Go: limited parameter handling |
| **TOKENIZE_NUMBER** | ⚠️ | ⚠️ | ✅ | In-Memory: equality-only (no range queries); Go: partial |
| **TOKENIZE_BOOL** | ⚠️ | ⚠️ | ✅ | In-Memory: y/n token; Go: partial |
| **TOKENIZE_JSON** | ⚠️ | ❌ | ✅ | In-Memory: flattened path=value tokens; Go: not supported |
| **TOKENLIST_CONCAT** | ⚠️ | ⚠️ | ✅ | In-Memory: merges token sets; Go: partial |
| **DEBUG_TOKENLIST** | ⚠️ | ❌ | ✅ | In-Memory: comma-separated token list; Go: not supported |

### SQL — Spanner AI Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **ML.PREDICT** | ❌ | ❌ | ✅ | Neither emulator |
| **AI.CLASSIFY** | ❌ | ❌ | ✅ | Neither emulator |
| **AI.IF** | ❌ | ❌ | ✅ | Neither emulator |
| **AI.SCORE** | ❌ | ❌ | ✅ | Neither emulator |

### SQL — Compression Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **ZSTD_COMPRESS** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **ZSTD_DECOMPRESS_TO_BYTES** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **ZSTD_DECOMPRESS_TO_STRING** | ✅ | ❌ | ✅ | Go emulator: not supported |

### SQL — Graph Functions

| Function | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|----------|:---:|:---:|:---:|----------------|
| **EDGES, NODES, PATH, PATH_FIRST, PATH_LAST, PATH_LENGTH** | ❌ | ❌ | ✅ | Neither emulator |
| **IS_ACYCLIC, IS_SIMPLE, IS_TRAIL** | ❌ | ❌ | ✅ | Neither emulator |
| **ELEMENT_ID, ELEMENT_DEFINITION_NAME, LABELS, PROPERTY_NAMES** | ❌ | ❌ | ✅ | Neither emulator |
| **SOURCE_NODE_ID, DESTINATION_NODE_ID** | ❌ | ❌ | ✅ | Neither emulator |

### INFORMATION_SCHEMA

| Virtual Table | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|---------------|:---:|:---:|:---:|----------------|
| **TABLES** | ✅ | ✅ | ✅ | |
| **COLUMNS** | ✅ | ✅ | ✅ | |
| **INDEXES** | ✅ | ✅ | ✅ | |
| **INDEX_COLUMNS** | ✅ | ✅ | ✅ | |
| **TABLE_CONSTRAINTS** | ✅ | ✅ | ✅ | |
| **CONSTRAINT_COLUMN_USAGE** | ✅ | ✅ | ✅ | |
| **REFERENTIAL_CONSTRAINTS** | ✅ | ✅ | ✅ | |
| **CHECK_CONSTRAINTS** | ✅ | ✅ | ✅ | |
| **SCHEMATA** | ✅ | ✅ | ✅ | |
| **VIEWS** | ✅ | ✅ | ✅ | |
| **SEQUENCES** | ✅ | ✅ | ✅ | |
| **SEQUENCE_OPTIONS** | ✅ | ✅ | ✅ | |
| **COLUMN_OPTIONS** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **KEY_COLUMN_USAGE** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **DATABASE_OPTIONS** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **CONSTRAINT_TABLE_USAGE** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **CHANGE_STREAMS** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **CHANGE_STREAM_TABLES** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **CHANGE_STREAM_COLUMNS** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **CHANGE_STREAM_OPTIONS** | ✅ | ❌ | ✅ | Go emulator: not supported |
| **SPANNER_SYS (runtime stats)** | ❌ | ❌ | ✅ | Neither emulator |

### Advanced Features

| Feature | In-Memory | Go Emulator | Cloud Spanner | What's Missing |
|---------|:---:|:---:|:---:|----------------|
| **Change streams** | ⚠️ | ⚠️ | ✅ | In-Memory: DDL + INFORMATION_SCHEMA (no data recording/TVF); Go: limited read support only |
| **Stale reads** | ✅ | ✅ | ✅ | In-Memory: params accepted, returns current data (no MVCC) |
| **Point-in-time recovery (PITR)** | ❌ | ❌ | ✅ | Neither emulator |
| **Spanner Graph** | ⚠️ | ❌ | ✅ | In-Memory: DDL accepted (no-op, no graph query semantics) |
| **Full-text search indexes** | ⚠️ | ⚠️ | ✅ | In-Memory: DDL accepted (no-op), HIDDEN columns, named args; Go: partial support |
| **Row deletion policies** | ⚠️ | ✅ | ✅ | In-Memory: DDL accepted, not enforced |
| **PostgreSQL dialect** | ❌ | ✅ | ✅ | In-Memory: GoogleSQL only |
| **TLS / HTTPS** | ❌ | ❌ | ✅ | Neither emulator |
| **IAM / Permissions / Roles** | ❌ | ❌ | ✅ | Neither emulator |
| **Audit logging** | ❌ | ❌ | ✅ | Neither emulator |
| **Backup / Restore** | ❌ | ❌ | ✅ | Neither emulator |
| **Request / Transaction tags** | ❌ | ❌ | ✅ | Neither emulator |
| **Fine-grained access control** | ❌ | ❌ | ✅ | Neither emulator |
| **Customer-managed encryption (CMEK)** | ❌ | ❌ | ✅ | Neither emulator |
| **Fault injection** | ✅ | ❌ | ❌ | In-Memory exclusive feature |
| **Request/SQL logging** | ✅ | ❌ | ❌ | In-Memory exclusive feature |
| **Observer callbacks** | ✅ | ❌ | ❌ | In-Memory exclusive feature |
| **State persistence (export/import)** | ✅ | ❌ | ❌ | In-Memory exclusive feature |

---

## Summary Scorecard

> Counts based on the detailed tables above. "Applicable" excludes features that are Cloud Spanner–only infrastructure (IAM, TLS, audit logging, CMEK, backups, etc.) and are not expected in any emulator.

| | In-Memory Emulator | Go (Docker) Emulator |
|---|:---:|:---:|
| **Functions supported (of ~185 applicable)** | ~180 | ~95 |
| **Window functions** | 13 of 13 | 0 of 13 |
| **THEN RETURN** | ✅ | ❌ |
| **QUALIFY clause** | ✅ | ❌ |
| **Hash functions** | 5 of 5 | 0 of 5 |
| **NET functions** | 10 of 10 | 0 of 10 |
| **Vector functions** | 6 of 6 | 0 of 6 |
| **Full-text search** | 15 of 15 (approximate) | ~10 of 15 (partial) |
| **INFORMATION_SCHEMA tables** | 20 of 22+ | 12 of 22+ |
| **Admin API (Database + Instance)** | ✅ | ✅ |
| **Stale reads** | ✅ | ✅ |
| **Change streams** | ⚠️ | ⚠️ |
| **PostgreSQL dialect** | ❌ | ✅ |
| **INTERVAL type** | ✅ | ✅ |
| **Row deletion policies** | ⚠️ | ✅ |
| **Fault injection** | ✅ | ❌ |
| **Request/SQL logging** | ✅ | ❌ |
| **Observer callbacks** | ✅ | ❌ |
| **State persistence** | ✅ | ❌ |

---

## When to Use Each

### In-Memory Emulator

- Unit tests and integration tests in CI
- Local development without Docker
- Testing retry logic via fault injection
- Fast feedback loops (~1ms startup)
- Deterministic, reproducible test runs
- No external dependencies
- When you need query-level testing (180+ SQL functions)

### Docker (Go) Emulator

- Parity verification (ensure in-memory matches real behavior)
- Testing features not yet in the in-memory emulator (change stream data recording/TVF)
- Testing PostgreSQL dialect compatibility
- End-to-end testing with multiple services

### Cloud Spanner

- Final acceptance testing
- Performance benchmarking
- Testing with production-like data volumes
- Verifying TrueTime-dependent behavior
- Testing security features (IAM, CMEK, fine-grained access)
- Full-text search and Spanner AI features

## See Also

- [Migration Guide](Migration-Guide) — How to switch from Docker to in-memory
- [Known Limitations](Known-Limitations) — What the in-memory emulator doesn't support
- [Features](Features) — Full feature matrix

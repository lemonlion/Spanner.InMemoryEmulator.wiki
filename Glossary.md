# Glossary

> **Applies to**: Spanner.InMemoryEmulator v1.0.0+

## Spanner-Specific Terms

| Term | Definition |
|------|-----------|
| **Change Stream** | A schema object that tracks data changes (inserts, updates, deletes) to specified tables. Change streams produce change records that can be read using a TVF (table-valued function). |
| **Commit Timestamp** | A server-assigned timestamp recording when a transaction was committed. Columns with `allow_commit_timestamp = true` can receive this value via `PENDING_COMMIT_TIMESTAMP()`. |
| **DML** | Data Manipulation Language. SQL statements that modify data: `INSERT`, `UPDATE`, `DELETE`. In Spanner, DML executes within a transaction and produces a row count. |
| **GoogleSQL** | Spanner's default SQL dialect, based on ZetaSQL (a superset of standard SQL). Contrast with the optional PostgreSQL dialect. |
| **Interleave** | A parent-child table relationship where child rows are physically co-located with their parent row. Created with `INTERLEAVE IN PARENT`. Provides efficient joins on parent-child keys. |
| **Key Range** | A range of primary key values, defined by start and end key + inclusivity. Used in `Delete` mutations and `Read` RPCs to specify which rows to affect. |
| **Key Set** | A collection of individual keys and/or key ranges that identifies a set of rows. Used in `Read` and `Delete` operations. |
| **Multiplexed Session** | A session type (SDK v5.13+) that supports multiple concurrent transactions on a single session. Reduces session pool overhead. |
| **Mutation** | A protobuf-level write operation (Insert, Update, Delete, InsertOrUpdate, Replace). Mutations are batched and applied atomically at commit time. Contrast with DML, which is SQL-based. |
| **Mutation Count** | The number of individual column writes in a transaction. Spanner limits transactions to 80,000 mutations. Each column written counts as one mutation; deletes count as one per row. |
| **Partitioned DML** | A special transaction mode that executes a single DML statement across all partitions in parallel. Used for bulk data changes. Cannot be rolled back. |
| **Property Graph** | A graph model defined over existing tables using `CREATE PROPERTY GRAPH`. Enables graph queries using GQL patterns. |
| **Row Deletion Policy** | A table-level policy that automatically deletes rows older than a specified age, based on a timestamp column. Spanner's equivalent of TTL. |
| **Session** | A server-side resource representing a communication channel between the client and Spanner. Sessions are pooled by the SDK. All operations require a session. |
| **Split** | An internal partition of a table or index. Spanner automatically splits data across nodes for scalability. Not directly visible to users. |
| **Stale Read** | A read operation that uses a past timestamp, potentially returning slightly out-of-date data. Useful for high-throughput read scenarios where perfect freshness isn't needed. |
| **Transaction** | An atomic unit of work. Spanner supports read-write transactions (serializable isolation), read-only transactions (consistent snapshot), and single-use transactions. |
| **TrueTime** | Google's globally synchronized clock system. Provides the foundation for Spanner's external consistency guarantees. Not simulated in the emulator. |

## Emulator-Specific Terms

| Term | Definition |
|------|-----------|
| **Direct API** | The `InMemorySpannerDatabase` class, which provides direct method calls (Insert, ExecuteQuery, etc.) without going through the gRPC pipeline. Simplest integration layer. |
| **FakeSpannerServer** | The in-process gRPC server that implements the Spanner API. Real `SpannerConnection` instances connect to it via localhost. |
| **FakeSpannerService** | The gRPC service implementation (`Spanner.SpannerBase`) that handles incoming RPCs and routes them to the in-memory database. |
| **Fault Injection** | A testing mechanism that allows simulating gRPC errors (ABORTED, UNAVAILABLE, etc.) by providing a delegate on `FakeSpannerService`. |
| **GoEmulatorUnsupported** | A test trait indicating the test passes on the in-memory emulator (and real GCP Spanner) but fails on the official Go-based Docker emulator due to known gaps. |
| **InMemoryOnly** | A test trait indicating the test only runs against the in-memory emulator because it requires internal API access (e.g., `InMemorySpannerStore`, `FaultInjector` internals). |

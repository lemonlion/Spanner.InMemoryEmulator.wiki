# API Reference

> **Applies to**: InMemoryEmulator.Spanner v1.0.0+

## Public Types

### InMemorySpannerDatabase

In-process Spanner database with schema + data. Thread-safe.

| Method | Description |
|--------|-------------|
| `ExecuteDdl(string)` | Execute a DDL statement |
| `ExecuteDdl(params string[])` | Execute multiple DDL statements |
| `Insert(string, IDictionary)` | Insert a row |
| `Update(string, IDictionary)` | Update a row |
| `Delete(string, params object[])` | Delete a row by PK |
| `InsertOrUpdate(string, IDictionary)` | Upsert a row |
| `Replace(string, IDictionary)` | Replace a row |
| `ExecuteQuery(string, IDictionary?)` | Execute a SQL query |
| `ExecuteScalar<T>(string, IDictionary?)` | Execute a scalar query |
| `ExecuteDml(string, IDictionary?)` | Execute a DML statement |
| `GetTableNames()` | List all table names |
| `GetTableDefinition(string)` | Get table schema |
| `ExportState()` | Export state as JSON |
| `ImportState(string)` | Import state from JSON |
| `ClearAllData()` | Remove data, keep schema |
| `ClearAll()` | Remove data and schema |

### FakeSpannerServer

In-process gRPC server implementing the Spanner API.

| Member | Description |
|--------|-------------|
| `Start()` / `StartAsync()` | Start the gRPC server |
| `Stop()` / `StopAsync()` | Stop the server |
| `CreateConnection()` | Create a real SpannerConnection |
| `ConnectionString` | Connection string for manual construction |
| `Port` | Bound port number |
| `Database` | Backing InMemorySpannerDatabase |
| `Service` | FakeSpannerService for fault injection/logging |
| `OnRequestReceived` | Shorthand for `Service.OnRequestReceived` — see [Observer Callbacks](Observer-Callbacks) |
| `OnResponseSent` | Shorthand for `Service.OnResponseSent` — see [Observer Callbacks](Observer-Callbacks) |

### FakeSpannerServerOptions

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `ProjectId` | `string` | `"test-project"` | GCP project ID |
| `InstanceId` | `string` | `"test-instance"` | Spanner instance ID |
| `DatabaseId` | `string` | `"test-db"` | Spanner database ID |

### FakeSpannerService

| Member | Description |
|--------|-------------|
| `FaultInjector` | Delegate for injecting gRPC errors — see [Fault Injection](Fault-Injection) |
| `RequestLog` | All gRPC requests received — see [Request Logging](Request-Logging) |
| `SqlLog` | All SQL statements executed — see [Request Logging](Request-Logging) |
| `ClearLogs()` | Clear all log entries |
| `OnRequestReceived` | Real-time callback before execution — see [Observer Callbacks](Observer-Callbacks) |
| `OnResponseSent` | Real-time callback after execution — see [Observer Callbacks](Observer-Callbacks) |

### ServiceCollectionExtensions

| Method | Description |
|--------|-------------|
| `AddInMemorySpanner(Action<InMemorySpannerOptions>?)` | Register in-memory Spanner with DI |

### InMemorySpannerOptions

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `ProjectId` | `string` | `"test-project"` | GCP project ID |
| `InstanceId` | `string` | `"test-instance"` | Instance ID |
| `DatabaseId` | `string` | `"test-db"` | Database ID |
| `OnServerCreated` | `Action<FakeSpannerServer>?` | `null` | Server creation callback |
| `OnDatabaseCreated` | `Action<InMemorySpannerDatabase>?` | `null` | Database creation callback |
| `StatePersistenceDirectory` | `string?` | `null` | Auto-persist directory |

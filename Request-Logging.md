# Request Logging

> **Applies to**: Spanner.InMemoryEmulator v1.0.0+

## Overview

The emulator automatically logs every gRPC request and SQL statement. These post-hoc collections let you assert on what operations your code performed after a test completes.

| Collection | Records | Contents |
|------------|---------|----------|
| `RequestLog` | `RequestLogEntry` | Every gRPC request (method name, protobuf request, timestamp) |
| `SqlLog` | `SqlLogEntry` | Every SQL statement (SQL text, parameters, transaction ID, timestamp) |

For real-time observation as operations happen, see [Observer Callbacks](Observer-Callbacks).

## RequestLog

Contains every gRPC request received by the emulator:

```csharp
var requests = server.Service.RequestLog;

// Assert a Commit was made
requests.Should().Contain(e => e.MethodName == "Commit");

// Assert ExecuteStreamingSql was called at least once
requests.Should().Contain(e => e.MethodName == "ExecuteStreamingSql");
```

Each `RequestLogEntry` record has:

| Property | Type | Description |
|----------|------|-------------|
| `MethodName` | `string` | The gRPC method name (e.g., `"ExecuteSql"`, `"Commit"`) |
| `Request` | `IMessage` | The full protobuf request message |
| `Timestamp` | `DateTimeOffset` | When the request was received |

### Inspecting Request Details

The `Request` property is the raw protobuf message, so you can cast and inspect:

```csharp
var commits = server.Service.RequestLog
    .Where(e => e.MethodName == "Commit")
    .Select(e => (CommitRequest)e.Request);

foreach (var commit in commits)
{
    Console.WriteLine($"Commit with {commit.Mutations.Count} mutations");
}
```

## SqlLog

Contains every SQL statement executed (both queries and DML):

```csharp
var queries = server.Service.SqlLog;

// Assert a specific INSERT was executed
queries.Should().Contain(e => e.Sql.Contains("INSERT INTO Users"));

// Assert a parameterised query was used
queries.Should().Contain(e => e.Sql.Contains("@userId"));
```

Each `SqlLogEntry` record has:

| Property | Type | Description |
|----------|------|-------------|
| `Sql` | `string` | The SQL statement text |
| `Parameters` | `IReadOnlyDictionary<string, object?>?` | Query parameters (if available) |
| `TransactionId` | `string?` | The transaction ID (if available) |
| `Timestamp` | `DateTimeOffset` | When the statement was executed |

## Clearing Logs

Use `ClearLogs()` between tests or test phases to reset both collections:

```csharp
server.Service.ClearLogs();

// ... perform operations ...

// Only operations after ClearLogs() appear
server.Service.SqlLog.Should().HaveCount(1);
```

## Common Patterns

### Assert Operation Order

```csharp
server.Service.ClearLogs();

// ... run test code ...

var methods = server.Service.RequestLog.Select(e => e.MethodName).ToList();
methods.Should().ContainInOrder("BeginTransaction", "ExecuteSql", "Commit");
```

### Assert No Unexpected Queries

```csharp
server.Service.ClearLogs();

// ... run test code ...

server.Service.SqlLog
    .Should().OnlyContain(e => e.Sql.StartsWith("SELECT"),
        "only read operations should be performed");
```

### Count Operations

```csharp
server.Service.ClearLogs();

// ... run batch operation ...

var insertCount = server.Service.SqlLog.Count(e => e.Sql.StartsWith("INSERT"));
insertCount.Should().Be(100);
```

## Thread Safety

Both `RequestLog` and `SqlLog` are backed by `ConcurrentBag<T>` and are safe to read from any thread. The collections are snapshots — calling `.ToArray()` or iterating gives a point-in-time view.

## See Also

- [Observer Callbacks](Observer-Callbacks) — Real-time observation as operations execute
- [Fault Injection](Fault-Injection) — Simulating gRPC errors
- [Unit Testing](Unit-Testing) — Testing patterns
- [API Reference](API-Reference) — Full API surface

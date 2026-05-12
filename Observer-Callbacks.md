# Observer Callbacks

> **Applies to**: InMemoryEmulator.Spanner v1.0.20+

## Overview

Real-time observer callbacks fire as gRPC methods execute, complementing the post-hoc `RequestLog`/`SqlLog` collections and the pre-execution [FaultInjector](Fault-Injection).

| Hook | Timing | Purpose |
|------|--------|---------|
| `RequestLog` / `SqlLog` | Post-hoc | Query after test completes |
| `FaultInjector` | Pre-execution | Simulate gRPC errors |
| **`OnRequestReceived`** | Real-time, before execution | Observe incoming requests |
| **`OnResponseSent`** | Real-time, after execution | Observe responses, duration, status |

### Use Cases

- **Test diagram generation** — Libraries like [TestTrackingDiagrams](https://github.com/lemonlion/TestTrackingDiagrams) can log each Spanner operation as it happens, paired with the current test phase
- **Custom assertions during execution** — Assert ordering, timing, or content of operations as they occur
- **Performance monitoring** — Measure duration of each operation
- **Debugging output** — Real-time console logging of every Spanner call during a test run

## OnRequestReceived

Fires when a gRPC request is received, before execution begins:

```csharp
server.OnRequestReceived = e =>
    Console.WriteLine($"[{e.Timestamp:HH:mm:ss.fff}] → {e.MethodName}");
```

The event is a `SpannerRequestEvent` record with:

| Property | Type | Description |
|----------|------|-------------|
| `MethodName` | `string` | The gRPC method name (e.g., `"ExecuteSql"`, `"Commit"`) |
| `Request` | `IMessage` | The protobuf request message |
| `Timestamp` | `DateTimeOffset` | When the request was received |

## OnResponseSent

Fires after a gRPC request has been executed (including on errors):

```csharp
server.OnResponseSent = e =>
    Console.WriteLine($"[{e.Timestamp:HH:mm:ss.fff}] ← {e.MethodName} ({e.Duration.TotalMilliseconds:F1}ms) {e.StatusCode}");
```

The event is a `SpannerResponseEvent` record with:

| Property | Type | Description |
|----------|------|-------------|
| `MethodName` | `string` | The gRPC method name |
| `Request` | `IMessage` | The original protobuf request message |
| `Response` | `IMessage?` | The protobuf response (`null` for streaming methods and errors) |
| `Duration` | `TimeSpan` | Wall-clock time from request receipt to completion |
| `StatusCode` | `StatusCode?` | The gRPC status code (`OK`, `Unavailable`, etc.) |
| `Timestamp` | `DateTimeOffset` | When the response was sent |

## Convenience Properties

Observer callbacks can be set on either `FakeSpannerServer` (convenient) or `FakeSpannerService` (direct):

```csharp
// These are equivalent:
server.OnRequestReceived = handler;
server.Service.OnRequestReceived = handler;
```

## Examples

### Basic Logging

```csharp
server.OnRequestReceived = e =>
    Console.WriteLine($"→ {e.MethodName}");

server.OnResponseSent = e =>
    Console.WriteLine($"← {e.MethodName} ({e.Duration.TotalMilliseconds:F1}ms) {e.StatusCode}");
```

### Extracting SQL and Table Names

The `Request` property carries the full protobuf request, so consumers can extract rich data:

```csharp
server.OnRequestReceived = e =>
{
    var detail = e.Request switch
    {
        ExecuteSqlRequest sql => $"SQL: {sql.Sql}",
        ReadRequest read => $"Read table: {read.Table}",
        CommitRequest commit => $"Commit {commit.Mutations.Count} mutations",
        _ => e.MethodName
    };
    Console.WriteLine(detail);
};
```

### Collecting Events for Assertions

```csharp
var events = new List<SpannerResponseEvent>();
server.OnResponseSent = e => events.Add(e);

// ... run test ...

events.Should().Contain(e => e.MethodName == "Commit" && e.StatusCode == StatusCode.OK);
events.Where(e => e.MethodName == "ExecuteStreamingSql")
    .Should().OnlyContain(e => e.Duration < TimeSpan.FromSeconds(1));
```

### Integration with TestTrackingDiagrams

```csharp
// TestTrackingDiagrams provides helper factories (no emulator dependency needed):
var (onRequest, onResponse) = SpannerTracker.CreateServerObservers(trackingOptions);

// Wire them to the emulator:
server.OnRequestReceived = onRequest;
server.OnResponseSent = onResponse;
```

## Combining with Fault Injection

Observer callbacks and `FaultInjector` are independent — both can be active simultaneously. When a fault is injected, `OnRequestReceived` fires before the fault and `OnResponseSent` fires with the error status code:

```csharp
server.OnRequestReceived = e => Log(e);
server.OnResponseSent = e => Log(e);
server.Service.FaultInjector = FaultInjector.ForMethod("Commit", StatusCode.Aborted, "contention");

// The Commit call will fire:
//   OnRequestReceived(MethodName="Commit")
//   OnResponseSent(MethodName="Commit", StatusCode=Aborted, Response=null)
```

Every `OnRequestReceived` is guaranteed to have a corresponding `OnResponseSent`, even when faults are injected or the operation throws.

## Streaming Methods

For streaming responses (`ExecuteStreamingSql`, `StreamingRead`, `BatchWrite`):

- `OnRequestReceived` fires **once** when the request arrives
- `OnResponseSent` fires **once** after the stream completes
- `Response` is `null` (the response was streamed, not returned as a single message)
- `Duration` covers the full stream lifetime

## Error Isolation

Observer callbacks are wrapped in try/catch internally. A throwing observer will never break the gRPC method under test:

```csharp
server.OnRequestReceived = _ => throw new Exception("bug in observer");
// gRPC methods continue to work normally — the exception is silently swallowed
```

## Instrumented Methods

All 16 gRPC method overrides fire both callbacks:

| Method | Streaming? |
|--------|:----------:|
| `CreateSession` | No |
| `BatchCreateSessions` | No |
| `GetSession` | No |
| `DeleteSession` | No |
| `ListSessions` | No |
| `BeginTransaction` | No |
| `Commit` | No |
| `Rollback` | No |
| `ExecuteSql` | No |
| `ExecuteStreamingSql` | Yes |
| `ExecuteBatchDml` | No |
| `Read` | No |
| `StreamingRead` | Yes |
| `PartitionQuery` | No |
| `PartitionRead` | No |
| `BatchWrite` | Yes |

## Thread Safety

Callbacks may fire concurrently from multiple gRPC requests. The consumer is responsible for thread-safe handling in their callback (e.g., use `ConcurrentBag<T>` or `lock`).

## See Also

- [Fault Injection](Fault-Injection) — Simulating gRPC errors
- [Unit Testing](Unit-Testing) — Testing patterns
- [API Reference](API-Reference) — Full API surface

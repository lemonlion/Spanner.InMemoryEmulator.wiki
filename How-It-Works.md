# How It Works

> **Applies to**: Spanner.InMemoryEmulator v0.1.0+

## Architecture Overview

The emulator intercepts the Spanner SDK at the gRPC layer, providing a complete in-process implementation:

```
Your Code → SpannerConnection → SpannerCommand → gRPC Channel → FakeSpannerService → InMemorySpannerDatabase
                                                       ↑
                                          localhost:{random_port}
                                          ChannelCredentials.Insecure
```

This is the direct analog of CosmosDB.InMemoryEmulator's `FakeCosmosHandler`, which intercepts the Cosmos SDK at the HTTP layer. Here, `FakeSpannerService` intercepts the Spanner SDK at the gRPC layer.

## Components

### FakeSpannerServer

Manages the lifecycle of an in-process gRPC server:
- Binds to `localhost:0` (random available port)
- Hosts `FakeSpannerService` as a gRPC service
- Provides `CreateConnection()` for obtaining real `SpannerConnection` instances

### FakeSpannerService

Implements `Spanner.SpannerBase` (the protobuf-generated abstract gRPC service):
- Session management (create, delete, list)
- Transaction lifecycle (begin, commit, rollback)
- SQL execution (queries, DML)
- Mutation application
- Fault injection and request logging

### InMemorySpannerDatabase

The in-memory storage engine:
- Schema registry (table definitions, indexes, views)
- Per-table row storage (`ConcurrentDictionary<RowKey, RowData>`)
- SQL parser and executor
- Type conversion (Spanner types ↔ .NET types ↔ Protobuf values)

## Request Flow

1. Your code calls `SpannerCommand.ExecuteReaderAsync()`
2. The Spanner SDK serializes this into a `ExecuteStreamingSqlRequest` protobuf message
3. The SDK sends the request over gRPC to `localhost:{port}`
4. `FakeSpannerService.ExecuteStreamingSql()` receives the request
5. The SQL is parsed and executed against `InMemorySpannerDatabase`
6. Results are converted to `PartialResultSet` protobuf messages
7. The response streams back through gRPC to the SDK
8. The SDK deserializes the response and returns a `SpannerDataReader`

## Why gRPC Server?

`SpannerConnection` is `sealed` — it cannot be subclassed. The internal coupling between `SpannerConnection` → `SessionPoolManager` → `SpannerClient` → gRPC is too tight for clean interception without reflection. However, `SpannerConnectionStringBuilder` accepts `Host` and `Port` properties, plus `EmulatorDetection`, providing a clean public injection point for a localhost gRPC server.

## See Also

- [How Connections Work](How-Connections-Work) — SDK internals
- [Choosing Your Approach](Choosing-Your-Approach) — Which layer to use

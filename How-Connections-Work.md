# How Connections Work

> **Applies to**: Spanner.InMemoryEmulator v0.1.0+

## Overview

Understanding how `SpannerConnection` works internally helps explain why the emulator uses an in-process gRPC server rather than wrapping or mocking the connection.

## SpannerConnection Internals

The Spanner .NET SDK (`Google.Cloud.Spanner.Data`) is an ADO.NET provider that translates ADO.NET calls into gRPC requests:

```
SpannerConnection (ADO.NET)
  → SpannerClient (gRPC client)
    → SessionPoolManager (session lifecycle)
      → gRPC Channel (HTTP/2 transport)
        → Spanner gRPC Service (server)
```

### Key Points

1. **SpannerConnection is sealed** — You cannot subclass it to override behavior
2. **SpannerClient is tightly coupled** — The SDK creates its own gRPC client internally
3. **Session pooling is automatic** — The SDK manages a pool of sessions per database
4. **EmulatorDetection** — The SDK has built-in support for connecting to an emulator via `SPANNER_EMULATOR_HOST` or `EmulatorDetection` property

## How the Emulator Connects

The emulator exploits the SDK's emulator detection feature:

```csharp
var connectionStringBuilder = new SpannerConnectionStringBuilder
{
    DataSource = "projects/test-project/instances/test-instance/databases/test-db",
    EmulatorDetection = EmulatorDetection.EmulatorOnly,
    Host = "localhost",
    Port = server.Port  // Random port from FakeSpannerServer
};

var connection = new SpannerConnection(connectionStringBuilder);
```

When `EmulatorDetection.EmulatorOnly` is set, the SDK:
- Uses insecure (non-TLS) gRPC channels
- Disables authentication
- Connects to the specified host/port

This is the same mechanism used when connecting to the official Docker-based Spanner emulator.

## Session Lifecycle

The SDK automatically manages sessions:

1. `connection.OpenAsync()` → SDK calls `BatchCreateSessions` to pre-populate the pool
2. `command.ExecuteReaderAsync()` → SDK acquires a session from the pool
3. After the command completes → SDK returns the session to the pool
4. `connection.Dispose()` → Sessions remain in the pool for reuse

The emulator's `SessionManager` handles all of these calls, maintaining a `ConcurrentDictionary` of active sessions.

## See Also

- [How It Works](How-It-Works) — Full architecture overview
- [Choosing Your Approach](Choosing-Your-Approach) — Which layer to use

# Fault Injection

> **Applies to**: Spanner.InMemoryEmulator v0.1.0+

## Overview

The emulator supports fault injection to test error handling and retry policies.

## Factory Methods (Recommended)

The `FaultInjector` class provides convenience factory methods:

```csharp
using Grpc.Core;
using Spanner.InMemoryEmulator;

// Fail every call
server.Service.FaultInjector = FaultInjector.Always(StatusCode.Unavailable);

// Fail only Commit calls
server.Service.FaultInjector = FaultInjector.ForMethod("Commit", StatusCode.Aborted);

// Fail the first 3 calls, then succeed
server.Service.FaultInjector = FaultInjector.NTimes(3, StatusCode.Unavailable);

// Fail the first 2 Commit calls, then succeed
server.Service.FaultInjector = FaultInjector.ForMethodNTimes("Commit", 2, StatusCode.Aborted);

// Clear fault injection
server.Service.FaultInjector = null;
```

## Custom Lambda

```csharp
server.Service.FaultInjector = (methodName, request) =>
{
    if (methodName == "Commit")
        return new RpcException(new Status(StatusCode.Aborted, "simulated abort"));
    return null; // No fault
};
```

## Common Scenarios

### Simulate Transaction Abort

```csharp
var abortCount = 0;
server.Service.FaultInjector = (method, req) =>
{
    if (method == "Commit" && Interlocked.Increment(ref abortCount) <= 2)
        return new RpcException(new Status(StatusCode.Aborted, "contention"));
    return null;
};

// RunWithRetriableTransactionAsync will retry automatically
await connection.RunWithRetriableTransactionAsync(async tx => { ... });
```

### Simulate Unavailable

```csharp
server.Service.FaultInjector = (method, req) =>
    new RpcException(new Status(StatusCode.Unavailable, "service unavailable"));
```

### Simulate Deadline Exceeded

```csharp
server.Service.FaultInjector = (method, req) =>
    new RpcException(new Status(StatusCode.DeadlineExceeded, "timeout"));
```

### Target Specific RPCs

```csharp
server.Service.FaultInjector = (method, req) =>
    method == "ExecuteStreamingSql"
        ? new RpcException(new Status(StatusCode.Internal, "query failed"))
        : null;
```

## Request Logging

```csharp
// All gRPC requests
var requests = server.Service.RequestLog;

// SQL statements only
var queries = server.Service.SqlLog;

// Assert on specific patterns
Assert.Contains(server.Service.SqlLog, e => e.Sql.Contains("INSERT INTO Users"));

// Clear logs between tests
server.Service.ClearLogs();
```

## See Also

- [Transactions](Transactions) — Retry-on-abort behavior
- [Troubleshooting](Troubleshooting) — Common issues

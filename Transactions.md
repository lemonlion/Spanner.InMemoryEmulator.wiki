# Transactions

> **Applies to**: Spanner.InMemoryEmulator v0.1.0+

## Overview

The emulator supports Spanner's transaction model including read-write transactions, read-only transactions, and retry-on-abort semantics.

## Read-Write Transactions

```csharp
await connection.RunWithRetriableTransactionAsync(async tx =>
{
    // DML
    var cmd = connection.CreateDmlCommand("UPDATE Users SET Name = @name WHERE UserId = @id");
    cmd.Parameters.Add("name", SpannerDbType.String, "Updated");
    cmd.Parameters.Add("id", SpannerDbType.Int64, 1L);
    cmd.Transaction = tx;
    await cmd.ExecuteNonQueryAsync();

    // Mutations
    var insertCmd = connection.CreateInsertCommand("AuditLog");
    insertCmd.Parameters.Add("Id", SpannerDbType.Int64, 100L);
    insertCmd.Parameters.Add("Message", SpannerDbType.String, "Updated user");
    insertCmd.Transaction = tx;
    await insertCmd.ExecuteNonQueryAsync();
});
```

### Semantics
- Changes are buffered until commit
- Read-your-own-writes: DML changes are visible to subsequent reads in the same transaction
- Mutations are applied atomically at commit time
- On abort: `RunWithRetriableTransactionAsync` automatically retries

## Read-Only Transactions

```csharp
using var tx = await connection.BeginReadOnlyTransactionAsync();
var cmd = connection.CreateSelectCommand("SELECT * FROM Users");
cmd.Transaction = tx;
using var reader = await cmd.ExecuteReaderAsync();
```

### Semantics
- Sees a consistent snapshot at transaction creation time
- Cannot perform writes
- Multiple reads see the same data

## Retry-on-Abort

Spanner may abort transactions due to contention. The SDK's `RunWithRetriableTransactionAsync` handles this automatically:

```csharp
// The SDK retries the entire lambda if the transaction is aborted
await connection.RunWithRetriableTransactionAsync(async tx =>
{
    // This entire block may execute multiple times
    var cmd = connection.CreateDmlCommand("UPDATE ...");
    cmd.Transaction = tx;
    await cmd.ExecuteNonQueryAsync();
});
```

### Testing Abort Behavior

Use fault injection to simulate aborts:

```csharp
server.Service.FaultInjector = (method, request) =>
    method == "Commit"
        ? new RpcException(new Status(StatusCode.Aborted, "simulated abort"))
        : null;
```

## See Also

- [DML vs Mutations](DML-vs-Mutations) — Write semantics comparison
- [Fault Injection](Fault-Injection) — Simulating errors

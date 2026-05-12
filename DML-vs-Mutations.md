# DML vs Mutations

> **Applies to**: InMemoryEmulator.Spanner v1.0.0+

## Overview

Spanner has two distinct paths for modifying data: **DML** (SQL statements) and **Mutations** (protobuf operations). Understanding the difference is essential for writing correct tests.

## Comparison

| Aspect | DML | Mutations |
|--------|-----|-----------|
| **Syntax** | SQL: `INSERT INTO`, `UPDATE`, `DELETE` | API: `CreateInsertCommand()`, `CreateUpdateCommand()` |
| **Visibility** | Changes visible to subsequent reads in same transaction | Changes buffered until commit; NOT visible to reads |
| **Error handling** | PK violations caught immediately | PK violations caught at commit time |
| **Row counts** | Returns affected row count | No row count until commit |
| **Requires WHERE** | `UPDATE`/`DELETE` require WHERE clause | Operates on specific primary keys |
| **Computed columns** | Generated column expressions evaluated | Generated column expressions evaluated |
| **Mixing** | Can mix DML and mutations in same transaction | Can mix DML and mutations in same transaction |

## When to Use DML

- You need to read a value, compute something, then write
- You need conditional updates (`UPDATE ... WHERE ...`)
- You need the affected row count
- You want changes visible to subsequent reads in the same transaction

## When to Use Mutations

- You know the exact rows and values to write
- You want the simplest API for bulk inserts
- You're doing upserts (`InsertOrUpdate`)
- You don't need read-your-writes within the transaction

## Code Examples

### DML

```csharp
await connection.RunWithRetriableTransactionAsync(async tx =>
{
    var cmd = connection.CreateDmlCommand(
        "INSERT INTO Users (UserId, Name) VALUES (@id, @name)");
    cmd.Parameters.Add("id", SpannerDbType.Int64, 1L);
    cmd.Parameters.Add("name", SpannerDbType.String, "Alice");
    cmd.Transaction = tx;
    var rowCount = await cmd.ExecuteNonQueryAsync();
    // rowCount == 1
});
```

### Mutations

```csharp
await connection.RunWithRetriableTransactionAsync(async tx =>
{
    var cmd = connection.CreateInsertCommand("Users");
    cmd.Parameters.Add("UserId", SpannerDbType.Int64, 1L);
    cmd.Parameters.Add("Name", SpannerDbType.String, "Alice");
    cmd.Transaction = tx;
    await cmd.ExecuteNonQueryAsync();
    // No row count available until commit
});
```

## See Also

- [Transactions](Transactions) — Transaction model
- [SQL Queries](SQL-Queries) — Query syntax reference

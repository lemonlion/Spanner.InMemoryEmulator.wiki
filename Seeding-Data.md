# Seeding Data

> **Applies to**: InMemoryEmulator.Spanner v1.0.0+

## Overview

Multiple patterns for populating test data in the emulator.

## Pattern 1: Direct API

```csharp
var db = server.Database;
db.ExecuteDdl("CREATE TABLE Users (Id INT64 NOT NULL, Name STRING(MAX)) PRIMARY KEY (Id)");
db.Insert("Users", new Dictionary<string, object?> { ["Id"] = 1L, ["Name"] = "Alice" });
db.Insert("Users", new Dictionary<string, object?> { ["Id"] = 2L, ["Name"] = "Bob" });
```

## Pattern 2: DI Callback

```csharp
services.AddInMemorySpanner(options =>
{
    options.OnDatabaseCreated = db =>
    {
        db.ExecuteDdl("CREATE TABLE Users ...");
        db.Insert("Users", new Dictionary<string, object?> { ["Id"] = 1L, ["Name"] = "Alice" });
    };
});
```

## Pattern 3: SDK Methods (Per-Test)

```csharp
using var connection = server.CreateConnection();
await connection.OpenAsync();
await connection.RunWithRetriableTransactionAsync(async tx =>
{
    var cmd = connection.CreateInsertCommand("Users");
    cmd.Parameters.Add("Id", SpannerDbType.Int64, 1L);
    cmd.Parameters.Add("Name", SpannerDbType.String, "Alice");
    cmd.Transaction = tx;
    await cmd.ExecuteNonQueryAsync();
});
```

## Pattern 4: State Import

```csharp
var json = File.ReadAllText("seed-data.json");
server.Database.ImportState(json);
```

## Pattern 5: Reset Between Tests

```csharp
// Keep schema, remove all data
server.Database.ClearAllData();

// Remove everything (schema + data)
server.Database.ClearAll();
```

## See Also

- [State Persistence](State-Persistence) — Export/import state
- [Getting Started](Getting-Started) — Quick start guide

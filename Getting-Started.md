# Getting Started

> **Applies to**: InMemoryEmulator.Spanner v1.0.0+

## Overview

This guide walks you through installing the package and running your first in-memory Spanner test in under 5 minutes.

## Prerequisites

- .NET 8.0 SDK or later
- A test project using xUnit, NUnit, or MSTest

## Step 1: Install the NuGet Package

```bash
dotnet add package InMemoryEmulator.Spanner
```

## Step 2: Create a Fake Server

```csharp
using InMemoryEmulator.Spanner;

// Create and start the fake server
using var server = new FakeSpannerServer();
server.Start();
```

## Step 3: Define Your Schema

```csharp
server.Database.ExecuteDdl(@"
    CREATE TABLE Users (
        UserId INT64 NOT NULL,
        Name STRING(MAX),
        Email STRING(256) NOT NULL
    ) PRIMARY KEY (UserId)");
```

## Step 4: Use the Real SDK

```csharp
using var connection = server.CreateConnection();
await connection.OpenAsync();

// Insert a row using the real Spanner SDK
await connection.RunWithRetriableTransactionAsync(async tx =>
{
    var cmd = connection.CreateInsertCommand("Users");
    cmd.Parameters.Add("UserId", SpannerDbType.Int64, 1L);
    cmd.Parameters.Add("Name", SpannerDbType.String, "Alice");
    cmd.Parameters.Add("Email", SpannerDbType.String, "alice@example.com");
    cmd.Transaction = tx;
    await cmd.ExecuteNonQueryAsync();
});

// Query the data
var selectCmd = connection.CreateSelectCommand("SELECT * FROM Users WHERE UserId = @id");
selectCmd.Parameters.Add("id", SpannerDbType.Int64, 1L);
using var reader = await selectCmd.ExecuteReaderAsync();
while (await reader.ReadAsync())
{
    Console.WriteLine($"{reader.GetFieldValue<long>("UserId")}: {reader.GetFieldValue<string>("Name")}");
}
```

## Alternative: Direct API

For simpler unit tests that don't need SDK fidelity:

```csharp
var db = new InMemorySpannerDatabase();
db.ExecuteDdl("CREATE TABLE Users (Id INT64 NOT NULL, Name STRING(MAX)) PRIMARY KEY (Id)");
db.Insert("Users", new Dictionary<string, object?> { ["Id"] = 1L, ["Name"] = "Alice" });
var results = db.ExecuteQuery("SELECT * FROM Users");
```

## Alternative: DI Integration

For ASP.NET Core test hosts:

```csharp
builder.ConfigureTestServices(services =>
{
    services.AddInMemorySpanner(options =>
    {
        options.OnDatabaseCreated = db =>
        {
            db.ExecuteDdl("CREATE TABLE Users (UserId INT64 NOT NULL, Name STRING(MAX)) PRIMARY KEY (UserId)");
        };
    });
});
```

## Next Steps

- [Setup Guide](Setup-Guide) — Detailed project configuration
- [Choosing Your Approach](Choosing-Your-Approach) — Which layer is right for your tests?
- [Seeding Data](Seeding-Data) — Patterns for populating test data

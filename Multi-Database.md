# Multi-Database

> **Applies to**: Spanner.InMemoryEmulator v0.1.0+ (Planned)

## Overview

The emulator supports multiple databases per server, each with independent schema and data.

## Configuration

```csharp
services.AddInMemorySpanner(options =>
{
    options.DatabaseId = "primary-db";
    options.OnDatabaseCreated = db => db.ExecuteDdl("CREATE TABLE ...");

    options.AdditionalDatabases.Add(new AdditionalDatabase
    {
        DatabaseId = "secondary-db",
        OnDatabaseCreated = db => db.ExecuteDdl("CREATE TABLE ...")
    });
});
```

## See Also

- [Setup Guide](Setup-Guide) — DI configuration

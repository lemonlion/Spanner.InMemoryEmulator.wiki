# State Persistence

> **Applies to**: Spanner.InMemoryEmulator v1.0.0+

## Overview

State persistence allows exporting and importing the entire database state (schema + data) as JSON.

## Manual Export/Import

```csharp
// Export
var json = database.ExportState();
File.WriteAllText("state.json", json);

// Import (replaces all existing state)
var json = File.ReadAllText("state.json");
database.ImportState(json);
```

## File-Based Convenience

```csharp
database.ExportStateToFile("state.json");
database.ImportStateFromFile("state.json");
```

## Auto-Persist on Dispose

```csharp
var options = new InMemorySpannerDatabaseOptions
{
    StatePersistenceDirectory = "/tmp/spanner-state"
};
var database = new InMemorySpannerDatabase(options);
// State auto-loads on create, auto-saves on dispose
```

## See Also

- [Seeding Data](Seeding-Data) — Patterns for test data

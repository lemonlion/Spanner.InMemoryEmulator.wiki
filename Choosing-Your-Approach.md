# Choosing Your Approach

> **Applies to**: InMemoryEmulator.Spanner v1.0.0+

## Overview

InMemoryEmulator.Spanner provides three integration layers. Choose the one that best fits your testing needs.

## Decision Guide

```
Do you use DI (IServiceCollection) in your app?
├── Yes → Does your code resolve SpannerConnection from DI?
│         ├── Yes → Use AddInMemorySpanner() (Layer 3)
│         └── No  → Use FakeSpannerServer (Layer 2)
└── No  → Do you need full SDK fidelity?
          ├── Yes → Use FakeSpannerServer (Layer 2)
          └── No  → Use InMemorySpannerDatabase (Layer 1)
```

## Layer 1: InMemorySpannerDatabase (Direct API)

**Best for**: Unit tests, quick prototyping, testing business logic in isolation.

```csharp
var db = new InMemorySpannerDatabase();
db.ExecuteDdl("CREATE TABLE Users (Id INT64 NOT NULL, Name STRING(MAX)) PRIMARY KEY (Id)");
db.Insert("Users", new Dictionary<string, object?> { ["Id"] = 1L, ["Name"] = "Alice" });
var results = db.ExecuteQuery("SELECT * FROM Users");
```

| Pro | Con |
|-----|-----|
| Simplest API | Different API from production code |
| No gRPC overhead | Does not test SDK behavior |
| Fast | No fault injection |

## Layer 2: FakeSpannerServer (gRPC Server)

**Best for**: Integration tests, testing SDK behavior, fault injection, request logging.

```csharp
using var server = new FakeSpannerServer();
server.Start();
server.Database.ExecuteDdl("CREATE TABLE ...");

using var connection = server.CreateConnection();
await connection.OpenAsync();
// Use exactly the same code as production
```

| Pro | Con |
|-----|-----|
| Zero production code changes | Slightly more setup |
| Full SDK pipeline | Requires server lifecycle management |
| Fault injection + logging | |
| Tests match real behavior | |

## Layer 3: AddInMemorySpanner (DI Integration)

**Best for**: ASP.NET Core test hosts, WebApplicationFactory-based tests.

```csharp
services.AddInMemorySpanner(options =>
{
    options.OnDatabaseCreated = db =>
    {
        db.ExecuteDdl("CREATE TABLE ...");
    };
});
```

| Pro | Con |
|-----|-----|
| Single-line drop-in | Only for DI-based apps |
| Zero production code changes | Less explicit server control |
| Automatic lifecycle | |

## Comparison

| Feature | Direct API | gRPC Server | DI |
|---------|-----------|-------------|-----|
| Setup complexity | Minimal | Medium | Minimal |
| SDK fidelity | None | Full | Full |
| Production code changes | Different API | None | None |
| Fault injection | No | Yes | Yes (via OnServerCreated) |
| Request logging | No | Yes | Yes (via OnServerCreated) |
| Best for | Unit tests | Integration tests | DI-based apps |

## See Also

- [Getting Started](Getting-Started) — Quick start guide
- [Setup Guide](Setup-Guide) — Detailed configuration
- [How It Works](How-It-Works) — Architecture details

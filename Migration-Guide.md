# Migration Guide

> **Applies to**: Spanner.InMemoryEmulator v1.0.0+

## Migrating from Docker Spanner Emulator

If you're currently using `gcr.io/cloud-spanner-emulator/emulator` in Docker for testing, here's how to migrate to the in-memory emulator.

### Before (Docker Emulator)

```yaml
# docker-compose.yml or CI service
services:
  spanner-emulator:
    image: gcr.io/cloud-spanner-emulator/emulator
    ports:
      - "9010:9010"
      - "9020:9020"
```

```csharp
// Test setup
Environment.SetEnvironmentVariable("SPANNER_EMULATOR_HOST", "localhost:9010");
// Create instance + database via REST API...
var connection = new SpannerConnection(connectionString);
```

### After (In-Memory Emulator)

```csharp
// Test setup — no Docker needed
using var server = new FakeSpannerServer();
server.Start();
server.Database.ExecuteDdl("CREATE TABLE ...");
using var connection = server.CreateConnection();
```

### Step-by-Step Migration

1. **Add NuGet package**: `dotnet add package Spanner.InMemoryEmulator`
2. **Remove Docker dependency**: Delete docker-compose service or CI Docker configuration
3. **Replace connection setup**: Use `FakeSpannerServer.CreateConnection()` instead of environment variables
4. **Move schema setup**: Use `server.Database.ExecuteDdl()` instead of REST API calls
5. **Run tests**: Verify all tests pass with the in-memory emulator
6. **Keep Docker for parity tests** (optional): Run a subset of tests against Docker to verify behavioral parity

### What Changes

| Aspect | Docker Emulator | In-Memory Emulator |
|--------|----------------|-------------------|
| Startup | 5-15 seconds | Instant |
| Dependencies | Docker Desktop | None |
| Schema setup | REST API or gcloud CLI | `ExecuteDdl()` method |
| Connection | SPANNER_EMULATOR_HOST env var | `server.CreateConnection()` |
| Cleanup | `docker rm -f` | `server.Dispose()` |
| Instance/DB creation | REST API | Automatic |

### Feature Parity

The in-memory emulator covers the vast majority of Spanner features. Check the [Features](Features) page for the full matrix. The main gaps are stale reads, change streams, and THEN RETURN — if your tests rely on these, keep the Docker emulator for those specific tests.

## See Also

- [Feature Comparison](Feature-Comparison) — Detailed comparison
- [Getting Started](Getting-Started) — Quick start guide

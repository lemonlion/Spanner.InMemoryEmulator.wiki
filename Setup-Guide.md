# Setup Guide

> **Applies to**: InMemoryEmulator.Spanner v1.0.0+

## Overview

This guide covers detailed installation, project configuration, and DI registration patterns.

## Installation

### NuGet Package

```bash
dotnet add package InMemoryEmulator.Spanner
```

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| .NET SDK | 8.0+ | Required for all projects |
| `Google.Cloud.Spanner.Data` | 5.0.0+ | Already in your production project |
| Docker | Optional | Only for parity testing against the Go emulator |

## Project Setup

### Test Project Configuration

Add the package to your test project:

```xml
<ItemGroup>
    <PackageReference Include="InMemoryEmulator.Spanner" Version="1.0.*" />
</ItemGroup>
```

### Minimal Test Example

```csharp
public class MySpannerTests
{
    [Fact]
    public async Task CanInsertAndQueryUser()
    {
        using var server = new FakeSpannerServer();
        server.Start();

        server.Database.ExecuteDdl(@"
            CREATE TABLE Users (
                UserId INT64 NOT NULL,
                Name STRING(MAX)
            ) PRIMARY KEY (UserId)");

        using var connection = server.CreateConnection();
        await connection.OpenAsync();

        // ... test code using the real SDK
    }
}
```

## DI Registration

### ASP.NET Core Test Host

```csharp
public class MyApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;

    public MyApiTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureTestServices(services =>
            {
                services.AddInMemorySpanner(options =>
                {
                    options.ProjectId = "test-project";
                    options.InstanceId = "test-instance";
                    options.DatabaseId = "test-db";
                    options.OnDatabaseCreated = db =>
                    {
                        db.ExecuteDdl("CREATE TABLE ...");
                    };
                });
            });
        });
    }
}
```

### Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `ProjectId` | `string` | `"test-project"` | GCP project ID for connection strings |
| `InstanceId` | `string` | `"test-instance"` | Spanner instance ID |
| `DatabaseId` | `string` | `"test-db"` | Spanner database ID |
| `OnServerCreated` | `Action<FakeSpannerServer>?` | `null` | Callback after server creation (for fault injection) |
| `OnDatabaseCreated` | `Action<InMemorySpannerDatabase>?` | `null` | Callback after database creation (for schema + seed data) |
| `StatePersistenceDirectory` | `string?` | `null` | Auto-persist state to this directory |

## See Also

- [Getting Started](Getting-Started) — 5-minute quick start
- [Choosing Your Approach](Choosing-Your-Approach) — Which layer to use
- [Seeding Data](Seeding-Data) — Patterns for test data

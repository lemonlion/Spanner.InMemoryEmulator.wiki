# Unit Testing

> **Applies to**: Spanner.InMemoryEmulator v1.0.0+

## Overview

Patterns for writing unit and integration tests with the Spanner in-memory emulator.

## Test Structure

### Integration Tests (Recommended)

Integration tests go through the full SDK pipeline via `FakeSpannerServer`:

```csharp
[Collection(IntegrationCollection.Name)]
public class UserRepositoryTests
{
    private readonly ITestDatabaseFixture _fixture;

    public UserRepositoryTests(EmulatorSession session)
    {
        _fixture = TestFixtureFactory.Create(session);
    }

    [Fact]
    public async Task CanInsertAndQueryUser()
    {
        using var connection = _fixture.CreateConnection();
        await connection.OpenAsync();
        // ... test code
    }
}
```

### Unit Tests

Unit tests use `InMemorySpannerDatabase` directly (no gRPC overhead):

```csharp
public class UserServiceTests
{
    [Fact]
    public void CanCalculateUserStats()
    {
        var db = new InMemorySpannerDatabase();
        db.ExecuteDdl("CREATE TABLE Users ...");
        db.Insert("Users", new Dictionary<string, object?> { ["Id"] = 1L, ["Name"] = "Alice" });

        var service = new UserService(db);
        var stats = service.GetStats();

        Assert.Equal(1, stats.TotalUsers);
    }
}
```

## Test Categories

Mark tests with traits for filtering:

```csharp
[Trait(TestTraits.Category, "DDL")]
[Fact]
public async Task CreateTable_Succeeds() { ... }

[Trait(TestTraits.Target, TestTraits.InMemoryOnly)]
[Fact]
public async Task KnownDivergence_ReturnsOurBehavior() { ... }
```

## Running Tests

```powershell
# All tests (in-memory)
$env:SPANNER_TEST_TARGET = "InMemory"
dotnet test

# Specific category
dotnet test --filter "Category=DDL"

# Against Docker emulator
$env:SPANNER_TEST_TARGET = "Emulator"
dotnet test --filter "Target!=InMemoryOnly"

# Against real Cloud Spanner (requires GCP credentials)
$env:SPANNER_TEST_TARGET = "CloudSpanner"
$env:GCP_PROJECT_ID = "your-project"
$env:SPANNER_INSTANCE_ID = "your-instance"
$env:SPANNER_DATABASE_ID = "test-manual"
$env:GOOGLE_APPLICATION_CREDENTIALS = "path/to/sa-key.json"
dotnet test --filter "Target!=InMemoryOnly"
```

> See the [CI/CD](CI-CD) page for automated Cloud Spanner testing via GitHub Actions.

## See Also

- [Seeding Data](Seeding-Data) — Test data patterns
- [Fault Injection](Fault-Injection) — Error simulation
- [CI/CD](CI-CD) — Automated testing workflows

# Troubleshooting

> **Applies to**: InMemoryEmulator.Spanner v1.0.0+

## Common Issues

### "Connection refused" or "Failed to connect"

**Cause**: The `FakeSpannerServer` has not been started.

**Fix**: Call `server.Start()` or `await server.StartAsync()` before creating connections.

```csharp
using var server = new FakeSpannerServer();
server.Start(); // Don't forget this!
using var connection = server.CreateConnection();
```

---

### "Session not found"

**Cause**: The SDK's session pool has a stale session, or the server was restarted between tests.

**Fix**: Create a fresh server per test, or ensure the server's lifecycle spans the entire test suite.

---

### Empty query results

**Cause**: Common reasons include:
- DDL was not applied before querying
- Column names don't match (case sensitivity)
- Parameter names don't match

**Fix**: Verify your DDL was executed and column names match.

---

### "Table not found" or "NOT_FOUND"

**Cause**: The table hasn't been created via DDL.

**Fix**: Execute `CREATE TABLE` DDL before inserting or querying.

```csharp
server.Database.ExecuteDdl("CREATE TABLE MyTable (...) PRIMARY KEY (...)");
```

---

### Timeout errors in tests

**Cause**: The gRPC server may not have bound its port before a connection was attempted.

**Fix**: Use `await server.StartAsync()` and ensure the server is fully started before creating connections.

---

### "Unimplemented" RPC error

**Cause**: The requested Spanner RPC is not yet implemented in the emulator.

**Fix**: Check the [Features](Features) page to see which features are supported. Consider contributing the missing feature!

## See Also

- [Known Limitations](Known-Limitations) — Expected behavioral differences
- [Getting Started](Getting-Started) — Setup walkthrough

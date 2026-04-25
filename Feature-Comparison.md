# Feature Comparison

> **Applies to**: Spanner.InMemoryEmulator v0.1.0+

## In-Memory Emulator vs Docker Emulator vs Cloud Spanner

| Feature | In-Memory Emulator | Docker Emulator | Cloud Spanner |
|---------|-------------------|-----------------|---------------|
| **Startup time** | ~1ms | 5-15s | N/A (always on) |
| **Dependencies** | None | Docker Desktop | GCP account |
| **Cost** | Free | Free | Pay per use |
| **CI suitability** | Excellent | Requires Docker | Requires GCP credentials |
| **Reliability** | Deterministic | Occasional crashes | High (SLA) |
| **Thread safety** | Full (in-process) | N/A (separate process) | N/A (network) |
| **Fault injection** | Built-in | Not available | Not available |
| **Request logging** | Built-in | Not available | Cloud Logging |
| **DDL support** | Growing | Comprehensive | Full |
| **DML support** | Growing | Comprehensive | Full |
| **Query support** | Growing (GoogleSQL subset) | Comprehensive | Full |
| **Transactions** | Read-write, read-only | Read-write, read-only | All modes |
| **Consistency** | Always serializable | Emulated | TrueTime-based |
| **Multiple databases** | Supported | Supported | Supported |
| **Change streams** | Planned | Supported | Supported |
| **Graph queries** | Planned | Limited | Supported |

## When to Use Each

### In-Memory Emulator
- Unit tests and integration tests in CI
- Local development without Docker
- Testing retry logic via fault injection
- Fast feedback loops

### Docker Emulator
- Parity verification (ensure in-memory matches real behavior)
- Testing features not yet in the in-memory emulator
- End-to-end testing with multiple services

### Cloud Spanner
- Final acceptance testing
- Performance benchmarking
- Testing with production-like data volumes

## See Also

- [Migration Guide](Migration-Guide) — How to switch from Docker to in-memory
- [Known Limitations](Known-Limitations) — What the in-memory emulator doesn't support

# Known Limitations

> **Applies to**: Spanner.InMemoryEmulator v0.1.0+

## Overview

This page documents known behavioral differences between the in-memory emulator and real Google Cloud Spanner. Tests covering these divergences are marked with `[Trait(TestTraits.Target, TestTraits.InMemoryOnly)]` in the test suite.

## Not Simulated

These features are deliberately not implemented:

| Feature | Reason |
|---------|--------|
| **TrueTime / external consistency** | Requires global synchronized clocks; not meaningful in-process |
| **RU / throughput throttling** | No request units or rate limiting |
| **Consistency levels** | Always serializable (strongest) |
| **Automatic splitting** | Single-node in-memory; no split simulation |
| **Network partition simulation** | In-process; use fault injection for error simulation |
| **Client encryption** | No encryption at rest or in transit |
| **IAM / auth** | No authentication or authorization checks |
| **Analytical queries (Spanner Graph ML)** | Not in scope for MVP |

## Known Divergences

| Area | Real Spanner | In-Memory Emulator | Notes |
|------|-------------|-------------------|-------|
| **Commit timestamps** | TrueTime-based | `DateTimeOffset.UtcNow` | Monotonic but not TrueTime |
| **Session tokens** | Opaque, production format | Simplified GUID-based | Should not affect SDK behavior |
| **Error messages** | Structured google.rpc details | Simplified text messages | Status codes match |
| **Query optimization** | Cost-based optimizer | No optimization (brute force) | Results should be equivalent |
| **Continuation tokens** | Opaque binary | Not yet implemented | |
| **Request charges** | Reflects actual work | Not tracked | |

## Limits

The emulator enforces these Spanner limits:

| Limit | Value | Enforced? |
|-------|-------|-----------|
| Mutations per transaction | 80,000 | Planned |
| Commit size | 100 MiB | Planned |
| Request size | 10 MiB | Planned |
| Cell size | 10 MiB | Planned |
| Columns per table | 1,024 | Planned |
| PK columns | 16 | Planned |
| Key size | 8 KiB | Planned |
| Interleaving depth | 7 | Planned |
| Indexes per table | 128 | Planned |

## See Also

- [Troubleshooting](Troubleshooting) — Common issues and fixes
- [Feature Matrix](Features) — What's implemented

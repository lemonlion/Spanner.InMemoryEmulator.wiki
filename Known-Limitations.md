# Known Limitations

> **Applies to**: Spanner.InMemoryEmulator v1.0.0+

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
| **Spanner Graph / GQL** | Not in scope |
| **Change streams** | Planned for a future release |
| **Stale reads** | Planned for a future release |
| **THEN RETURN** | Planned for a future release |

## Known Divergences

| Area | Real Spanner | In-Memory Emulator | Notes |
|------|-------------|-------------------|-------|
| **Commit timestamps** | TrueTime-based | `DateTimeOffset.UtcNow` | Monotonic but not TrueTime |
| **Session tokens** | Opaque, production format | Simplified GUID-based | Should not affect SDK behavior |
| **Error messages** | Structured google.rpc details | Simplified text messages | Status codes match |
| **Query optimization** | Cost-based optimizer | No optimization (brute force) | Results should be equivalent |
| **Request charges** | Reflects actual work | Not tracked | |
| **Partitioning** | Real partition splits | Single partition returned (stub) | PartitionQuery/PartitionRead return one partition |
| **EXTRACT default timezone** | `America/Los_Angeles` | `America/Los_Angeles` | Matches real Spanner's default |
| **Full-text search** | BM25 scoring, NLP tokenization, inverted indexes | Approximate: case-insensitive word matching, simple TF scoring | See [Feature Comparison](Feature-Comparison) for per-function details |
| **SEARCH indexes** | CREATE SEARCH INDEX builds inverted index | DDL accepted as no-op | Search functions work via in-memory token matching |
| **APPROX_* distance functions** | ANN with vector indexes | Exact brute-force computation; `options` named arg accepted but ignored | Results are exact rather than approximate |

## Go Emulator Divergences

Some features work correctly in the in-memory emulator but **not** in the official Go-based Docker emulator. Tests for these are marked with `[Trait(TestTraits.Target, TestTraits.GoEmulatorUnsupported)]`.

Examples include: `LEFT`, `RIGHT`, `INITCAP`, `ASCII`, `CHR`, `UNICODE`, `TRANSLATE`, `INSTR`, `SOUNDEX`, `RAND`, `RANGE_BUCKET`, `TO_JSON_STRING`, window functions, and some edge cases around literal NULL handling in operators.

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

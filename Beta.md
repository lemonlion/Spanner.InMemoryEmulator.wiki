# Beta

> **Applies to**: Spanner.InMemoryEmulator v0.x.x (pre-release)

## Pre-Release Disclaimer

Spanner.InMemoryEmulator is currently in **beta**. The API surface is stabilizing but may change in minor version bumps before 1.0.

### What This Means

- **API changes**: Public types, method signatures, and options may change between 0.x versions
- **Feature gaps**: Not all Spanner features are implemented yet (see [Features](Features) for the current matrix)
- **Behavioral divergences**: Some edge cases may not match real Spanner behavior (see [Known Limitations](Known-Limitations))

### What Works Today

- Session management (CreateSession, BatchCreateSessions, DeleteSession)
- Schema definition (CREATE TABLE, DROP TABLE, ALTER TABLE)
- Basic mutations (Insert, Update, Delete, InsertOrUpdate, Replace)
- SQL queries (SELECT with WHERE, ORDER BY, LIMIT)
- DML statements (INSERT, UPDATE, DELETE)
- Transactions (read-write, read-only, retry-on-abort)
- DI integration (`AddInMemorySpanner()`)

### What's Coming

See the [Features](Features) page for the full roadmap.

### Reporting Issues

- **Bugs**: Open an issue on [GitHub](https://github.com/lemonlion/Spanner.InMemoryEmulator/issues)
- **Feature requests**: Open an issue with the `enhancement` label
- **Behavioral divergences**: If you find a case where the emulator behaves differently from real Spanner, we want to know

### Versioning

- `0.x.y` — Pre-release, API may change on minor bumps
- `1.0.0` — Planned when Phases 1-7 are complete (sessions, DDL, mutations, queries, DML, transactions, DI)

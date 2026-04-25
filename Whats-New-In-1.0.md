# What's New in 1.0

> **Applies to**: Spanner.InMemoryEmulator v1.0.0 (Planned)

## Overview

Version 1.0 will be released when Phases 1-7 are complete, providing a stable MVP:

### Planned for 1.0

- **Session Management** — CreateSession, BatchCreateSessions, GetSession, DeleteSession
- **DDL** — CREATE TABLE, DROP TABLE, ALTER TABLE ADD/DROP COLUMN
- **Mutations** — Insert, Update, Delete, InsertOrUpdate, Replace
- **SQL Queries** — SELECT with WHERE, ORDER BY, LIMIT/OFFSET, parameterized queries
- **DML** — INSERT, UPDATE, DELETE statements
- **Transactions** — Read-write, read-only, retry-on-abort, rollback
- **DI Integration** — `AddInMemorySpanner()` drop-in replacement
- **Basic functions** — COUNT, CAST, IF, COALESCE, CURRENT_TIMESTAMP

### API Stability

Starting with 1.0, the public API follows [Semantic Versioning](https://semver.org/):
- **Patch** (`1.0.x`): Bug fixes only
- **Minor** (`1.x.0`): New features, backward compatible
- **Major** (`x.0.0`): Breaking changes (with migration guide)

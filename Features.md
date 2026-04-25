# Feature Matrix

> **Applies to**: Spanner.InMemoryEmulator v0.1.0+

## Overview

This page tracks the implementation status of Spanner features in the in-memory emulator.

| Status | Meaning |
|--------|---------|
| Supported | Fully implemented and tested |
| Partial | Basic functionality works, some edge cases pending |
| Planned | On the roadmap, not yet implemented |
| N/A | Not applicable to an in-memory emulator |

## Features

### Session Management

| Feature | Status | Phase |
|---------|--------|-------|
| CreateSession | Planned | 1 |
| BatchCreateSessions | Planned | 1 |
| GetSession | Planned | 1 |
| DeleteSession | Planned | 1 |
| ListSessions | Planned | 1 |
| Multiplexed sessions | Planned | 17c |

### DDL (Schema)

| Feature | Status | Phase |
|---------|--------|-------|
| CREATE TABLE | Planned | 2 |
| DROP TABLE | Planned | 2 |
| ALTER TABLE ADD COLUMN | Planned | 2 |
| ALTER TABLE DROP COLUMN | Planned | 2 |
| CREATE INDEX | Planned | 11 |
| CREATE UNIQUE INDEX | Planned | 11 |
| CREATE NULL_FILTERED INDEX | Planned | 11 |
| CREATE VIEW | Planned | 13 |
| CREATE SEQUENCE | Planned | 13 |
| CREATE CHANGE STREAM | Planned | 17d |

### Mutations

| Feature | Status | Phase |
|---------|--------|-------|
| Insert | Planned | 3 |
| Update | Planned | 3 |
| Delete | Planned | 3 |
| InsertOrUpdate | Planned | 3 |
| Replace | Planned | 3 |
| Delete (key range) | Planned | 3 |

### SQL Queries

| Feature | Status | Phase |
|---------|--------|-------|
| SELECT * | Planned | 4 |
| SELECT columns | Planned | 4 |
| WHERE | Planned | 4 |
| ORDER BY | Planned | 4 |
| LIMIT / OFFSET | Planned | 4 |
| Parameterized queries | Planned | 4 |
| JOIN (INNER, LEFT, RIGHT, FULL, CROSS) | Planned | 8 |
| GROUP BY / HAVING | Planned | 8 |
| Aggregate functions | Planned | 8 |
| Subqueries | Planned | 9 |
| WITH / CTE | Planned | 9 |
| UNION / INTERSECT / EXCEPT | Planned | 9 |
| Window functions | Planned | 15 |
| UNNEST | Planned | 15 |

### DML

| Feature | Status | Phase |
|---------|--------|-------|
| INSERT INTO | Planned | 5 |
| UPDATE SET WHERE | Planned | 5 |
| DELETE FROM WHERE | Planned | 5 |
| INSERT OR IGNORE / UPDATE | Planned | 10 |
| THEN RETURN | Planned | 10 |
| Batch DML | Planned | 10 |

### Transactions

| Feature | Status | Phase |
|---------|--------|-------|
| Read-write transactions | Planned | 6 |
| Read-only transactions | Planned | 6 |
| Rollback | Planned | 6 |
| Retry-on-abort | Planned | 6 |
| Commit timestamps | Planned | 14 |
| Stale reads | Planned | 14 |

### DI Integration

| Feature | Status | Phase |
|---------|--------|-------|
| AddInMemorySpanner() | Planned | 7 |
| OnServerCreated callback | Planned | 7 |
| OnDatabaseCreated callback | Planned | 7 |

### Observability

| Feature | Status | Phase |
|---------|--------|-------|
| Fault injection | Planned | 16 |
| Request logging | Planned | 16 |
| Query logging | Planned | 16 |
| State persistence | Planned | 16 |

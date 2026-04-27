# Change Streams

> **Applies to**: Spanner.InMemoryEmulator v1.0.18+

## Overview

Change streams are schema objects that track data changes (inserts, updates, deletes) to specified tables and columns. The in-memory emulator supports change stream DDL and INFORMATION_SCHEMA metadata.

## Supported Features

### DDL

```sql
-- Watch entire database
CREATE CHANGE STREAM EverythingStream FOR ALL;

-- Watch specific tables
CREATE CHANGE STREAM TableStream FOR MyTable;

-- Watch specific columns
CREATE CHANGE STREAM ColStream FOR MyTable(Name, Email);

-- With options
CREATE CHANGE STREAM FullStream FOR ALL
  OPTIONS (retention_period = '7d', value_capture_type = 'NEW_ROW');

-- Suspended (watches nothing)
CREATE CHANGE STREAM SuspendedStream;

-- Modify
ALTER CHANGE STREAM MyStream SET FOR ALL;
ALTER CHANGE STREAM MyStream DROP FOR ALL;
ALTER CHANGE STREAM MyStream SET OPTIONS (retention_period = '36h');

-- Remove
DROP CHANGE STREAM MyStream;
```

### INFORMATION_SCHEMA

The following virtual tables are supported:

| Table | Description |
|-------|-------------|
| `CHANGE_STREAMS` | Lists all change streams with CHANGE_STREAM_NAME and ALL columns |
| `CHANGE_STREAM_TABLES` | Lists tables watched by each change stream |
| `CHANGE_STREAM_COLUMNS` | Lists columns watched by each change stream |
| `CHANGE_STREAM_OPTIONS` | Lists OPTIONS for each change stream |

```sql
-- List all change streams
SELECT CHANGE_STREAM_NAME, `ALL` FROM INFORMATION_SCHEMA.CHANGE_STREAMS;

-- List watched tables for a specific stream
SELECT TABLE_NAME FROM INFORMATION_SCHEMA.CHANGE_STREAM_TABLES
WHERE CHANGE_STREAM_NAME = 'MyStream';
```

## Not Yet Supported

The following change stream features are planned for future releases:

- **Data change recording**: Capturing before/after images of modified rows
- **Change stream TVF**: `READ_<StreamName>()` table-valued function for querying change records
- **Heartbeat records**: Periodic timestamp markers
- **Child partition records**: Partition split/merge notifications
- **Value capture type enforcement**: OLD_AND_NEW_VALUES, NEW_VALUES, NEW_ROW, NEW_ROW_AND_OLD_VALUES filtering

## See Also

- [Feature Comparison](Feature-Comparison) — Full feature parity matrix
- [SQL Queries](SQL-Queries) — Supported SQL functions

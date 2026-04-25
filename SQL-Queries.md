# SQL Queries

> **Applies to**: Spanner.InMemoryEmulator v0.1.0+

## Overview

The emulator includes a GoogleSQL parser and query executor built with [Superpower](https://github.com/datalust/superpower) parser combinators.

## Supported Syntax

### SELECT

```sql
SELECT column1, column2, expression AS alias
FROM table_name
WHERE condition
ORDER BY column ASC|DESC
LIMIT count OFFSET skip
```

### Operators

| Category | Operators |
|----------|----------|
| Comparison | `=`, `!=`, `<>`, `<`, `>`, `<=`, `>=` |
| Logical | `AND`, `OR`, `NOT` |
| Arithmetic | `+`, `-`, `*`, `/` |
| String | `\|\|` (concatenation) |
| Null | `IS NULL`, `IS NOT NULL` |
| Range | `BETWEEN ... AND ...` |
| Set | `IN (...)` |
| Pattern | `LIKE` |
| Null coalesce | `COALESCE`, `IFNULL`, `??` |

### JOINs (Phase 8)

```sql
SELECT * FROM A INNER JOIN B ON A.id = B.a_id
SELECT * FROM A LEFT JOIN B ON A.id = B.a_id
SELECT * FROM A RIGHT JOIN B ON A.id = B.a_id
SELECT * FROM A FULL OUTER JOIN B ON A.id = B.a_id
SELECT * FROM A CROSS JOIN B
```

### Aggregates (Phase 8)

```sql
SELECT COUNT(*), SUM(amount), AVG(score), MIN(date), MAX(date)
FROM table
GROUP BY category
HAVING COUNT(*) > 1
```

### Subqueries (Phase 9)

```sql
SELECT * FROM A WHERE id IN (SELECT a_id FROM B)
SELECT *, (SELECT COUNT(*) FROM B WHERE B.a_id = A.id) AS count FROM A
```

### DML Statements (Phase 5)

```sql
INSERT INTO table (col1, col2) VALUES (val1, val2)
UPDATE table SET col1 = val1 WHERE condition
DELETE FROM table WHERE condition
```

## Parameterized Queries

```csharp
var cmd = connection.CreateSelectCommand(
    "SELECT * FROM Users WHERE UserId = @id AND Name = @name");
cmd.Parameters.Add("id", SpannerDbType.Int64, 1L);
cmd.Parameters.Add("name", SpannerDbType.String, "Alice");
```

## Known Limitations

- Query optimizer hints are parsed but ignored
- Some edge cases in three-value logic (NULL handling) may differ
- Complex correlated subqueries may have limitations

See [Features](Features) for the current implementation status of each query feature.

## See Also

- [Features](Features) — Full feature matrix
- [DML vs Mutations](DML-vs-Mutations) — When to use which write path

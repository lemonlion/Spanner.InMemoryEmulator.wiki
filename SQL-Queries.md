# SQL Queries

> **Applies to**: Spanner.InMemoryEmulator v1.0.0+

## Overview

The emulator includes a comprehensive GoogleSQL parser and query executor built with [Superpower](https://github.com/datalust/superpower) parser combinators. It supports 100+ built-in functions and all major query constructs.

## Supported Syntax

### SELECT

```sql
SELECT column1, column2, expression AS alias
FROM table_name
WHERE condition
ORDER BY column ASC|DESC
LIMIT count OFFSET skip
```

### DISTINCT

```sql
SELECT DISTINCT category FROM Products
```

### Operators

| Category | Operators |
|----------|----------|
| Comparison | `=`, `!=`, `<>`, `<`, `>`, `<=`, `>=` |
| Logical | `AND`, `OR`, `NOT` |
| Arithmetic | `+`, `-`, `*`, `/` |
| String | `\|\|` (concatenation) |
| Null | `IS NULL`, `IS NOT NULL`, `IS TRUE`, `IS FALSE` |
| Range | `BETWEEN ... AND ...` |
| Set | `IN (...)`, `NOT IN (...)` |
| Pattern | `LIKE` |
| Null coalesce | `COALESCE`, `IFNULL`, `??` |
| Ternary | `IF(cond, a, b)`, `CASE WHEN ... THEN ... END` |

### JOINs

```sql
SELECT * FROM A INNER JOIN B ON A.id = B.a_id
SELECT * FROM A LEFT JOIN B ON A.id = B.a_id
SELECT * FROM A RIGHT JOIN B ON A.id = B.a_id
SELECT * FROM A FULL OUTER JOIN B ON A.id = B.a_id
SELECT * FROM A CROSS JOIN B
```

### Aggregates

```sql
SELECT COUNT(*), SUM(amount), AVG(score), MIN(date), MAX(date)
FROM table
GROUP BY category
HAVING COUNT(*) > 1
```

Additional aggregate functions: `COUNT(DISTINCT)`, `ANY_VALUE`, `ARRAY_AGG`, `STRING_AGG`, `COUNTIF`, `LOGICAL_AND`, `LOGICAL_OR`, `BIT_AND`, `BIT_OR`, `BIT_XOR`.

### Subqueries

```sql
-- Scalar subquery
SELECT *, (SELECT COUNT(*) FROM B WHERE B.a_id = A.id) AS count FROM A

-- IN subquery
SELECT * FROM A WHERE id IN (SELECT a_id FROM B)

-- EXISTS subquery
SELECT * FROM A WHERE EXISTS (SELECT 1 FROM B WHERE B.a_id = A.id)

-- ARRAY subquery
SELECT ARRAY(SELECT Name FROM Users WHERE Active = TRUE)
```

### Common Table Expressions (CTEs)

```sql
WITH active_users AS (
    SELECT * FROM Users WHERE Active = TRUE
)
SELECT * FROM active_users ORDER BY Name
```

### Set Operations

```sql
SELECT id FROM A UNION ALL SELECT id FROM B
SELECT id FROM A UNION DISTINCT SELECT id FROM B
SELECT id FROM A INTERSECT DISTINCT SELECT id FROM B
SELECT id FROM A EXCEPT ALL SELECT id FROM B
```

### Window Functions

```sql
SELECT
    Name,
    ROW_NUMBER() OVER (ORDER BY Score DESC) AS rank,
    LAG(Score) OVER (ORDER BY Score) AS prev_score,
    SUM(Score) OVER (PARTITION BY Team) AS team_total
FROM Players
```

Supported window functions: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, and all aggregate functions (`SUM`, `AVG`, `COUNT`, `MIN`, `MAX`) with `OVER` clauses.

### UNNEST

```sql
SELECT * FROM Users WHERE UserId IN UNNEST(@ids)
SELECT elem FROM UNNEST([1, 2, 3]) AS elem
```

### STRUCT and ARRAY

```sql
SELECT STRUCT(1 AS x, 'hello' AS y)
SELECT [1, 2, 3] AS arr
SELECT arr[OFFSET(0)], arr[ORDINAL(1)]
```

### DML Statements

```sql
INSERT INTO table (col1, col2) VALUES (val1, val2)
INSERT INTO table (col1, col2) SELECT col1, col2 FROM other_table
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

## Built-in Functions (100+)

See the [Features](Features) page for the complete list of supported functions across all categories:

- **String**: 30+ functions (LENGTH, SUBSTR, CONCAT, REGEXP_CONTAINS, FORMAT, etc.)
- **Math**: 25+ functions (ABS, ROUND, SQRT, POW, SAFE_DIVIDE, etc.)
- **Date/Time**: 25+ functions (EXTRACT, TIMESTAMP_ADD, FORMAT_TIMESTAMP, etc.)
- **Aggregate**: 15+ functions (COUNT, SUM, AVG, ARRAY_AGG, STRING_AGG, etc.)
- **Array**: 6 functions (ARRAY_LENGTH, ARRAY_CONCAT, GENERATE_ARRAY, etc.)
- **JSON**: 6 functions (JSON_VALUE, JSON_QUERY, TO_JSON_STRING, etc.)
- **Conversion**: CAST, SAFE_CAST
- **Conditional**: COALESCE, IFNULL, NULLIF, IF, CASE
- **Sequence**: GET_NEXT_SEQUENCE_VALUE, GET_INTERNAL_SEQUENCE_STATE
- **Window**: ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, FIRST_VALUE, LAST_VALUE

## Known Limitations

- Query optimizer hints are parsed but ignored
- THEN RETURN clause is not yet supported

See [Known Limitations](Known-Limitations) for the full list.

## See Also

- [Features](Features) — Full feature matrix with all functions listed
- [DML vs Mutations](DML-vs-Mutations) — When to use which write path

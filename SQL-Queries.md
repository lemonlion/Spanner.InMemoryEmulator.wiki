# SQL Queries

> **Applies to**: InMemoryEmulator.Spanner v1.0.10+

## Overview

The emulator includes a comprehensive GoogleSQL parser and query executor built with [Superpower](https://github.com/datalust/superpower) parser combinators. It supports 180+ built-in functions and all major query constructs.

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

Additional aggregate functions: `COUNT(DISTINCT)`, `ANY_VALUE`, `ARRAY_AGG`, `STRING_AGG`, `COUNTIF`, `LOGICAL_AND`, `LOGICAL_OR`, `BIT_AND`, `BIT_OR`, `BIT_XOR`, `STDDEV`, `STDDEV_SAMP`, `VAR_SAMP`, `VARIANCE`, `ARRAY_CONCAT_AGG`.

#### Aggregate Clauses

All aggregate functions support optional clauses per the [Spanner aggregate function calls](https://cloud.google.com/spanner/docs/reference/standard-sql/aggregate-function-calls) spec:

```sql
-- DISTINCT
SELECT COUNT(DISTINCT category) FROM Products

-- IGNORE/RESPECT NULLS (ARRAY_AGG)
SELECT ARRAY_AGG(val IGNORE NULLS) FROM T
SELECT ARRAY_AGG(val RESPECT NULLS) FROM T

-- HAVING MAX/MIN
SELECT ANY_VALUE(name HAVING MAX score) FROM Players

-- ORDER BY with NULLS FIRST/LAST
SELECT ARRAY_AGG(name ORDER BY score DESC NULLS LAST) FROM Players
SELECT STRING_AGG(name, ',' ORDER BY name ASC NULLS FIRST) FROM Players

-- LIMIT
SELECT ARRAY_AGG(name ORDER BY score LIMIT 5) FROM Players
SELECT STRING_AGG(name, ',' ORDER BY name LIMIT 3) FROM Players
SELECT ARRAY_CONCAT_AGG(tags ORDER BY priority LIMIT 2) FROM Posts
```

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

Supported window functions: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, `IS_FIRST`, and all aggregate functions (`SUM`, `AVG`, `COUNT`, `MIN`, `MAX`) with `OVER` clauses.

### QUALIFY

```sql
-- Filter rows after window function evaluation
SELECT Name, Score,
    RANK() OVER (ORDER BY Score DESC) AS rk
FROM Players
QUALIFY RANK() OVER (ORDER BY Score DESC) <= 3
```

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

- **String**: 30+ functions (LENGTH, SUBSTR, CONCAT, REGEXP_CONTAINS, FORMAT, CONTAINS_SUBSTR, etc.)
- **Math**: 30+ functions (ABS, ROUND, SQRT, POW, SAFE_DIVIDE, SIN, COS, TAN, etc.)
- **Date/Time**: 25+ functions (EXTRACT, TIMESTAMP_ADD, FORMAT_TIMESTAMP, etc.)
- **Aggregate**: 20+ functions (COUNT, SUM, AVG, ARRAY_AGG, STDDEV, VARIANCE, etc.)
- **Array**: 8+ functions (ARRAY_LENGTH, ARRAY_CONCAT, GENERATE_ARRAY, ARRAY_IS_DISTINCT, etc.)
- **JSON**: 25+ functions (JSON_VALUE, JSON_QUERY, TO_JSON_STRING, BOOL, INT64, FLOAT64, STRING, LAX_*, JSON_ARRAY, JSON_OBJECT, JSON_STRIP_NULLS, JSON_VALUE_ARRAY, JSON_ARRAY_APPEND, JSON_ARRAY_INSERT, JSON_CONTAINS, JSON_REMOVE, SAFE_TO_JSON, FLOAT64_ARRAY, INT64_ARRAY, BOOL_ARRAY, STRING_ARRAY, etc.)
- **Conversion**: CAST, SAFE_CAST, TO_BASE64, FROM_BASE64, TO_BASE32, FROM_BASE32
- **Conditional**: COALESCE, IFNULL, NULLIF, IF, CASE, GENERATE_UUID
- **SAFE. prefix**: Wraps any function to return NULL on error instead of failing
- **Sequence**: GET_NEXT_SEQUENCE_VALUE, GET_INTERNAL_SEQUENCE_STATE
- **Window**: ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, FIRST_VALUE, LAST_VALUE, IS_FIRST
- **NET**: NET.HOST, NET.PUBLIC_SUFFIX, NET.REG_DOMAIN, NET.IP_FROM_STRING, NET.IP_TO_STRING, NET.SAFE_IP_FROM_STRING, NET.IP_NET_MASK, NET.IP_TRUNC, NET.IPV4_FROM_INT64, NET.IPV4_TO_INT64
- **Vector**: COSINE_DISTANCE, EUCLIDEAN_DISTANCE, DOT_PRODUCT, APPROX_COSINE_DISTANCE, APPROX_EUCLIDEAN_DISTANCE, APPROX_DOT_PRODUCT (APPROX variants compute exact brute-force results; `options` named arg accepted but ignored)
- **Full-text search**: SEARCH, SEARCH_SUBSTRING, SEARCH_NGRAMS, SCORE, SCORE_NGRAMS, SNIPPET, TOKEN, TOKENIZE_FULLTEXT, TOKENIZE_SUBSTRING, TOKENIZE_NGRAMS, TOKENIZE_NUMBER, TOKENIZE_BOOL, TOKENIZE_JSON, TOKENLIST_CONCAT, DEBUG_TOKENLIST (all approximate — see [Known Limitations](Known-Limitations))

## Known Limitations

- Query optimizer hints are parsed but ignored
- THEN RETURN clause is not yet supported

See [Known Limitations](Known-Limitations) for the full list.

## See Also

- [Features](Features) — Full feature matrix with all functions listed
- [DML vs Mutations](DML-vs-Mutations) — When to use which write path

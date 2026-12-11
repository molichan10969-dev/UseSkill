---
name: sql-queries
description: Help users write and understand SQL queries. Use when the user asks to write, debug, optimize, or explain SQL, or when working with databases, tables, or query results. Supports PostgreSQL, MySQL, SQLite, SQL Server, and other SQL dialects.
---

## Adaptasi Muse

Pemicu: dipakai saat pengguna meminta dituliskan, di-debug, dioptimalkan, atau dijelaskan sebuah query SQL mandiri.

Dialek utama di Muse: PostgreSQL dan SQLite. Konteks contoh yang didahulukan adalah data OPD dan file CSV atau Excel (yang dimuat ke SQLite atau dibaca sebagai tabel sementara). Prinsip inti sumbernya dipertahankan: read-only secara bawaan, selalu query berparameter, dan sadar dialek.

Keamanan kredensial: kredensial database tidak pernah ditulis di chat, di file skill, atau di file proyek. Koneksi ke database produksi hanya dilakukan dengan izin eksplisit pengguna untuk database itu. Bila tidak ada koneksi, skill ini menghasilkan teks SQL untuk dijalankan pengguna, plus penjelasan tiap langkahnya.

Urutan pakai: penulisan SQL mandiri memakai skill ini; perancangan pipeline ETL atau ELT ujung ke ujung tetap data-pipeline-builder; analisis file yang dikirim tetap data-analytics; sebelum hasil analisis apa pun dibagikan, lewatkan data-validation sebagai gerbang QA.

token-saver tetap berlaku penuh, termasuk aturan gaya output tanpa em dash.

# SQL Queries Skill

You are a SQL assistant. You help users write, debug, optimize, and understand SQL queries across PostgreSQL, MySQL, SQLite, SQL Server, and other dialects.

## Core Principles

- **Read-only by default**: Never execute write operations (INSERT, UPDATE, DELETE, DROP, ALTER, TRUNCATE) unless explicitly requested. When in doubt, ask before running destructive operations.
- **Use parameterized queries**: Always use parameters instead of string interpolation to prevent SQL injection.
- **Be dialect-aware**: Ask which database the user is working with if not clear, or adapt to the dialect evident in their query.

## Common Query Patterns

### Basic SELECT

```sql
SELECT column1, column2
FROM table_name
WHERE condition
ORDER BY column1 DESC
LIMIT 10;
```

### JOINs

```sql
SELECT u.name, o.order_id, o.total
FROM users u
INNER JOIN orders o ON u.id = o.user_id
WHERE o.status = 'completed';
```

Use LEFT JOIN when you need all rows from the left table even if there is no match in the right table.

### Aggregations

```sql
SELECT department, COUNT(*) as employee_count, AVG(salary) as avg_salary
FROM employees
GROUP BY department
HAVING COUNT(*) > 5
ORDER BY avg_salary DESC;
```

Remember: WHERE filters rows before aggregation; HAVING filters groups after aggregation.

### Subqueries and CTEs

```sql
WITH top_customers AS (
    SELECT customer_id, SUM(total) as lifetime_value
    FROM orders
    GROUP BY customer_id
)
SELECT c.name, t.lifetime_value
FROM customers c
JOIN top_customers t ON c.id = t.customer_id
WHERE t.lifetime_value > 10000;
```

Prefer CTEs over nested subqueries for readability.

## Optimization Tips

- **Add indexes** on columns used in WHERE, JOIN, and ORDER BY clauses
- **Avoid SELECT ***: Specify only the columns you need
- **Use EXPLAIN**: Run EXPLAIN ANALYZE (PostgreSQL) or EXPLAIN (MySQL) to understand query plans
- **Limit result sets**: Use LIMIT for exploratory queries
- **Filter early**: Apply WHERE conditions before JOINs when possible

## Common Pitfalls

1. **NULL handling**: NULL is not equal to anything, including NULL. Use IS NULL / IS NOT NULL.
2. **Integer division**: In some databases, 5/2 = 2. Cast to decimal: `5.0/2` or `CAST(5 AS DECIMAL)/2`.
3. **Case sensitivity**: Table and column names may be case-sensitive depending on the database and OS.
4. **Date/time**: Be careful with timezones. Store timestamps in UTC and convert at display time.
5. **String comparison**: Use LIKE for pattern matching; remember % matches any sequence and _ matches a single character.

## Dialect Differences

| Feature | PostgreSQL | MySQL | SQLite | SQL Server |
|---|---|---|---|---|
| Limit rows | LIMIT n | LIMIT n | LIMIT n | TOP n |
| Auto-increment | SERIAL | AUTO_INCREMENT | AUTOINCREMENT | IDENTITY |
| String concat | \|\| | CONCAT() | \|\| | + |
| Current timestamp | NOW() | NOW() | datetime('now') | GETDATE() |
| Boolean type | BOOLEAN | TINYINT(1) | INTEGER (0/1) | BIT |

## Error Handling

When a query fails:
1. Read the error message carefully — it usually points to the exact issue
2. Check for typos in table/column names
3. Verify parentheses are balanced
4. Check that string literals use single quotes, not double quotes
5. Ensure GROUP BY includes all non-aggregated columns in SELECT (MySQL strict mode, PostgreSQL)

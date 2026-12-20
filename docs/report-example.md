# How much did each service earn?

[Leer en español](report-example.es.md) · [Back to the API](../README.md)

This small example adapts [topServicios](../services/reportesService.js#L176) to synthetic data. Two common table expressions (CTEs) supply all the rows inside one statement. It creates no persistent tables.

## Query

Run the full statement in MySQL 8 or a version of SQLite with CTE support. Amounts are in Costa Rican colones. The interval includes all of October and stops just before November begins.

```sql
WITH payments (id, paid, paid_at) AS (
  SELECT 1, 1, '2026-10-01 00:00:00' UNION ALL
  SELECT 2, 1, '2026-10-31 23:59:59' UNION ALL
  SELECT 3, 0, '2026-10-16 12:00:00' UNION ALL
  SELECT 4, 1, '2026-11-01 00:00:00'
),
items (id, service, qty, unit_price) AS (
  SELECT 1, 'Exam',    1, 15000 UNION ALL
  SELECT 1, 'Vaccine', 2,  8000 UNION ALL
  SELECT 2, 'Exam',    1, 15000 UNION ALL
  SELECT 3, 'Vaccine', 1,  8000 UNION ALL
  SELECT 4, 'Exam',    1, 15000
)
SELECT i.service, SUM(i.qty) AS units,
       SUM(i.qty * i.unit_price) AS revenue
FROM items AS i
JOIN payments AS p ON p.id = i.id
WHERE p.paid = 1
  AND p.paid_at >= '2026-10-01'
  AND p.paid_at <  '2026-11-01'
GROUP BY i.service
ORDER BY revenue DESC;
```

## Expected result

| service | units | revenue |
| --- | ---: | ---: |
| Exam | 2 | 30000 |
| Vaccine | 2 | 16000 |

Total revenue is **₡46,000**. Payment 1 covers one exam and two vaccines. Payment 2 covers an exam in the final second of the month. Record 3 is unpaid and payment 4 falls in November.

## Two checks

- Mark record 3 as paid. Vaccine revenue should rise to ₡24,000 and exam revenue should stay the same.
- From the original data, move the exclusive cutoff to 2 November. Exam revenue should rise to ₡45,000.

The application query uses the veterinary schema, bound date parameters and a row limit. This example isolates grouping and date filtering.

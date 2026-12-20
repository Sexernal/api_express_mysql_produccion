# ¿Cuánto se cobró por servicio?

[Read in English](report-example.md) · [Volver a la API](../README.es.md)

Ejemplo reducido de [topServicios](../services/reportesService.js#L176). Usa datos ficticios y dos expresiones de tabla comunes (CTE) que solo existen durante la sentencia. No crea ni modifica tablas persistentes.

## Consulta

Ejecutá la sentencia completa en MySQL 8 o en SQLite con soporte para CTE. Las cantidades están en colones. El intervalo va desde el inicio de octubre hasta el inicio de noviembre, sin incluir este último.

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

## Resultado esperado

| service | units | revenue |
| --- | ---: | ---: |
| Exam | 2 | 30000 |
| Vaccine | 2 | 16000 |

El total es **₡46 000**. La ficha 1 aporta una consulta y dos vacunas. La ficha 2 aporta la consulta del último segundo del mes. La 3 sigue pendiente de pago y la 4 se cobró en noviembre.

## Dos comprobaciones

- Si cambiás la ficha 3 de pendiente a pagada, el ingreso por vacunas sube a ₡24 000. Las consultas mantienen el mismo total.
- Si ampliás el límite superior al 2 de noviembre, sin aplicar el cambio anterior, el ingreso por consultas sube a ₡45 000.

La consulta real usa los nombres del esquema veterinario, parámetros de fecha y un límite de filas. Este ejercicio aísla la agrupación y el filtro de fechas.

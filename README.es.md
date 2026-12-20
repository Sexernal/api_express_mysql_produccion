# API de gestión veterinaria

[Read in English](README.md)

**Node.js · Express 5 · MySQL** — El [portal del personal](https://github.com/Sexernal/sistema_veterinario/tree/update-2026-02-07-ultima-subida) y la [aplicación móvil de los propietarios](https://github.com/Sexernal/sistema_veterinario_mobile) comparten esta API REST. Desarrollé los tres componentes como parte de mi práctica profesional individual.

![Flujo de datos de los reportes · MySQL → construirReporte() → JSON  /  PDF  /  CSV](docs/flow.svg)

## Cómo se calculan los reportes

El panel web, el PDF y el CSV usan el mismo [servicio de reportes](services/reportesService.js). Para calcular los ingresos, la consulta relaciona los detalles de cada servicio con las fichas cobradas, filtra por fecha de pago y agrupa por servicio. El filtro incluye todo el último día.

[Probá la consulta con datos ficticios](docs/report-example.es.md). Solo necesitás un editor SQL compatible, sin acceso a la base de la clínica.

## Recorrido por el código

| Tarea | Archivos para empezar |
| --- | --- |
| Consultar horarios y reservar una cita | [Rutas](routes/citasRoutes.js) · [Lógica de citas](controllers/citasController.js) |
| Consultar expedientes y vacunas | [Fichas médicas](controllers/medicalController.js) · [Vacunación](controllers/vacunasController.js) |
| Comparar los ingresos y la cantidad de citas | [Consultas SQL](services/reportesService.js#L176) · [Formatos de salida](controllers/reportesController.js) |
| Programar recordatorios | [Tarea programada](jobs/recordatoriosJob.js) · [Servicio de correo](services/emailService.js) |

## Ejecución local

Revisá los [requisitos de instalación](INSTALL.es.md). El archivo SQL incluido cubre el módulo inicial de usuarios. Para probar el flujo veterinario completo se necesita un esquema compatible y cuentas de prueba. El proyecto académico no ofrece cuentas públicas de demostración.

Las [rutas de reportes](routes/reportesRoutes.js) requieren el permiso `reportes.ver`. Con el prefijo predeterminado, una consulta mensual sería `GET /api/v1/reportes/resumen?desde=2026-10-01&hasta=2026-10-31`. El PDF y el CSV usan los mismos parámetros de fecha.

**Comprobación manual.** En un entorno local, compará los ingresos del mismo período en los tres formatos. Un ítem pendiente de pago debe aportar cero.

El proyecto declara la licencia ISC en [package.json](package.json).

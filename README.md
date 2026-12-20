# Veterinary clinic API

[Leer en español](README.es.md)

**Node.js · Express 5 · MySQL** — REST API shared by a [staff portal](https://github.com/Sexernal/sistema_veterinario/tree/update-2026-02-07-ultima-subida) and a [mobile app for pet owners](https://github.com/Sexernal/sistema_veterinario_mobile). I built the three components for my individual university placement.

![Report data flow · MySQL → construirReporte() → JSON  /  PDF  /  CSV](docs/flow.svg)

## How the reports work

The web dashboard, PDF and CSV all call the same [report builder](services/reportesService.js). To calculate revenue, the query joins billed items to paid records, filters by payment date and groups the results by service. The end date includes the entire last day.

[Try a self-contained SQL example](docs/report-example.md) with synthetic data. It runs without the clinic database or an API account.

## Explore the code

| Task | Start here |
| --- | --- |
| Look up available times and book an appointment | [Routes](routes/citasRoutes.js) · [Booking logic](controllers/citasController.js) |
| Review clinical records and vaccines | [Medical records](controllers/medicalController.js) · [Vaccinations](controllers/vacunasController.js) |
| Compare service revenue and appointment counts | [SQL queries](services/reportesService.js#L176) · [Output formats](controllers/reportesController.js) |
| Schedule reminders | [Scheduled task](jobs/recordatoriosJob.js) · [Email service](services/emailService.js) |

## Running locally

Read the [setup and prerequisites](INSTALL.md) first. The included SQL file covers the initial user module only. The full veterinary workflow requires a compatible schema and test accounts. This is an academic project, with no public demo account.

The API exposes [report routes](routes/reportesRoutes.js) for users with the `reportes.ver` permission. With the default prefix, the summary route accepts a date range such as `GET /api/v1/reportes/resumen?desde=2026-10-01&hasta=2026-10-31`. The PDF and CSV routes use the same date parameters.

**Manual check.** With a local fixture, compare the revenue totals for the same period in all three formats. An unpaid item must contribute zero.

The ISC license is declared in [package.json](package.json).

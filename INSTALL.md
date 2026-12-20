# Local development

[Leer en español](INSTALL.es.md) · [Back to project](README.md)

To review the reporting logic without a server, start with the [standalone SQL example](docs/report-example.md).

## Prerequisites

Use Node.js, npm and an isolated MySQL database that contains synthetic records. [docs/database.sql](docs/database.sql) sets up an earlier user module. It does not supply the veterinary schema. Do not import that file into an existing database as an upgrade.

The complete app needs compatible tables for owners, pets, appointments, medical records, billing, staff permissions and other modules. The repository does not include a complete migration or demo accounts.

## Configuration

1. Clone the repository and install its dependencies.

   ```sh
   git clone https://github.com/Sexernal/api_express_mysql_produccion.git
   cd api_express_mysql_produccion
   npm install
   ```

2. Provide development-only values in an untracked `.env` in the project root. See [database configuration](config/database.js) and [application entry point](app.js).

   | Component | Settings |
   | --- | --- |
   | Database | `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` |
   | Server | `PORT` (default 3000), `API_PREFIX` (default `/api/v1`) |
   | Authentication | `JWT_SECRET`, `JWT_EXPIRES_IN`, `MASTER_PASSWORD` |
   | Email | `EMAIL_USER`, `EMAIL_APP_PASSWORD` |
   | Media uploads | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` |

3. Use test services and synthetic recipients only. Starting the server also starts the [reminder job](jobs/recordatoriosJob.js).

4. Start the server with `npm run dev` or `npm start`. With the default port, open `http://localhost:3000/health`. Inspect `services.database` to check the database connection. A working connection alone does not verify the schema.

The project has no configured automated test suite. The checks in the documentation are manual examples.

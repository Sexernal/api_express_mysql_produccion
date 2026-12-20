# Desarrollo local

[Read in English](INSTALL.md) · [Volver al proyecto](README.es.md)

Para revisar la lógica de reportes sin iniciar un servidor, usá el [ejemplo SQL independiente](docs/report-example.es.md).

## Requisitos

Usá Node.js, npm y una base MySQL aislada con datos ficticios. [docs/database.sql](docs/database.sql) prepara un módulo de usuarios anterior. No contiene el esquema veterinario completo. Evitá importarlo como actualización sobre una base existente.

La aplicación completa requiere tablas compatibles para propietarios, mascotas, citas, expedientes, cobros, permisos del personal y otros módulos. El repositorio no incluye una migración completa ni cuentas de demostración.

## Configuración

1. Cloná el repositorio e instalá sus dependencias.

   ```sh
   git clone https://github.com/Sexernal/api_express_mysql_produccion.git
   cd api_express_mysql_produccion
   npm install
   ```

2. Configurá valores exclusivos de desarrollo en un archivo `.env` local fuera del control de versiones. Revisá la [configuración de base de datos](config/database.js) y el [inicio de la aplicación](app.js).

   | Componente | Variables |
   | --- | --- |
   | Base de datos | `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` |
   | Servidor | `PORT` (3000 por defecto), `API_PREFIX` (`/api/v1` por defecto) |
   | Autenticación | `JWT_SECRET`, `JWT_EXPIRES_IN`, `MASTER_PASSWORD` |
   | Correo | `EMAIL_USER`, `EMAIL_APP_PASSWORD` |
   | Archivos multimedia | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` |

3. Usá servicios y destinatarios de prueba. Al iniciar el servidor se activa la [tarea de recordatorios](jobs/recordatoriosJob.js).

4. Ejecutá `npm run dev` o `npm start`. Con el puerto predeterminado, abrí `http://localhost:3000/health`. Revisá `services.database` para comprobar la conexión. Una conexión correcta por sí sola no valida el esquema.

El proyecto no tiene una batería de pruebas automáticas configurada. Los ejemplos de la documentación son comprobaciones manuales.

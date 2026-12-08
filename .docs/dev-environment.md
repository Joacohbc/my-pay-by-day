# Entorno de Desarrollo, Docker y Despliegue

## 1. Entorno de desarrollo local

El proyecto incluye configuración de `devcontainer-cli` (`devcontainer.config.json`) con **Java 17 (Temurin) + Maven**, **Node.js LTS (fnm) + pnpm** y **GitHub CLI**.

### Ejecución individual de servicios (desarrollo)

| Servicio | Directorio | Comando | Puerto / URL |
| --- | --- | --- | --- |
| **Backend (Quarkus)** | `mypaybyday/` | `./mvnw quarkus:dev` | `http://localhost:8080` (Dev UI: `/q/dev/`, Swagger: `/q/swagger-ui`, OpenAPI: `/q/openapi`) |
| **Frontend (Vite)** | `frontend/` | `pnpm dev` | `http://localhost:5173` |
| **Chatbot (Hono)** | `chatbot/` | `pnpm dev` | Puerto definido en `chatbot/src/config.ts` |

### Variables de entorno
- Desarrollo local con Docker: copiar `.env.local.example` a `.env`.
- Producción autoalojada: copiar `.env.example` a `.env`.
- Variables críticas:
  - `DB_FIELD_ENCRYPTION_KEY`: clave de cifrado de campos SQLite en backend.
  - `AI_PROVIDER` (`openrouter` o `vertex`), `OPENROUTER_API_KEY` o credenciales de Google Vertex AI (`GOOGLE_VERTEX_PROJECT`, `GOOGLE_VERTEX_LOCATION`, `GOOGLE_VERTEX_CREDENTIALS_JSON`).
  - `APP_LOG_LEVEL`, `LOG_LEVEL`, `VITE_LOG_LEVEL`: niveles de log (por defecto `info`).
  - `APP_DEFAULT_CURRENCY`, `APP_EXCHANGE_RATE_BASE_CURRENCY`: moneda por defecto y moneda base de tasas (`USD`).
  - Opcional: `./config/backend/exchange-rates.env` y `./config/backend/exchange-rates.properties`.

## 2. Stack completo con Docker Compose

- **Construcción local desde código fuente** (`docker-compose.local.yml`):
  - Publica `gateway` en el puerto `80` y `grafana` en el puerto `3000`.
  - Comando: `docker compose -f docker-compose.local.yml up -d --build`.
- **Producción autoalojada** (`docker-compose.yml`):
  - Descarga imágenes multiarquitectura (`linux/amd64`, `linux/arm64`) publicadas en GHCR por `.github/workflows/docker-build.yml` (`gateway`, `frontend`, `chatbot`, `backend`, `markitdown`).
  - Sin puertos expuestos en el host: el acceso se canaliza mediante túnel de Cloudflare hacia el `gateway` (`https://<dominio>`, `/api`, `/grafana/`).
  - La pila de observabilidad (`loki`, `alloy`, `grafana`) es opcional; el gateway resuelve Grafana por petición.

### Preparación obligatoria de carpetas persistentes (`./data`)

Los contenedores `backend` y `chatbot` se ejecutan con usuario no-root **UID/GID `10001:10001`**. Debido al modo `WAL` de SQLite (archivos `-wal` y `-shm`), el directorio completo debe ser escribible por ese usuario antes de iniciar el stack:

```bash
mkdir -p data/backend data/chatbot
sudo chown -R 10001:10001 data
sudo chmod -R u+rwX data
```

## 3. Solución de problemas frecuentes

| Síntoma | Causa | Solución |
| --- | --- | --- |
| `not a directory: Are you trying to mount a directory onto a file?` en `alloy` o `loki` | El archivo `docker/observability/config.alloy` (o `loki-config.yml`) no existía en el host al iniciar y Docker creó un directorio vacío en su lugar. | `docker compose down`, verificar y eliminar el directorio vacío (`rm -rf docker/observability/config.alloy`), restaurar desde git (`git checkout -- docker/observability/config.alloy`) y ejecutar `docker compose up -d`. |
| `Permission denied` o `SQLITE_READONLY_DIRECTORY` en `backend` o `chatbot` | `./data/backend` o `./data/chatbot` pertenecen a `root` u otro UID distinto de `10001`. | `docker compose down`, ejecutar `sudo chown -R 10001:10001 data && sudo chmod -R u+rwX data`, y levantar con `docker compose up -d`. |
| El chatbot rechaza peticiones al arrancar | `verifyProviderConnection()` falló al validar conectividad con el proveedor de IA configurado. | Revisar `AI_PROVIDER` y las credenciales (`OPENROUTER_API_KEY` o Vertex AI) en `.env`. |
| `pnpm tsc` pasa sin detectar errores en `frontend/` | Se ejecutó `tsc --noEmit` sobre el `tsconfig.json` raíz con `"files": []`. | Usar siempre `pnpm tsc -b` o `pnpm build`. |

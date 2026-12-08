# Estrategia de Pruebas y Verificación

## 1. Matriz de verificación por servicio

El proyecto valida calidad a través de cinco workflows de CI (`.github/workflows/`) que deben poder reproducirse localmente antes de integrar cambios:

| Alcance | Comando local | Qué verifica | Workflow CI |
| --- | --- | --- | --- |
| **Backend (compilación + tests + ArchUnit)** | `(cd mypaybyday && ./mvnw clean compile && ./mvnw verify)` | Compilación Java 17, tests unitarios/integración de servicios, `MigrationsBootTest` y `ResourceOpenApiArchTest`. | `backend-ci.yml` |
| **Esquema SQLite / Flyway** | `./mypaybyday/scripts/verify-schema-baseline.sh` | Aplica `V1..Vn` sobre BD vacía y compara con entidades JPA vía `diff_schema.py` (cero deriva). | `schema-baseline-ci.yml` |
| **Contratos OpenAPI y herramientas IA** | `(cd mypaybyday && ./mvnw package -DskipTests) && (cd chatbot && pnpm gen:api:check && pnpm gen:tools:check && pnpm typecheck)` | Sincronía de `chatbot/src/backend/schema.d.ts`, `frontend/src/lib/chat/toolManifest.generated.ts` y tipos TS del chatbot. | `api-contract-ci.yml` |
| **Frontend (lint + typecheck + build)** | `(cd frontend && pnpm lint && pnpm build)` | ESLint (incluidas importaciones absolutas `@/`), `tsc -b` y empaquetado Vite. | `frontend-ci.yml` |
| **Auditoría i18n (3 stacks)** | `(cd frontend && node scripts/i18n-audit.mjs --ci --summary) && (cd mypaybyday && node scripts/i18n-audit.mjs --ci --summary) && (cd chatbot && node scripts/i18n-audit.mjs --ci --summary)` | Paridad EN/ES y ausencia de claves huérfanas o faltantes en los tres servicios. | `i18n-audit.yml` |
| **Imports Java** | `(cd mypaybyday && ./mvnw impsort:check)` | Orden y limpieza de imports según `impsort-maven-plugin`. | — |

## 2. Suites del backend (`mypaybyday/src/test/`)

- **Reglas de arquitectura (`architecture/ResourceOpenApiArchTest.java`)**: asegura con ArchUnit que todo endpoint JAX-RS en `resource/` declare `@Operation` y `@APIResponse`/`@APIResponses` para evitar corrupción del contrato OpenAPI.
- **Migraciones (`schema/MigrationsBootTest.java`)**: arranca sobre una base SQLite limpia (`%test` desactiva `baseline-on-migrate` y limpia al inicio) para verificar que `V1__baseline.sql` y las migraciones posteriores aplican sin errores.
- **Validadores y lógica de dominio (`validation/`, `service/`)**: cubren regex de validación, confirmaciones/fusiones de borradores y eventos, totales, planes de pago, multimoneda/tasas (incluyendo fixture HTML de BROU en `src/test/resources/exchange-rate/brou-cotizaciones.html`), formato de correos (`EmailFileFormatTest`) e importación de archivos heredados (`LegacyArchiveImportTest`).

## 3. Reglas de prueba

- **Corrección de errores**: toda corrección de un bug en lógica de dominio, validación o serialización debe incluir un test que lo reproduzca antes o junto con el parche.
- **Verificación de tipos en Frontend**: ejecutar siempre `pnpm tsc -b` o `pnpm build`; **nunca** `tsc --noEmit` (devuelve éxito falso por `"files": []` en `frontend/tsconfig.json`).
- **Aislamiento de tests**: los tests del backend usan base limpia del perfil `%test`; nunca apuntar tests contra `./data/backend/mypaybyday.db`.

# Arquitectura del Sistema

## 1. Visión general y topología

El repositorio agrupa cinco servicios de aplicación (desplegados vía Docker Compose) más un stack de observabilidad basado únicamente en logs:

```mermaid
flowchart LR
    User["Usuario (PWA / Navegador)"] --> Gateway["gateway (Nginx :80)"]
    Gateway --> Frontend["frontend (React 19 + Vite SPA)"]
    Gateway --> Backend["mypaybyday (Quarkus Java 17 :8080)"]
    Gateway --> Chatbot["chatbot (Hono + Vercel AI SDK)"]
    Backend --> SQLiteB[("SQLite mypaybyday.db")]
    Backend --> MarkItDown["markitdown (:8590)"]
    Chatbot --> Backend
    Chatbot --> SQLiteC[("SQLite chatbot.db")]
    Chatbot --> LLM["OpenRouter / Google Vertex AI"]
    Alloy["Grafana Alloy"] --> Loki["Loki"] --> Grafana["Grafana (:3000)"]
```

| Servicio | Carpeta | Stack | Responsabilidad principal |
| --- | --- | --- | --- |
| **Gateway** | `docker/gateway/` | Nginx | Enrutamiento unificado, límites de carga (`MYPAYBYDAY_FILES_MAX_SIZE`) y punto de entrada HTTP. |
| **Frontend** | `frontend/` | React 19, TypeScript, Vite, Tailwind CSS, TanStack Query, Zustand | Interfaz PWA, traducción de zonas horarias, cola offline y cliente de chat/formularios asistidos. |
| **Backend** | `mypaybyday/` | Java 17, Quarkus 3, Hibernate Panache, SQLite, Flyway | Único propietario de escritura del libro contable, cifrado a nivel de campo, OpenAPI y tareas programadas. |
| **Chatbot** | `chatbot/` | Node 22, TypeScript, Hono, Vercel AI SDK, `openapi-fetch`, SQLite | Orquestación de LLM (OpenRouter / Vertex AI), herramientas tipadas, memoria a largo plazo y tareas de agente. |
| **MarkItDown** | `docker/backend/markitdown/` | Sidecar HTTP (`:8590`) | Conversión de documentos y HTML de correos electrónicos a Markdown. |
| **Observabilidad** | `docker/observability/` | Grafana Alloy, Loki, Grafana | Recolección de logs JSON de contenedores, normalización y cuatro dashboards LogQL. |

## 2. Límites de comunicación no negociables

- **Propiedad única del libro contable**: `mypaybyday` es el único propietario de escritura de todas las entidades financieras. `chatbot` siempre lee y muta datos financieros a través de la API HTTP de `mypaybyday` usando el cliente tipado `openapi-fetch` (`chatbot/src/backend/schema.d.ts`).
- **Aislamiento del envoltorio (*Wrapper Isolation*)**: la UI solo expone `Events` y `Templates`. Las `Transactions` y `LineItems` son gestionadas exclusivamente por el motor del backend.
- **Capas internas del backend**: `resource/` nunca inyecta ni llama a `repository/`; toda operación pasa por `service/`, que a su vez invoca `validation/*Validator` antes de persistir. Todo método público de `service/` recibe y devuelve DTOs (`dto/`), nunca entidades JPA.
- **Contratos generados**: `chatbot/src/backend/schema.d.ts` (generado desde OpenAPI) y `frontend/src/lib/chat/toolManifest.generated.ts` (generado desde `chatbot/src/tools/`) nunca se editan manualmente.

## 3. Pipelines transversales

### Manejo centralizado de errores (Backend)
Los recursos JAX-RS **nunca** capturan excepciones, ni verifican `null`, ni construyen respuestas de error:
- `enums/ErrorKind` define el mapeo único a estado HTTP (`NOT_FOUND`→404, `CONFLICT`→409, `VALIDATION`/`INTEGRITY`/`LIMIT`/`BUSINESS`→400, `TECHNICAL`→500).
- `MsgKey.errorKind()` deriva el `ErrorKind` del nombre de la constante (`*_NOT_FOUND`, `*_IN_USE`, etc.).
- `ApiExceptionMapper`, `ConstraintViolationExceptionMapper` y `InvalidPayloadValueExceptionMapper` traducen cualquier fallo mediante `ApiErrorTranslator` al sobre único `ErrorResponseDto` (`{"error": "<mensaje localizado>"}`) y escriben `errorKind` en el MDC.
- Todo `@APIResponse` 4xx/5xx debe declarar `ErrorResponseDto` como esquema para que el cliente generado tipe correctamente el error.

### Estrategia híbrida de fechas y zona horaria
- **Backend**: `BaseEntity` guarda `createdAt`/`updatedAt` como `Instant` (UTC absoluto). Las fechas de negocio usan `LocalDateTime` o `LocalDate` (tiempo de reloj de pared, sin desplazamiento de zona horaria). `TimezoneFilter` lee el encabezado `X-Timezone` en `TimezoneContext`.
- **Frontend**: consulta `/api/config` para conocer la zona del servidor (`UTC`) y usa la zona del usuario (`localStorage["user-timezone"]`). `frontend/src/services/api.ts` intercepta las cargas salientes convirtiendo cadenas locales `YYYY-MM-DDTHH:mm:ss` a UTC y convierte las respuestas entrantes de vuelta a la zona local del usuario.
- **Headers de contexto**: toda petición desde `api.ts` y los hooks de chat (`useChatUI`, `useEntityChat`, `useFormPatchChat`) incluye `X-Timezone`, `X-Language` y `X-Currency`.

### Cifrado a nivel de campo
- El paquete `mypaybyday/src/main/java/com/mypaybyday/crypto/` provee conversores JPA para cifrar cadenas y decimales sensibles en SQLite usando la variable de entorno `DB_FIELD_ENCRYPTION_KEY`.

### Archivos y correos electrónicos como archivos
- Un correo electrónico no es una entidad propia: se almacena como un `FileEntity` cuyo contenido es JSON (`subject`, `from`, `to`, `messageDate`, `markdownBody`, `textBody`) con tipo MIME `application/vnd.mypaybyday.email+json` (`EmailFileFormat.MIME_TYPE` en backend y `EMAIL_MIME_TYPE` en `frontend/src/lib/fileUtils.ts` deben permanecer idénticos) y nombre `<subject>.email`.
- `POST /files/emails` ingiere correos vía API únicamente; si llega HTML sin texto plano y el sidecar `markitdown` no está disponible, la petición se rechaza en lugar de guardar un correo vacío.
- `EmailFileFormat.renderMarkdown` persiste el `markdownContent` en ingesta mediante `FileService.storeConvertedFile`, sirviendo de capa de compatibilidad para la IA y la vista previa genérica.
- `GET /files/{id}/email` devuelve `EmailFileDto` para que `EmailPreview` reciba `messageDate` procesado por el interceptor de zona horaria de `api.ts` sin parsear el archivo en el cliente.

## 4. Decisiones de arquitectura (`D1..D12`)

| ID | Decisión | Motivo y alternativa descartada |
| --- | --- | --- |
| **D1** | *Wrapper Pattern* (`Event` envuelve 1:1 a `Transaction`) | Separa la intención humana de la matemática contable. Evita que la UI manipule apuntes desequilibrados. |
| **D2** | Modelo unificado `FinanceNode` + inmutabilidad por archivo | Trata cuentas propias, comercios y contactos como nodos homogéneos, eliminando entidades separadas de "Deuda". Archivar preserva saldos históricos. |
| **D3** | Independencia temporal de `TimePeriod` | Consultar eventos dinámicamente por fecha lógica permite mover fechas sin actualizar claves foráneas ni desincronizar presupuestos. |
| **D4** | SQLite (pool `max-size=1`, modo `WAL`) con esquema propiedad exclusiva de Flyway | Despliegue simple autoalojado sin servidor de BD externo; `generation=none` y `baseline-on-migrate=true` protegen datos reales existentes frente a cambios destructivos de Hibernate. |
| **D5** | Sobre de error único `ErrorResponseDto` + `MsgKey.errorKind()` | Evita divergencias entre recursos y garantiza que `frontend` y `chatbot` lean siempre la clave superior `error`. |
| **D6** | Estrategia híbrida de fechas (`Instant` auditoría, `LocalDateTime`/`LocalDate` negocio, conversión en `api.ts`) | Previene errores de límite de día y el problema del viajero sin acoplar el motor contable a zonas horarias. |
| **D7** | Metadatos de herramientas de IA inline en `KindedTool.ui` + manifiesto generado | El compilador de TypeScript impide omitir metadatos de UI/i18n/invalidación; elimina mapas duplicados mantenidos a mano en el frontend. |
| **D8** | Los adjuntos de IA viajan como `fileIds`, nunca como Base64 | Permite enlazar descargas reales en el historial de chat y reutilizar el Markdown preconvertido sin retransferir binarios. |
| **D9** | Correos almacenados como `File` JSON + Markdown preconvertido | Reutiliza el pipeline de archivos, adjuntos y previsualización sin crear un agregado paralelo. |
| **D10** | Observabilidad basada solo en logs (Alloy → Loki → Grafana, sin Prometheus) | Aplicación monousuario autoalojada: mide fallos que corrompen el libro contable o pierden datos offline sin sobrecarga de un backend de métricas. |
| **D11** | Cifrado a nivel de campo en SQLite (`DB_FIELD_ENCRYPTION_KEY`) | Protege los datos financieros en reposo en el archivo SQLite del host. |
| **D12** | Alcance monousuario autoalojado con protección en el borde (túnel Cloudflare) | Elimina complejidad de multitenancy en el modelo de datos; la autenticación se delega al perímetro de acceso. |

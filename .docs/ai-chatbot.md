# Servicio de IA y Contratos del Chatbot

El servicio `chatbot/` (Node 22, TypeScript, Hono, Vercel AI SDK) soporta **OpenRouter** (`@openrouter/ai-sdk-provider`) y **Google Vertex AI** (`@ai-sdk/google-vertex`), y se comunica con `mypaybyday` mediante `openapi-fetch`.

## 1. Cliente OpenAPI tipado (`schema.d.ts`)

- `chatbot/src/backend/schema.d.ts` se genera a partir del OpenAPI del backend (`mypaybyday/target/openapi/openapi.json`).
- **Nunca editar `schema.d.ts` a mano.** Tras cualquier cambio en endpoints o DTOs de `mypaybyday`:
  1. En `mypaybyday/`: `./mvnw package -DskipTests`
  2. En `chatbot/`: `pnpm gen:api`
- CI (`api-contract-ci.yml`) falla ante cualquier deriva mediante `pnpm gen:api:check`.

## 2. Sincronización de herramientas de IA (`KindedTool.ui`)

- Toda herramienta en `chatbot/src/tools/` declara sus metadatos de interfaz inline mediante el campo obligatorio `ui` en `KindedTool` (`chatbot/src/tools/types.ts`):
  - `CacheDomain` que invalida en el frontend;
  - si aplica parches al formulario abierto en pantalla (`patchesForm`);
  - etiquetas de progreso en inglés y español (`ui.label`).
- El compilador de TypeScript impide compilar una herramienta que omita `ui`.
- El frontend **nunca** mantiene mapas manuales por herramienta. Ejecutar `pnpm gen:tools` en `chatbot/` regenera `frontend/src/lib/chat/toolManifest.generated.ts`, que alimenta:
  - invalidación de caché (`frontend/src/lib/chat/toolInvalidation.ts`),
  - nombres de herramientas de parche (`PATCH_TOOL_NAMES` en `useEntityChat.ts`),
  - traducciones `chat.tools.*` (integradas en `en.ts`/`es.ts`),
  - etiquetas amigables en `ChatMessage.tsx` y progreso de subagentes (`chatbot/src/tools/delegate.ts`).
- **Regla**: al añadir, eliminar o modificar una herramienta o sus metadatos, ejecutar `pnpm gen:tools` y confirmar `toolManifest.generated.ts` en el mismo cambio. CI verifica con `pnpm gen:tools:check`.

## 3. Sincronización de acciones de texto (`TextAction`)

- Al añadir, eliminar o modificar una acción de texto de IA (`TextAction` en `chatbot/src/routes/text.ts` y `frontend/src/services/ai.service.ts`), se deben actualizar `AiSettingsPage.tsx` y `aiPromptsStore.ts` en el mismo cambio para que todas las acciones disponibles tengan su prompt configurable por el usuario.

## 4. Contexto de usuario y memoria (`RequestContext`)

- Cada petición al chatbot envía `X-Timezone`, `X-Language` y `X-Currency`, resueltos por `requestContextFrom` (`chatbot/src/context.ts`) en `RequestContext { timezone, lang, currency }` (moneda inválida o ausente → `USD`).
- Las tareas en segundo plano persisten los tres campos en la fila `agent_task` al crearse, para que su reanudación conserve el contexto del usuario original.
- **Formato de salida**: `formattingGuidance(lang, currency)` (`chatbot/src/prompts/system.ts`) genera ejemplos `Intl` con el mismo mapeo `en→en-US` / `es→es-ES` que `@/lib/format` en el frontend. Debe incluirse en **todo** prompt de sistema (chat, agente en segundo plano, subagente, extracción vía `styleBlock`, parche de formulario y acciones de texto).
- **Memoria a largo plazo**: `memoriesBlock` inyecta hechos guardados del usuario en todo prompt agéntico con la instrucción de consultarlos antes de preguntar o asumir valores por defecto.
- **Regla**: ningún prompt nuevo puede hardcodear formatos ni omitir `formattingGuidance` (o `styleBlock`) y, si opera sobre datos del usuario, `memoriesBlock`.

## 5. Adjuntos por ID de archivo, nunca Base64

- `POST /ai/extract` acepta `fileIds: number[]`. El cliente sube primero el archivo a `POST /files/base64` y envía el ID resultante.
- `resolveBackendFiles` (`chatbot/src/files/backendFiles.ts`) descarga bytes únicamente para medios que el modelo lee de forma nativa (imágenes, PDFs); los documentos convertibles (incluidos correos `.email`) llegan al modelo como el Markdown ya convertido en el backend (`fetchBackendMarkdown`).
- Un ID no resoluble falla la petición con el mensaje del backend; nunca se descarta silenciosamente.
- **Regla**: todo nuevo punto de entrada de IA con adjuntos debe recibir `fileIds` y resolverlos mediante `resolveBackendFiles`.

## 6. Facturación y telemetría de pasos LLM

- OpenRouter factura **una generación por cada paso** de un bucle de llamadas a herramientas. Por ello, `logLlmGeneration` se dispara en `onStepFinish`, nunca en `onFinish` (donde el AI SDK solo expone el `providerMetadata` del último paso y no corre si el stream se aborta o falla).
- El costo real es `usage.cost + cost_details.upstream_inference_cost`. `llm_run` registra solo latencia del turno y cantidad de generaciones para no duplicar conteos.

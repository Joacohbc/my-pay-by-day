# Observabilidad, Logging y Telemetría

## 1. Vocabulario unificado de niveles y logging

Los tres servicios comparten el vocabulario `silent | error | warn | info | debug | trace` con valor por defecto **`info`**:

| Servicio | Variable de entorno | Notas |
| --- | --- | --- |
| **Backend (Quarkus)** | `APP_LOG_LEVEL` | Enlazada a `quarkus.log.category."com.mypaybyday".level` (emite en mayúsculas). |
| **Chatbot** | `LOG_LEVEL` | Logger propio en `chatbot/src/logging/logger.ts` (`LOG_FORMAT`, `LOG_TIMESTAMPS`, `LOG_MAX_FIELD_CHARS`). |
| **Frontend** | `VITE_LOG_LEVEL` | Inyectada en tiempo de ejecución en `/env.js` por `entrypoint.sh` (o `import.meta.env` en dev). |

- **Normalización en ingesta**: Grafana Alloy (`docker/observability/config.alloy`) convierte `level` a minúsculas (`ToLower`); ni el código ni los dashboards deben asumir mayúsculas o minúsculas.
- **Correlación extremo a extremo**: el encabezado `X-Request-Id` se propaga entre Gateway, Frontend, Backend (`%X{requestId}`) y Chatbot (`requestStore.ts`).
- **Frontend sin `console.*`**: usar siempre `logger` o `apiLogger` desde `@/lib/logger` (única excepción: el log de fallo de transporte interno de `errorReporter` para evitar bucles).
- **Envío automático de errores a Loki**: `logger.error(...)` y los fallos globales de TanStack Query/Mutation (`App.tsx` vía `apiLogger`) se almacenan en `errorLogStore` y se envían a `/client-logs` con campo `kind` (`error`, `unhandledrejection`, `react`, `caught`, `api`).
  - Pasar identificadores de baja cardinalidad en el segundo argumento (`chatId`, `fileId`, `status`), nunca DTOs completos ni datos sensibles.
  - **Evitar envíos duplicados**: un `catch` alrededor de `useMutation`/`useQuery` no debe llamar a `logger.error` (el `onError` global ya lo envía como `kind: 'api'`). Usar `logger.error` en `catch` solo para llamadas directas fuera de hooks, APIs del navegador o parseo.

## 2. Métricas derivadas exclusivamente de logs

No existe Prometheus, Micrometer ni `prom-client`. **Loki es la única fuente de datos** y toda métrica se calcula con LogQL a partir de líneas de log.

### Criterio de inclusión (aplicación monousuario autoalojada)
- **Medir lo que puede corromper el libro contable sin que el usuario lo note**: fallos en generación de suscripciones o eventos offline varados sin sincronizar.
- **No medir saturación de infraestructura** (heap, GC, RSS, hilos, disco) ni **Core Web Vitals** (LCP/INP/CLS): en un entorno monousuario no aportan señal accionable.

### Reglas de cardinalidad y LogQL
1. **Disciplina de cardinalidad**: nuevos discriminadores van a `stage.structured_metadata` en `docker/observability/config.alloy`, **nunca** a `stage.labels`. Las rutas se envían parametrizadas (`/events/123` → `/events/:id`).
2. **Eventos crudos muestreados, no percentiles precalculados**: emitir líneas por evento y calcular percentiles con `quantile_over_time(...)` sobre `unwrap`.
3. **No colisionar con etiquetas existentes**: `discovery.relabel` publica `job="docker"`; por eso el scheduler usa `job_name` y `job_time_ms` (nunca `time_ms`).
4. **Variables de dashboard vacías**: los filtros de etiqueta (`| x =~ "$v"`) requieren valor por defecto `.*`; los filtros de línea (`|= "$v"`) requieren `""`.
5. **`count_over_time` cuenta líneas, no peticiones**: restringir a la línea representativa (por ejemplo `| resource != ""` para peticiones backend) para que los heartbeats no inflen conteos por `source`.
6. **Cero explícito**: las estadísticas de error/fallo terminan en `or vector(0)` para distinguir un cero sano de una tubería caída.
7. **Aislamiento de buffers**: `rumReporter.ts` usa su propio buffer en memoria, separado del buffer persistido en IndexedDB de `errorLogStore`, para que la telemetría nunca desaloje errores.
8. **Unidad facturable en LLM**: registrar costos y tokens por paso en `onStepFinish`, nunca agregados en `onFinish` ([ai-chatbot.md §6](./ai-chatbot.md#6-facturación-y-telemetría-de-pasos-llm)).

> **Regla obligatoria**: al añadir cualquier señal o campo nuevo en logs, añadirlo también al bloque `structured_metadata` de `docker/observability/config.alloy` en el mismo cambio.

## 3. Heartbeats y telemetría de cliente

- **Heartbeats de disponibilidad**: `RuntimeHeartbeatLogger` (backend) y `chatbot/src/logging/heartbeat.ts` emiten 1 línea/minuto solo con `uptime_s`. Nunca añadir métricas de runtime al heartbeat.
- **Telemetría de cliente (`frontend/src/lib/rumReporter.ts`)**: se envía por `/client-logs` (nginx imprime el JSON a stdout; `VITE_LOG_LEVEL=silent` la desactiva). Dos formas (`level: "info"`):
  - `kind: "api-timing"`: emitida desde el punto único `timedFetch` en `frontend/src/services/api.ts`. Muestreo del 10 %, pero **fallos y llamadas > 1 s se envían siempre** (contar fallos absolutos, nunca tasas sobre el total muestreado). Clasifica `failureKind`: `aborted`, `network`, `edge` (error sin `X-Request-Id`), `api`.
  - `kind: "offline-queue"`: emitida al arrancar desde `onRehydrateStorage` cuando la cola offline no está vacía; la señal crítica es `oldestAgeHours`.

## 4. Dashboards de Grafana

Existen exactamente **cuatro** dashboards provisionados en `docker/observability/grafana/provisioning/`:

| Dashboard | Alcance exclusivo |
| --- | --- |
| `MPBD — System` | Tráfico y errores entre servicios, códigos HTTP, traza de una petición por `X-Request-Id` y disponibilidad (heartbeats, uptime, 5xx del gateway; los paneles de disponibilidad ignoran `$service`). |
| `MPBD — Backend` | Peticiones, latencia y errores por endpoint, más trabajos programados (`SystemJob` / generación de suscripciones). |
| `MPBD — Chatbot` | Trabajo saliente del chatbot: generaciones LLM, llamadas al backend, herramientas, `agent_task`, tokens, costo OpenRouter y fallos LLM/agente. |
| `MPBD — Frontend` | Separación explícita entre **servidor SPA** (nginx de estáticos, sin `/api/*`) y **cliente navegador** (`failureKind`, latencia extremo a extremo, errores JS y cola offline). |

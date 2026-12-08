# Producto y Flujos Funcionales

## 1. Propósito y actores

**My Pay By Day** es una aplicación web progresiva (PWA) de finanzas personales, **monousuario y autoalojada**, que registra ingresos, gastos y transferencias sobre un motor de contabilidad por partida doble oculto detrás de una interfaz orientada a la intención del usuario.

- **Usuario único (propietario)**: registra gastos diarios, presupuestos, suscripciones, planes de pago, archivos adjuntos y consultas en lenguaje natural mediante IA desde escritorio o móvil (con soporte offline en el navegador).
- **Integraciones externas de ingesta**: reenviadores automáticos de correo electrónico que envían notificaciones bancarias directamente a `POST /files/emails` (flujo exclusivamente vía API).

## 2. Flujos funcionales principales

### Registro de eventos y plantillas (*Wrapper Pattern*)
1. El usuario crea un **Evento** (manual, desde una **Plantilla**, confirmando un **Borrador** o mediante el **Chatbot de IA**).
2. El backend traduce el Evento de forma atómica en una `Transaction` con múltiples `LineItems` validando la suma cero (`Orígenes = Destinos`).
3. Las **Plantillas** preconfiguran nodos origen/destino, categoría, etiquetas y modificadores matemáticos opcionales (por ejemplo, añadir un porcentaje de propina) para reducir la fricción de captura.

### Presupuestos y periodos flexibles
- Los **Periodos de tiempo** (`TimePeriod`) agrupan límites por categoría y metas de ahorro entre una fecha de inicio y una de fin arbitrarias.
- Al cambiar la fecha lógica de un Evento, su impacto presupuestario se refleja automáticamente en el periodo correspondiente sin modificar claves foráneas.

### Suscripciones y planes de pago
- Las **Suscripciones** generan Eventos periódicos a partir de una Plantilla mediante tareas programadas del backend.
- Los **Planes de pagos** (`PaymentPlan`) modelan pagos en cuotas con seguimiento de ítems individuales (`PaymentPlanItem`).

### Multimoneda y tasas de cambio
- El sistema soporta múltiples monedas (`CurrencyEntity`), tasas de cambio históricas (`ExchangeRateEntity`), refresco programado (`ExchangeRateRefreshScheduleEntity`, con proveedor BROU configurable) y recálculo retroactivo de conversiones (`ConversionRecalculationEntity`).

### Borradores, fusión y detección de duplicados
- Los borradores (`DraftEntity`) permiten acumular eventos propuestos (por ejemplo, desde extracción con IA) para revisarlos, fusionarlos (`DraftMergeService`) o confirmarlos en lote (`DraftConfirmBatch`).
- La detección de duplicados inspecciona eventos, categorías y etiquetas según `DuplicateDetectionSettingsEntity`.

### Asistente de IA, extracción y correo electrónico
- **Chat y formularios asistidos**: conversación con herramientas tipadas, parches directos al formulario abierto en pantalla y tareas en segundo plano.
- **Extracción desde adjuntos y voz**: transcripción de audio y análisis de recibos, PDFs o correos convertidos a Markdown mediante el sidecar `markitdown`.
- **Ingesta de correos**: un flujo externo publica correos JSON en `POST /files/emails`; el backend genera el Markdown en ingesta para que tanto la vista previa como la IA los lean sin lógica especial.

### Modo offline e importación/exportación
- El frontend mantiene una cola local persistida en IndexedDB (`pendingEventsStore`) para eventos creados sin conexión y reporta su antigüedad al rehidratar.
- `DataTransferResource` / `DataTransferService` exportan e importan el estado completo remapeando identificadores y reportando eventos omitidos sin abortar la importación global.

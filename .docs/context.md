# Glosario de Dominio (Lenguaje Ubicuo)

Vocabulario canónico de **My Pay By Day**. Todo identificador de código, DTO, ruta y documentación debe usar estos términos con exactitud.

| Término | Código | Definición breve |
| --- | --- | --- |
| **Nodo financiero** | `FinanceNodeEntity` | Entidad capaz de retener, enviar o recibir valor: cuenta propia (liquidez), entidad externa (ingresos/gastos) o contacto (deudas/préstamos). Nunca se elimina físicamente si posee apuntes; solo se archiva ([domain-model.md](./domain-model.md#1-entidades-y-reglas-de-oro)). |
| **Evento** | `FinanceEventEntity` | Envoltorio legible por el usuario (*Wrapper Pattern*) alrededor de una única `Transaction`. Contiene descripción, fecha lógica, categoría, etiquetas y adjuntos ([domain-model.md](./domain-model.md#1-entidades-y-reglas-de-oro)). |
| **Transacción** | `FinanceTransactionEntity` | Contenedor contable interno generado 1:1 por un `Event`. Garantiza la regla de suma cero (`Orígenes = Destinos`). Nunca se expone directamente en la UI ([domain-model.md](./domain-model.md#1-entidades-y-reglas-de-oro)). |
| **Apunte / Línea** | `FinanceLineItemEntity` | Movimiento atómico de valor dentro de una `Transaction` que vincula un `FinanceNode` con un monto. No almacena categoría ni etiquetas ([domain-model.md](./domain-model.md#1-entidades-y-reglas-de-oro)). |
| **Plantilla** | `TemplateEntity` | Configuración reutilizable para crear un `Event` rápidamente (nodos, categoría, etiquetas y modificadores matemáticos opcionales) ([product.md](./product.md#2-flujos-funcionales-principales)). |
| **Periodo de tiempo** | `TimePeriodEntity` | Contenedor flexible de presupuesto y meta de ahorro (`startDate`, `endDate`, límites por categoría en `TimePeriodBudgetEntity`). Se asocia dinámicamente por fecha lógica del `Event`, sin clave foránea ([domain-model.md](./domain-model.md#1-entidades-y-reglas-de-oro)). |
| **Suscripción** | `SubscriptionEntity` | Acuerdo recurrente respaldado por una `Template` que genera un `Event` automáticamente en cada ciclo de facturación ([product.md](./product.md#2-flujos-funcionales-principales)). |
| **Plan de pagos** | `PaymentPlanEntity`, `PaymentPlanItemEntity` | Cuotas o pagos escalonados vinculados a una plantilla y rango temporal ([domain-model.md](./domain-model.md#2-extensiones-del-dominio)). |
| **Borrador** | `DraftEntity` | Evento preliminar (manual o extraído por IA) pendiente de confirmación, fusión o descarte antes de impactar el libro contable ([product.md](./product.md#2-flujos-funcionales-principales)). |
| **Registro de duplicado** | `DuplicateRecordEntity` | Detección de posibles duplicados en eventos, categorías o etiquetas gobernada por `DuplicateDetectionSettingsEntity` ([domain-model.md](./domain-model.md#2-extensiones-del-dominio)). |
| **Conversión y recálculo** | `CurrencyEntity`, `ExchangeRateEntity`, `TransactionConversionEntity`, `ConversionRecalculationEntity` | Soporte multimoneda con tasas de cambio (incluyendo proveedor BROU y recálculo retroactivo programable) ([domain-model.md](./domain-model.md#2-extensiones-del-dominio)). |
| **Grupo de etiquetas** | `TagGroupEntity` | Agrupación visual y organizativa de `TagEntity` ([domain-model.md](./domain-model.md#2-extensiones-del-dominio)). |
| **Archivo y correo como archivo** | `FileEntity`, `EmailFileFormat` | Adjuntos almacenados en backend. Los correos electrónicos se guardan como `File` con MIME `application/vnd.mypaybyday.email+json` y Markdown preconvertido ([architecture.md](./architecture.md#3-pipelines-transversales)). |
| **Trabajo del sistema** | `SystemJobEntity` | Registro de ejecución de tareas programadas del backend (suscripciones, refresco de tasas) ([observability.md](./observability.md#4-dashboards-de-grafana)). |
| **Tarea de agente** | `agent_task` (SQLite de `chatbot`) | Ejecución asíncrona en segundo plano del servicio `chatbot` que persiste `timezone`, `lang` y `currency` del usuario ([ai-chatbot.md](./ai-chatbot.md#4-contexto-de-usuario-y-memoria)). |
| **Memoria a largo plazo** | `longTerm` (`chatbot/src/memory/`) | Hechos guardados del usuario inyectados mediante `memoriesBlock` en los prompts agénticos ([ai-chatbot.md](./ai-chatbot.md#4-contexto-de-usuario-y-memoria)). |

# Modelo de Dominio, Base de Datos y Migraciones

## 1. Entidades y reglas de oro

El modelo financiero vive en `mypaybyday/src/main/java/com/mypaybyday/entity/`. Todas las entidades extienden `BaseEntity` (`createdAt`, `updatedAt` como `Instant` en UTC).

### Entidades núcleo
- **`FinanceNodeEntity`**: representa cuentas propias (liquidez), entidades externas (ingresos/gastos) y contactos (deudas/préstamos). Puede tener una categoría por defecto, pero la categoría final siempre se confirma a nivel de `Event`.
- **`FinanceEventEntity`**: envoltorio legible por el usuario que posee descripción, fecha lógica, categoría (`CategoryEntity`), etiquetas (`TagEntity`), adjuntos (`FileEntity`) y una relación 1:1 con `FinanceTransactionEntity`.
- **`FinanceTransactionEntity` y `FinanceLineItemEntity`**: capa contable estricta. Cada `LineItem` vincula un `FinanceNode` con un monto y **nunca** almacena categoría ni etiquetas (se derivan del `Event` padre).
- **`TemplateEntity`**: plantilla con configuración estática (nodos, categoría, etiquetas) y modificadores dinámicos para generar eventos.
- **`TimePeriodEntity` y `TimePeriodBudgetEntity`**: contenedores flexibles de presupuesto (`startDate`, `endDate`, límite global, meta de ahorro y límites por categoría).
- **`SubscriptionEntity`**: acuerdos recurrentes que usan una `Template` para generar eventos en cada ciclo.

### Reglas de oro no negociables
1. **Aislamiento del envoltorio (*Wrapper Isolation*)**: la UI solo opera sobre `Events` y `Templates`; `Transaction` y `LineItems` pertenecen exclusivamente al backend.
2. **Regla de suma cero (*Zero-Sum Rule*)**: dentro de toda `Transaction`, la suma de todos los montos de origen debe ser exactamente igual a la suma de todos los montos de destino.
3. **Independencia temporal**: `Event` nunca tiene una clave foránea hacia `TimePeriod`; la pertenencia se calcula consultando la fecha lógica del `Event`.
4. **Inmutabilidad de nodos**: un `FinanceNode` con `LineItems` asociados no puede eliminarse físicamente (`409 Conflict` vía `MsgKey` `*_IN_USE`); solo puede archivarse para preservar saldos históricos.

## 2. Extensiones del dominio

| Agregado | Entidades | Propósito |
| --- | --- | --- |
| **Multimoneda y tasas** | `CurrencyEntity`, `ExchangeRateEntity`, `ExchangeRateRefreshScheduleEntity`, `TransactionConversionEntity`, `ConversionRecalculationEntity` | Gestión de monedas, moneda base, tasas de cambio (incluyendo proveedor BROU) y recálculo retroactivo de conversiones. |
| **Planes de pagos** | `PaymentPlanEntity`, `PaymentPlanItemEntity` | Cuotas vinculadas a plantilla y rango de fechas. |
| **Borradores y duplicados** | `DraftEntity`, `DuplicateRecordEntity`, `DuplicateEventRecordEntity`, `DuplicateCategoryRecordEntity`, `DuplicateTagRecordEntity`, `DuplicateDetectionSettingsEntity` | Eventos pendientes de confirmación/fusión y detección configurable de duplicados. |
| **Organización y soporte** | `TagGroupEntity`, `SelectionHistoryEntity`, `FileEntity`, `SystemJobEntity` | Agrupación de etiquetas, ordenamiento por uso frecuente, archivos/correos y registro de tareas programadas. |

## 3. Invariantes de `DataTransferService` (importación/exportación)

`DataTransferService.importAll` reutiliza los mismos servicios y validadores que los endpoints CRUD:
- **Remapeo de IDs**: la importación remapea todos los identificadores para evitar colisiones; nunca se debe asumir que un ID importado se conserva.
- **Tolerancia por evento**: los eventos que fallan validación durante la importación se omiten y se reportan en `DataTransferResult.skippedEvents`, nunca abortan la importación global.
- **Sincronización obligatoria**: al añadir un campo a una entidad, cambiar una regla de validación o introducir un nuevo agregado referenciado por eventos, se debe actualizar `DataTransferDto` y `DataTransferService` (exportación e importación) en el mismo cambio.

## 4. Propiedad del esquema y migraciones (Flyway + SQLite)

### Backend (`mypaybyday`)
El esquema de `mypaybyday.db` es propiedad exclusiva de **Flyway** (`quarkus.hibernate-orm.database.generation=none`, `quarkus.flyway.migrate-at-start=true`). Las migraciones viven en `mypaybyday/src/main/resources/db/migration/` (`V1__baseline.sql` hasta `V12__exchange_rate_provider.sql`).

- **Nunca editar una migración ya aplicada**: Flyway valida checksums y fallará al arrancar. Todo cambio de esquema requiere un nuevo archivo `V{n}__descripcion_corta.sql` en el mismo cambio que la entidad JPA.
- **Bases existentes con baseline**: `baseline-on-migrate=true` con `baseline-version=1` marca bases preexistentes como V1 sin borrar datos y aplica desde V2 en adelante.
- **Tests desde cero**: el perfil `%test` deshabilita el baseline y limpia al inicio, por lo que `V1__baseline.sql` debe ser autosuficiente.
- **Limitaciones de `ALTER TABLE` en SQLite**: `ALTER TABLE x ADD COLUMN ...` funciona directamente. Eliminar o alterar columnas/restricciones exige el patrón **crear tabla nueva → copiar datos → eliminar tabla anterior → renombrar** (documentado dentro del propio script SQL).
- **Verificación de deriva de esquema**: ejecutar `./mypaybyday/scripts/verify-schema-baseline.sh` (mismo script que ejecuta `schema-baseline-ci.yml`) para comprobar que las migraciones aplican limpiamente y coinciden exactamente con las entidades JPA.

### Chatbot (`chatbot`)
El servicio `chatbot` mantiene su propia base SQLite (`CHATBOT_DB_PATH`, por defecto `/data/chatbot.db`) para conversaciones, memoria a largo plazo y `agent_task`. Su evolución de esquema se gestiona en `chatbot/src/db/migrations.ts` y `chatbot/src/db/index.ts`.

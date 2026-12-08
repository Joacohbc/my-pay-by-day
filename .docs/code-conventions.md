# Convenciones de Código y Diseño

## 1. Principios universales (`hbc-code-design`)

Aplican a Java (`mypaybyday/`), TypeScript (`frontend/` y `chatbot/`) y scripts auxiliares:

- **Sin comentarios explicativos**: si un bloque necesita un comentario para explicar *qué* hace, refactorizarlo con nombres claros, variables intermedias o extracción de funciones. Únicas excepciones válidas: documentación de API pública, referencia a algoritmo matemático no trivial, o el *por qué* de una decisión externa/optimización medida.
- **Nombrado preciso**: variables como sustantivos concretos (prohibido `data`, `info`, `temp`, `val`); funciones como verbos con una sola responsabilidad; booleanos como preguntas (`isArchived`, `hasLineItems`, `canEdit`); incluir unidades cuando el tipo no las exprese (`timeout_ms`, `oldestAgeHours`); evitar nombres genéricos aislados (`Manager`, `Helper`, `Utils`).
- **Máximo 2 niveles de anidamiento**: usar cláusulas de guarda (*early return*) y extracción de funciones para mantener el flujo principal plano.
- **Composición sobre herencia** e **inyección de dependencias por constructor**.
- **Sin optimización prematura ni sobre-abstracción**: abstraer solo con casos de uso reales demostrados.

## 2. Backend (`mypaybyday/` — Java 17 + Quarkus 3)

### Capas y contratos
- **`resource/`**: solo traducción HTTP (deserialización, llamada a servicio y respuesta). Nunca inyecta repositorios, nunca captura excepciones ni construye respuestas de error ([architecture.md §3](./architecture.md#3-pipelines-transversales)).
- **`service/`**: toda la lógica de negocio, orquestación entre agregados y llamadas a `*Validator.validate(...)` antes de persistir.
  - **Contrato DTO**: todo método público recibe y devuelve DTOs (`dto/`), nunca entidades JPA. Solo métodos *package-private* internos pueden intercambiar entidades entre servicios.
  - **Declaración explícita de `throws BusinessException`**: obligatoria en todo método de `service/` y `validation/` que la lance o propague, aunque sea *unchecked*.
- **`repository/`**: capa fina Panache con llamadas de persistencia y consultas JPQL simples.
- **`validation/`**: un validador por agregado más `RegexValidator`, `DateValidator` y `NumberValidator` (nombres: máx. 255 caracteres; descripciones: máx. 32000 caracteres).

### Convenciones REST y OpenAPI
- Rutas en plural y `kebab-case` (`/events`, `/finance-nodes`, `/time-periods`); sin verbos en la ruta salvo acciones de transición de estado (`POST /finance-nodes/{id}/archive`).
- Códigos estándar: `200 OK`, `201 Created` (con `Location` cuando aplique), `204 No Content`, errores mapeados centralmente (`400`, `404`, `409`, `500`).
- **Anotaciones OpenAPI obligatorias**: cada recurso lleva `@Tag` y cada método público lleva `@Operation` y `@APIResponse`/`@APIResponses` (con `ErrorResponseDto` en 4xx/5xx). `ResourceOpenApiArchTest` falla `./mvnw test` si falta alguna anotación, porque `quarkus-smallrye-openapi` inferiría códigos erróneos y corrompería `chatbot/src/backend/schema.d.ts`.

### Convenciones de entidades JPA
- `@Table` y `@Entity` son las primeras anotaciones de la clase.
- `@Entity(name = "PascalCase")` sin sufijo `Entity` (ejemplo: `@Entity(name = "FinanceEvent")` en `FinanceEventEntity`).
- `@Table` solo cuando existan restricciones o índices adicionales (`uniqueConstraints`, `indexes`), **nunca** con atributo `name` (`CamelCaseToUnderscoresNamingStrategy` deriva `snake_case` automáticamente).
- `@JoinTable` declara `name` explícito en `snake_case` (ejemplo: `finance_event_tag`).
- Usar `Set` (`HashSet`) en lugar de `List` en `@OneToMany` y `@ManyToMany` para evitar borrado y reinserción completa en Hibernate.

### Imports y formato Java
- Usar siempre `import` explícito; nunca nombres completamente cualificados inline salvo ambigüedad entre dos clases con el mismo nombre simple.
- Orden de imports gestionado por `./mvnw impsort:sort` (`./mvnw impsort:check` para validar): `java.*` → `javax.*` → `jakarta.*` → resto → estáticos al final.
- Indentación según `.editorconfig`: **tabs** (tamaño 4) en `*.java`, espacios (4) en `*.xml`/`*.properties`, espacios (2) en `*.yml`/`*.yaml`.
- Estilo manual Java (migrado de `mypaybyday/FORMATTER.md`):
  - Llaves K&R en la misma línea; sin llaves en `if`/`for`/`while` de una sola línea.
  - Dos líneas en blanco entre métodos; una línea en blanco tras la llave de apertura de clase; sin línea en blanco antes de `return`.
  - Cada anotación en su propia línea; cada llamada de *method chaining* en su propia línea; `@param`/`@throws` en la misma línea que su descripción en Javadoc.

## 3. Frontend (`frontend/` — React 19 + TypeScript + Vite)

- **Importaciones absolutas obligatorias**: usar siempre `@/` (`src/`); ESLint (`eslint-plugin-no-relative-import-paths`) prohíbe rutas relativas hacia otros módulos.
- **Iconos**: usar exclusivamente **Material Symbols Outlined** a través de `<Icon name="..." />` (`@/components/ui/Icon`). Nunca escribir `<span className="material-symbols-outlined">` directamente. Si un icono se reutiliza o tiene significado de dominio, extraer un wrapper con nombre en `@/components/ui/Icon.tsx` (ejemplo: `ArchiveIcon`).
- **Logs**: nunca usar `console.*` directamente; usar `logger` o `apiLogger` desde `@/lib/logger` ([observability.md](./observability.md#1-vocabulario-unificado-de-niveles-y-logging)).
- **Verificación de tipos**: ejecutar siempre `pnpm tsc -b` (o `pnpm build`) y `pnpm lint`. **Nunca usar `tsc --noEmit`** en `frontend/`: el `tsconfig.json` raíz declara `"files": []` con referencias de proyecto y `tsc --noEmit` devuelve verde sin comprobar ningún archivo.

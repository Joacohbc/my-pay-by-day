<h1 align="center">My Pay By Day</h1>

<p align="center">
  Aplicación web progresiva (PWA) full-stack, monousuario y autoalojada para gestionar finanzas personales con contabilidad por partida doble, presupuestos flexibles, multimoneda y asistente de IA.
</p>

## Stack tecnológico

- **Frontend (`frontend/`)**: React 19, TypeScript, Vite, Tailwind CSS, TanStack Query, Zustand, React Hook Form, Zod, `react-i18next`.
- **Backend (`mypaybyday/`)**: Java 17, Quarkus 3, Hibernate ORM (Panache), SQLite, Flyway, MicroProfile OpenAPI, cifrado a nivel de campo.
- **Chatbot IA (`chatbot/`)**: Node 22, TypeScript, Hono, Vercel AI SDK (OpenRouter y Google Vertex AI), `openapi-fetch`, SQLite.
- **Infraestructura y observabilidad (`docker/`)**: Nginx Gateway, MarkItDown sidecar, Grafana Alloy, Loki y Grafana.

## Documentación

Toda la documentación técnica y operativa vive en `.docs/`:

- [Producto y flujos funcionales](.docs/product.md)
- [Arquitectura y decisiones (D1–D12)](.docs/architecture.md)
- [Modelo de dominio y migraciones](.docs/domain-model.md)
- [Glosario de dominio](.docs/context.md)
- [Servicio de IA y contratos del chatbot](.docs/ai-chatbot.md)
- [Sistema de diseño](.docs/design.md)
- [Entorno local, Docker e instalación](.docs/dev-environment.md)
- [Pruebas y verificación](.docs/testing.md)
- [Observabilidad y logging](.docs/observability.md)
- [Internacionalización (i18n)](.docs/i18n.md)
- [Convenciones de código](.docs/code-conventions.md)

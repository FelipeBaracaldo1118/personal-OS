# API v1

Contrato conceptual en PRODUCT_SPEC.md §5.2. Antes de implementar cada módulo, documentar aquí su contrato (OpenAPI o equivalente): rutas, DTOs Zod, códigos de error, idempotencia y versionado optimista.

Respuesta: `{ "data": ..., "meta": { "requestId": "uuid" } }`
Error: `{ "error": { "code", "message", "fields?" }, "meta": { "requestId" } }`

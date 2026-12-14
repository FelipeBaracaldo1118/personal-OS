---
name: api-endpoint
description: Implementar un Route Handler en src/app/api/v1 o una Server Action con autorización por owner, validación Zod, contrato de error, idempotencia y versionado optimista. Usar al crear o modificar cualquier endpoint o mutación.
---

# Endpoint / Server Action

Checklist (spec §5.1–5.2):

1. **Contrato primero**: documentar ruta, DTO Zod de entrada/salida y errores en `docs/api/`.
2. **Auth**: `const principal = await requireUser()` → 401 si no hay sesión. Rechazar `userId` en body/query/headers.
3. **Validación**: `schema.safeParse(body)` → 400 formato / 422 semántica, con `fields` por campo. Límites de tamaño, rangos de fecha acotados, paginación por cursor (`createdAt + id`) con máximo.
4. **Delegar** al caso de uso del módulo; el handler no contiene reglas de negocio.
5. **Recurso ajeno o inexistente** → 404 (consistente, sin revelar existencia).
6. **Mutaciones de alto riesgo** (finalizar sesión, finish workout, confirmar borrador): `Idempotency-Key` + hash del request; misma key con distinto payload → 409.
7. **Concurrencia**: campo `version` / `If-Match`; conflicto → 409 con estado actual.
8. **Respuesta**: `{ data, meta: { requestId } }`; 201 al crear, 204 sin body. Nunca stack traces, SQL ni respuestas crudas de proveedores.
9. **Mutaciones nunca por GET**. Verificar origen en mutaciones (CSRF).
10. **Históricos**: no hay borrado físico por DELETE genérico; usar cancelar/archivar.
11. **Logs**: requestId + código de error, sin contenido personal (notas, pesos, agenda).
12. **Pruebas**: happy path, 400/401/404 ajeno, 409 versión/idempotencia.

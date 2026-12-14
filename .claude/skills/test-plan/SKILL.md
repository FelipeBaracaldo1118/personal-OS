---
name: test-plan
description: Diseñar y escribir las pruebas de una historia (unitarias Vitest, integración con PostgreSQL real, E2E Playwright) cubriendo happy path, negativos, límites, seguridad y accesibilidad. Usar al empezar y al cerrar cualquier historia del backlog.
---

# Plan de pruebas por historia (spec §11)

## 1. Matriz antes de codificar
| Tipo | Casos |
|---|---|
| Happy path | flujo principal según criterio de aceptación |
| Negativos | payload inválido, transición inválida, recurso inexistente |
| Límites | 0, vacío, máximo, cruce de medianoche, denominador cero |
| Seguridad | usuario A sobre recurso de B (404), sin sesión (401), userId inyectado ignorado |
| Concurrencia | doble tap, dos dispositivos, reintento con misma/distinta Idempotency-Key |
| A11y | teclado, labels, foco, 360px, tema oscuro |

## 2. Dónde
- `tests/unit/` funciones puras (tiempo, KPIs, transiciones). Inyectar `now`/timezone.
- `tests/integration/` BD real aislada, fixtures de **dos usuarios**, transacciones y constraints.
- `tests/e2e/` Playwright para los escenarios E2E-xx de la spec (referenciar el ID en el nombre del test).

## 3. Reglas
- Datos sintéticos; nunca apuntar al proyecto de producción.
- No declarar una prueba como aprobada sin ejecutarla; reportar la salida real (comando + resumen).
- Un bug encontrado → test que lo reproduce antes del fix.
- Emulación móvil no sustituye la prueba en Android real: dejarlo anotado como pendiente manual.

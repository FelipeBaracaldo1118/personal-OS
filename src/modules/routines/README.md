# Módulo: routines

**Responsabilidad:** Plantillas versionadas, asignaciones semanales, excepciones y materialización idempotente de ocurrencias en calendar.

**Límites:** Cambiar plantilla solo afecta ocurrencias futuras no editadas.

**Prioridad:** P0 / Incremento 1

Estructura cuando la complejidad lo justifique: `domain/` (tipos y funciones puras) · `application/` (casos de uso) · `persistence/` (repositorio owner-scoped, server-only) · `contracts/` (DTOs Zod) · `ui/` (componentes propios). Un CRUD simple no necesita todas las capas.

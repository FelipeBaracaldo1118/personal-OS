# Módulo: ai

**Responsabilidad:** Adaptador de proveedor neutral, borradores validados con Zod, cuotas y feature flag.

**Límites:** Sin permisos de mutación directa; deshabilitado en P0 (AI_ENABLED=false).

**Prioridad:** P1

Estructura cuando la complejidad lo justifique: `domain/` (tipos y funciones puras) · `application/` (casos de uso) · `persistence/` (repositorio owner-scoped, server-only) · `contracts/` (DTOs Zod) · `ui/` (componentes propios). Un CRUD simple no necesita todas las capas.

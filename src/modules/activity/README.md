# Módulo: activity

**Responsabilidad:** Fuente global del tiempo real: activities + activity_intervals, timer (pausa/reanudar) por timestamps.

**Límites:** Un detalle especializado máximo por actividad. Un timer activo por usuario.

**Prioridad:** P0 / Incremento 2

Estructura cuando la complejidad lo justifique: `domain/` (tipos y funciones puras) · `application/` (casos de uso) · `persistence/` (repositorio owner-scoped, server-only) · `contracts/` (DTOs Zod) · `ui/` (componentes propios). Un CRUD simple no necesita todas las capas.

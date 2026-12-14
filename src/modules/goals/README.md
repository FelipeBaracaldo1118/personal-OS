# Módulo: goals

**Responsabilidad:** Metas, métricas con línea base/target/agregación y mediciones fechadas.

**Límites:** Sin porcentajes de dominio sin evidencia.

**Prioridad:** P0 / Incremento 4

Estructura cuando la complejidad lo justifique: `domain/` (tipos y funciones puras) · `application/` (casos de uso) · `persistence/` (repositorio owner-scoped, server-only) · `contracts/` (DTOs Zod) · `ui/` (componentes propios). Un CRUD simple no necesita todas las capas.

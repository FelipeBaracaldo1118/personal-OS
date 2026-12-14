# Módulo: areas

**Responsabilidad:** Áreas editables por el usuario (Learning, Fitness, Work...) con color y orden.

**Límites:** Sin nombres hardcodeados en código o esquema.

**Prioridad:** P0 / Incremento 1

Estructura cuando la complejidad lo justifique: `domain/` (tipos y funciones puras) · `application/` (casos de uso) · `persistence/` (repositorio owner-scoped, server-only) · `contracts/` (DTOs Zod) · `ui/` (componentes propios). Un CRUD simple no necesita todas las capas.

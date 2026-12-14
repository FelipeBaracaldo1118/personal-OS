# Módulo: projects

**Responsabilidad:** Proyectos, hitos y tareas; vínculos a metas y a bloques del calendario.

**Límites:** Reprogramar no cambia prioridad ni vencimiento. Sin doble conteo de horas.

**Prioridad:** P0 / Incremento 4

Estructura cuando la complejidad lo justifique: `domain/` (tipos y funciones puras) · `application/` (casos de uso) · `persistence/` (repositorio owner-scoped, server-only) · `contracts/` (DTOs Zod) · `ui/` (componentes propios). Un CRUD simple no necesita todas las capas.

# Módulo: fitness

**Responsabilidad:** Catálogo de ejercicios, plantillas versionadas, workouts con snapshot, sets y sesiones deportivas.

**Límites:** Sin prescripción médica/nutricional. Editar plantilla no altera histórico.

**Prioridad:** P0 / Incremento 3

Estructura cuando la complejidad lo justifique: `domain/` (tipos y funciones puras) · `application/` (casos de uso) · `persistence/` (repositorio owner-scoped, server-only) · `contracts/` (DTOs Zod) · `ui/` (componentes propios). Un CRUD simple no necesita todas las capas.

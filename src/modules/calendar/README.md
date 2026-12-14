# Módulo: calendar

**Responsabilidad:** Propietario de los bloques planificados (calendar_events): CRUD, transiciones, reprogramación, conflictos.

**Límites:** No guarda lo ocurrido (eso es activity). No duplica el estado de Task.

**Prioridad:** P0 / Incremento 1

Estructura cuando la complejidad lo justifique: `domain/` (tipos y funciones puras) · `application/` (casos de uso) · `persistence/` (repositorio owner-scoped, server-only) · `contracts/` (DTOs Zod) · `ui/` (componentes propios). Un CRUD simple no necesita todas las capas.

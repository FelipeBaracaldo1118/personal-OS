# Módulo: analytics

**Responsabilidad:** KPIs deterministas (solo lectura) con definición versionada, unión de intervalos y drill-down.

**Límites:** Nunca escribe datos de negocio. Sin datos → N/A, no observaciones inventadas.

**Prioridad:** P0 / Incremento 5

Estructura cuando la complejidad lo justifique: `domain/` (tipos y funciones puras) · `application/` (casos de uso) · `persistence/` (repositorio owner-scoped, server-only) · `contracts/` (DTOs Zod) · `ui/` (componentes propios). Un CRUD simple no necesita todas las capas.

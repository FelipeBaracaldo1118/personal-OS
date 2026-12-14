# Módulo: settings

**Responsabilidad:** Perfil, timezone, idioma, unidades, inicio de semana y objetivos efectivos con vigencia.

**Límites:** Cambios aplican desde fecha efectiva; no reescriben histórico.

**Prioridad:** P0 / Incremento 0–1

Estructura cuando la complejidad lo justifique: `domain/` (tipos y funciones puras) · `application/` (casos de uso) · `persistence/` (repositorio owner-scoped, server-only) · `contracts/` (DTOs Zod) · `ui/` (componentes propios). Un CRUD simple no necesita todas las capas.

# Módulo: identity

**Responsabilidad:** Obtener el principal autenticado (`requireUser()`) desde la sesión verificada por Supabase.

**Límites:** No gestiona preferencias (settings). Nunca acepta userId del cliente.

**Prioridad:** P0 / Incremento 0

Estructura cuando la complejidad lo justifique: `domain/` (tipos y funciones puras) · `application/` (casos de uso) · `persistence/` (repositorio owner-scoped, server-only) · `contracts/` (DTOs Zod) · `ui/` (componentes propios). Un CRUD simple no necesita todas las capas.

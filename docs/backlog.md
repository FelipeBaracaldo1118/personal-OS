# Backlog

Fuente: PRODUCT_SPEC.md §12. Estado: `todo` · `doing` · `done` · `blocked`. Un incremento se cierra por criterios y pruebas, no por fecha.

## Incremento 0 — Foundation
| ID | Historia | Estado |
|---|---|---|
| F01 | Inicializar repo/stack con versiones confirmadas y lockfile | todo |
| F02 | ADRs 001–009 y docs base | doing |
| F03 | Auth privada (invitación + allowlist) | todo |
| F04 | Schema base + primera migración + test de ownership | todo |
| F05 | Shell responsive (sidebar / bottom nav) + manifest PWA | todo |
| F06 | CI: lint, typecheck, test, build | todo |

**Salida:** login, navegación real, proyecto local reproducible, test de ownership.

## Incremento 1 — Today y Calendar
C01 áreas · C02 CRUD eventos · C03 Today · C04 plantillas versionadas · C05 asignaciones/excepciones · C06 conflictos y rango local

## Incremento 2 — Learning (primer incremento personal útil)
L01 skills/cursos · L02 módulos/lecciones · L03 sesiones + timer · L04 evidencia/autonomía · L05 KPIs · L06 metas de estudio

## Incremento 3 — Fitness
G01 catálogo · G02 rutinas versionadas · G03 workout/set logger · G04 histórico · G05 deportes

## Incremento 4 — Goals/Projects/Habits
O01 metas/métricas · O02 proyectos/hitos/tareas · O03 vínculos agenda/actividad · H01 hábitos

## Incremento 5 — Analytics y release
A01 agregados · A02 comparación · A03 revisión manual · A04 export · Q01 hardening/QA · D01 deploy/backups

## Primer vertical slice (§12.1)
1. Cuenta privada + perfil con timezone
2. Área Learning + bloque de calendario hoy
3. Bloque visible en Today; iniciar sesión desde él
4. Pausar / reanudar / terminar
5. Guardar Activity + LearningSession con duración derivada
6. Today muestra horas reales sin marcar curso/meta automáticamente
7. Consultar historial desde otro dispositivo
8. Pruebas: segundo usuario con ID conocido, reintento de fin, cruce de medianoche

## Decisiones pendientes del propietario (§13)
- [ ] Versión de Node (LTS recomendada) y gestor de paquetes (pnpm/npm)
- [ ] Cuenta Supabase/Vercel, región de DB, dominio
- [ ] Horarios reales, rutinas y prioridades (vía onboarding)
- [ ] Presupuesto operativo e IA (P1)
- [ ] Retención, backups, alcance offline

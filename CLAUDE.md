# Personal OS — instrucciones para Claude Code

Especificación completa: [docs/PRODUCT_SPEC.md](docs/PRODUCT_SPEC.md) (prevalece en alcance y prioridades). Decisiones: [docs/adr/](docs/adr/). Backlog: [docs/backlog.md](docs/backlog.md).

## Estado
Estructura inicial creada. **Next.js, Prisma, Supabase y demás dependencias aún NO están instalados.** Antes de instalar: confirmar versiones estables compatibles y fijarlas en el lockfile (spec §0).

## Reglas operativas
- Monolito modular (Next.js App Router + BFF, Prisma, Supabase Postgres/Auth). Sin microservicios, Redux, Redis, Kafka ni backend Python en P0.
- P0 primero. Orden: Foundation → Today/Calendar → Learning → Fitness → Goals/Projects/Habits → Analytics. IA deshabilitada (`AI_ENABLED=false`) hasta P1.
- Cada módulo vive en `src/modules/<modulo>/` con `domain/ application/ persistence/ contracts/ ui/` **solo si la complejidad lo justifica**. No crear abstracciones vacías.
- Autorización: `requireUser()` en servidor; nunca aceptar `userId` del cliente; repositorios filtran `where: { userId, id }`. Prisma y secretos solo en código server-only.
- Tiempo: instantes `timestamptz` UTC, fecha civil `date`, plantillas en minutos locales + zona IANA + `endDayOffset`. Intervalos semiabiertos `[start, end)`.
- Plan ≠ realidad: `calendar_events` (plan) vs `activities` (lo ocurrido). Nunca inventar duraciones ni marcar progreso automáticamente.
- El frontend no simula éxito no persistido. Funciones demo se etiquetan como demo.
- Sin migraciones destructivas, sin borrar archivos, sin crear recursos cloud de pago ni conectar proveedores de IA sin aprobación del propietario.
- Sin credenciales inventadas ni datos reales/corporativos. Seeds solo sintéticos.

## Forma de trabajar
- Incrementos pequeños y verticales. Por cada uno: qué cambió, criterios de aceptación, decisiones, comprobaciones **realmente ejecutadas** y pendientes (skill `increment-report`).
- El propietario está recuperando autonomía al programar: explicar lo esencial y proponer ejercicios (skill `teach-mode`).
- Skills del proyecto en `.claude/skills/`: `new-module`, `api-endpoint`, `db-migration`, `time-rules`, `kpi-definition`, `test-plan`, `security-check`, `ui-screen`, `adr`, `increment-report`, `teach-mode`.

## Comandos
Pendientes de definir al inicializar el stack (spec §10.4: dev, build, lint, typecheck, test, test:integration, test:e2e, db:migrate, db:deploy, db:seed:dev).

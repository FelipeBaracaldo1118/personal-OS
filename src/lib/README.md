# src/lib — infraestructura transversal (server-only salvo indicación)
- `auth/` cliente Supabase SSR, `requireUser()`
- `db/` cliente Prisma singleton (nunca importar desde Client Components)
- `time/` fecha civil vs instante, zonas IANA, split por día, unión de intervalos
- `validation/` helpers Zod
- `errors/` errores de dominio → contrato HTTP `{error, meta}`
- `observability/` requestId y logs sin datos personales

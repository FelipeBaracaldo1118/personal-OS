---
name: db-migration
description: Cambiar prisma/schema.prisma o crear migraciones de base de datos de forma segura (forward-only, owner en cada tabla, FKs compuestas, constraints en SQL). Usar antes de tocar el esquema o el seed.
---

# Migración de base de datos

## Antes
- Confirmar el modelo en spec §6.1 y la ADR 008. Si la migración es destructiva o renombra/borra columnas: **detenerse y pedir aprobación**; usar expand/contract.
- Nunca `db push` contra entornos compartidos ni producción.

## Diseño
- Toda tabla privada (incluidas join tables): `id uuid`, `user_id NOT NULL`, `created_at`, `updated_at`; `version` donde haya edición concurrente.
- Unique compuesto `(user_id, id)` y FKs compuestas `(user_id, x_id)` para impedir relaciones entre usuarios.
- Tiempos: `timestamptz` instantes, `date` fecha civil, minutos locales `int` + `end_day_offset` en plantillas.
- Números: duración en segundos `int`; carga/métricas `Decimal`; distancia en metros.
- JSON solo para snapshots inmutables, preferencias de bajo riesgo o metadatos.
- Lo que Prisma no expresa (CHECKs, índices parciales como "un timer activo por usuario", grants, RLS) → SQL explícito en la migración, comentado.
- Índices según §6.2 (user_id+start_at, user_id+occurred_on, ...). Medir antes de añadir más.

## Después
- Probar migración desde cero y desde la versión anterior en BD aislada.
- Seed solo sintético (`prisma/seed.ts`), nunca datos reales.
- Las credenciales de migración no se usan en runtime.
- Reportar qué SQL se generó y qué constraints manuales se añadieron.

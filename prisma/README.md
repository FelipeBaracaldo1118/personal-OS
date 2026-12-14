# prisma
- `schema.prisma` modelo (pendiente, ver spec §6)
- `migrations/` forward-only; SQL explícito para constraints, índices parciales y grants
- `seed.ts` datos **sintéticos** reproducibles, solo desarrollo

Usar la skill `db-migration` antes de cambiar el esquema.

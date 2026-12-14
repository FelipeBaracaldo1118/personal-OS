# tests
- `unit/` funciones puras: tiempo, recurrencia, timer, KPIs, transiciones (Vitest)
- `integration/` PostgreSQL real aislado, dos usuarios, concurrencia, idempotencia
- `e2e/` Playwright: escenarios E2E-01..E2E-17 (spec §11.3)
- `fixtures/` datos sintéticos compartidos

Nunca apuntar pruebas al proyecto de producción. Usar la skill `test-plan` por historia.

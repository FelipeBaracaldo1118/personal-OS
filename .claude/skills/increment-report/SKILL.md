---
name: increment-report
description: Producir el informe al cerrar una historia o incremento de Personal OS (cambios, criterios de aceptación, decisiones, comprobaciones realmente ejecutadas, pendientes) y actualizar docs/backlog.md. Usar al terminar cualquier bloque de trabajo de implementación.
---

# Informe de incremento

Antes de escribir, ejecutar las comprobaciones disponibles (lint, typecheck, test, build) y capturar el resultado real.

Formato:

```markdown
## <ID historia> — <título>

**Qué cambió:** archivos/módulos principales, en 3–6 viñetas.
**Criterios de aceptación:** lista con ✅ / ❌ / ⏳ y cómo se verificó cada uno.
**Decisiones:** qué se decidió y por qué (enlazar ADR si aplica).
**Comprobaciones ejecutadas:** comando → resultado (p. ej. `pnpm test` → 42 passed, 0 failed).
**No verificado / pendiente:** lo que no se probó (p. ej. Android real) y por qué.
**Riesgos o deuda:** ...
**Necesita aprobación del propietario:** ...
**Para aprender:** 1–2 conceptos clave del cambio (ver skill teach-mode).
```

Reglas: nunca afirmar que algo pasó sin haberlo ejecutado; si un comando falló, mostrar el error. Actualizar el estado en `docs/backlog.md`.

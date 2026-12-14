---
name: new-module
description: Crear o ampliar un módulo de dominio en src/modules (calendar, learning, fitness, goals...). Usar al empezar una historia que introduce entidades, casos de uso o repositorios nuevos.
---

# Crear/ampliar un módulo de dominio

1. Leer `src/modules/<modulo>/README.md` y la sección de la spec correspondiente (§2.x, §6.1). Confirmar la historia del backlog (`docs/backlog.md`).
2. Decidir capas **mínimas** necesarias. Un CRUD simple: `contracts/` + `persistence/` + servicio. Reglas complejas (tiempo, timer, versionado): añadir `domain/` con funciones puras.
   ```
   src/modules/<m>/
     domain/        tipos + funciones puras (sin Prisma, sin fetch) → test unitario
     application/   casos de uso: reciben principal, validan, abren transacción
     persistence/   repositorio: import 'server-only'; todo filtra por userId
     contracts/     esquemas Zod de entrada/salida (DTOs)
     ui/            componentes del módulo
     index.ts       API pública del módulo (lo único que importan otros módulos)
   ```
3. Reglas:
   - Casos de uso reciben `principal` de `requireUser()`; nunca `userId` del payload.
   - Repositorios: `findFirst({ where: { userId, id } })`, nunca buscar global y autorizar después.
   - Otros módulos se usan vía su `index.ts`; prohibidas importaciones circulares o a carpetas internas ajenas.
   - Calendar = plan, Activity = realidad, Analytics = solo lectura, AI = solo borradores.
4. Añadir pruebas: unitarias del `domain/`, integración de ownership (usuario A vs B) del repositorio.
5. Actualizar el README del módulo si cambian responsabilidades o límites.

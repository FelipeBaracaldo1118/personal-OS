# Personal OS

Sistema personal de organización, ejecución y aprendizaje continuo: conecta objetivos con el día real (Today, Calendar, Learning, Fitness, Goals/Projects, Habits, Analytics).

> Estado: **estructura inicial, sin implementación**. La especificación completa está en [docs/PRODUCT_SPEC.md](docs/PRODUCT_SPEC.md).

## Stack propuesto (pendiente de instalar)
Next.js (App Router) + React + TypeScript strict · Tailwind + shadcn/ui · Prisma + PostgreSQL (Supabase) · Supabase Auth SSR · Zod · Recharts · Vitest + Testing Library + Playwright · Vercel.

## Estructura
```
docs/            Especificación, ADRs, API, UX, runbooks, backlog
src/app/         Rutas (App Router) y API /api/v1 (BFF)
src/components/  UI compartida (ui, layout, feedback, shared)
src/modules/     Módulos de dominio (identity, calendar, learning, ...)
src/lib/         Infraestructura transversal (auth, db, time, validation, errors, observability)
prisma/          Esquema, migraciones y seed sintético
tests/           unit, integration, e2e, fixtures
public/          Iconos PWA y service worker
.claude/skills/  Skills de Claude Code específicas del proyecto
```

## Primeros pasos
1. Revisar y aprobar el plan del Incremento 0 en [docs/backlog.md](docs/backlog.md).
2. Confirmar versiones (Node LTS, Next.js, Prisma, Supabase SSR) e inicializar el stack.
3. Copiar `.env.example` a `.env.local` y completar con credenciales propias (nunca subirlas al repo).

---
name: ui-screen
description: Construir o modificar una pantalla o componente UI de Personal OS (mobile-first, tokens, estados, accesibilidad WCAG 2.2 AA, sin éxito simulado). Usar al trabajar en src/app/(app)/*, src/components o src/modules/*/ui.
---

# Pantalla / componente UI (spec §4)

1. **Server vs Client**: lectura autenticada en Server Component; `'use client'` solo para interacción (timer, formularios, modales, charts).
2. **Mobile-first**: probar a 360px (y 320px), targets ≥44px, safe-area inferior; luego 768 y 1024–1440. CSS responsive, no pantallas duplicadas.
3. **Tokens semánticos** (background, surface, foreground, muted, border, primary, success, warning, danger); tema claro/oscuro. El color de módulo nunca es la única señal: añadir texto/icono (Lucide).
4. **Estados obligatorios**: carga (skeleton), vacío accionable, error + reintentar, offline, sesión vencida, conflicto (409), sin datos.
5. **Mutaciones**: estado pending y bloqueo de doble tap; toast solo con la respuesta real del servidor. Optimistic UI solo si es reversible, con rollback.
6. **Formularios**: React Hook Form + Zod compartido; errores por campo; unidades y zona visibles; nada de NaN.
7. **A11y**: landmarks, labels, foco visible y gestionado en diálogos, teclado completo, `prefers-reduced-motion`, alternativa textual/tabla para charts y lista para el grid de calendario.
8. **Privacidad**: nada de datos de fitness/agenda en localStorage en P0.
9. Today prioriza: bloque actual/próximo → progreso → agenda → pendientes. Sin gráficos decorativos.
10. Interfaz original; no copiar UIs comerciales.

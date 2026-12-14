---
name: security-check
description: Revisión de seguridad y privacidad de un cambio de Personal OS (IDOR, secretos, caché PWA, XSS/CSRF, logs, exportación, IA). Usar antes de cerrar una historia que toque auth, datos, API, PWA, export o IA.
---

# Security check (spec §9)

Revisar el diff y responder cada punto con evidencia (archivo:línea o test):

- [ ] **IDOR/BOLA**: toda lectura/escritura filtra por `userId` del principal; test A-vs-B existe.
- [ ] **Identidad**: ningún `userId` aceptado desde el cliente.
- [ ] **Server-only**: Prisma, secretos y service-role nunca importados en Client Components; solo `NEXT_PUBLIC_*` públicos en el bundle.
- [ ] **Secretos**: nada real en código, tests, seeds ni `.env.example`.
- [ ] **XSS**: sin `dangerouslySetInnerHTML` con input; URLs externas solo http/https, `rel="noreferrer"`.
- [ ] **CSRF**: mutaciones no por GET; origen verificado.
- [ ] **SSRF**: no se hace fetch de URLs ingresadas por el usuario.
- [ ] **Caché**: respuestas privadas `no-store`; service worker no cachea API/HTML autenticado; logout limpia estado.
- [ ] **Logs**: requestId + código; sin notas, pesos, email, agenda ni código del usuario.
- [ ] **CSV**: celdas que empiezan por `= + - @` o controles neutralizadas.
- [ ] **Límites**: tamaño de payload, rango de fechas y página máximos.
- [ ] **IA (P1)**: sin mutación directa; salida validada con Zod; texto del usuario nunca como instrucción de sistema.

Reportar hallazgos con severidad y propuesta de fix; no marcar como cumplido lo que no se verificó.

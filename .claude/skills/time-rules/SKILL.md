---
name: time-rules
description: Reglas de fechas, zonas horarias, recurrencia, cruce de medianoche, DST, intervalos y conflictos. Usar al escribir cualquier código que calcule, guarde o muestre tiempos, bloques, rutinas, timers o agregados por día/semana.
---

# Reglas de tiempo (spec §5.4, ADR 004)

- **Instante** → `timestamptz` UTC. **Fecha civil** (día de estudio, hábito) → `date`. **Plantilla** → minutos desde medianoche local + zona IANA + `endDayOffset` (0/1).
- Nunca inferir que `end < start` significa "día siguiente" sin `endDayOffset` explícito.
- Intervalos **semiabiertos** `[start, end)`. Conflicto ⇔ `a.start < b.end && b.start < a.end`. Contiguos no chocan.
- Consultas por rango traen eventos que **intersectan** el rango, no solo los que empiezan dentro.
- Agregados por día: dividir intervalos en límites locales (turno lun 16:00 → mar 01:00 = 8 h lunes + 1 h martes).
- Totales globales: **unión** de intervalos; reportar duración en conflicto aparte. Registros sin intervalo se muestran separados.
- DST / horas inexistentes o ambiguas: política explícita, nunca ajuste silencioso. Probar con zonas distintas a America/Bogota (p. ej. America/New_York, Europe/Madrid).
- Timer: `elapsed = Σ intervalos cerrados + (now − inicio activo)`. Nunca contar ticks de `setInterval`. Recuperable tras recarga desde el servidor.
- Semana local `[lunes 00:00, lunes siguiente)` configurable por preferencia.
- Toda función de tiempo va en `src/lib/time` o `domain/` como función pura con tests unitarios, inyectando `now` y `timezone` (no leer el reloj ni la zona del sistema dentro).

## Casos de prueba mínimos
Contiguos, solapados, cruce de medianoche, cambio DST, split por día/semana, vigencia de plantilla, excepción de fecha, pausa/reanudar, reloj del cliente inválido.

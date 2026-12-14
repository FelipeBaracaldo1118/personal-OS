# ADR-004: Tiempo, recurrencia, excepciones y cruce de medianoche

- **Estado:** Propuesto
- **Fecha:** 2026-12-14
- **Referencias:** docs/PRODUCT_SPEC.md §5.4

## Contexto
_Por completar._

## Alternativas
_Por completar._

## Decisión (punto de partida de la spec)
timestamptz UTC para instantes, date para fecha civil, minutos locales + zona IANA + endDayOffset en plantillas; intervalos [start,end); materialización a horizonte corto e idempotente.

## Consecuencias
_Por completar._

## Riesgos
_Por completar._

## Criterio para reconsiderar
_Por completar._

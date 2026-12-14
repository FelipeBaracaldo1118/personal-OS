# ADR-002: PostgreSQL/Prisma server-only y modelo de autorización

- **Estado:** Propuesto
- **Fecha:** 2026-12-14
- **Referencias:** docs/PRODUCT_SPEC.md §5.1, 6.2, 6.3

## Contexto
_Por completar._

## Alternativas
_Por completar._

## Decisión (punto de partida de la spec)
El cliente nunca consulta tablas de dominio. Repositorios server-only filtran por owner; FKs compuestas (user_id, id) para impedir relaciones cruzadas.

## Consecuencias
_Por completar._

## Riesgos
_Por completar._

## Criterio para reconsiderar
_Por completar._

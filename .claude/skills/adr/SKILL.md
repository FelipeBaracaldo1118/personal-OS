---
name: adr
description: Redactar o actualizar un Architecture Decision Record en docs/adr. Usar cuando se toma o cambia una decisión técnica relevante (librería, patrón, modelo de datos, infraestructura, política de seguridad).
---

# ADR

1. Revisar `docs/adr/README.md`. Si ya existe un ADR del tema en estado *Propuesto*, completarlo; si está *Aceptado*, crear uno nuevo que lo reemplace (no reescribir historia).
2. Copiar `docs/adr/000-template.md` → `docs/adr/NNN-slug.md` (siguiente número).
3. Completar: contexto, ≥2 alternativas reales con pros/contras, decisión, consecuencias, riesgos, criterio de reconsideración, referencia a la spec.
4. Para versiones de librerías o servicios: citar documentación oficial consultada y fecha; no inventar APIs ni precios.
5. Estado *Propuesto* hasta que el propietario lo apruebe explícitamente; entonces *Aceptado*.
6. Actualizar la tabla del README de ADRs.
7. Lenguaje claro y breve: el propietario debe poder entender la decisión sin contexto previo.

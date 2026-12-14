---
name: kpi-definition
description: Definir o implementar un KPI/indicador de analytics de forma determinista con fórmula, denominador, nulos y versión. Usar al crear métricas para Today, Analytics, revisión semanal o progreso de metas/cursos.
---

# Definir un KPI (spec §7)

Rellenar esta ficha antes de escribir código (guardarla como comentario JSDoc de la función):

```
KPI:            nombre
Pregunta:       ¿qué decisión ayuda a tomar?
Fórmula:        numerador / denominador
Unidad/periodo: h, %, sesiones... / día, semana local
Origen:         tablas / estados incluidos y excluidos
Nulos:          sin objetivo → N/A; denominador 0 → N/A (nunca 0% ni 100%)
Duplicados:     cómo se evita el doble conteo (unión de intervalos, id único)
Versión:        v1 (cambiar si cambia la definición)
```

Reglas:
- Función pura en `src/modules/analytics/domain/` con fixtures en `tests/fixtures/`. La BD solo trae datos; el cálculo es testeable sin BD.
- No limitar el ratio bruto a 100%. Cancelados no cuentan; skipped/optional se muestran aparte.
- Progreso de curso ≠ dominio de skill ≠ horas. Dominio solo por evaluación con rúbrica.
- No sumar categorías solapadas como si fueran aditivas. No rellenar tiempo faltante como "libre" o "sueño".
- Objetivos con vigencia: calcular por día con el objetivo efectivo de ese día; cambiar un objetivo futuro no reescribe el pasado.
- Cada KPI permite drill-down a los registros origen (id, fecha, estado, fuente).
- Si no hay datos suficientes, mostrar "sin datos", nunca una observación inventada.

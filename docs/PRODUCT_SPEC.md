---
title: "Personal OS — Master Product & Engineering Specification"
version: "2.0"
date: "2026-12-14"
status: "Propuesta de arquitectura y requisitos; no implementado"
language: "es-CO"
audience: "Claude Code, Product Owner, UX/UI, Frontend, Backend, Architecture, DBA, AI, Security, QA, DevOps"
---

# Personal OS — Master Product & Engineering Specification

## 0. Instrucciones para Claude Code

Este documento es el contrato inicial de producto y desarrollo. Está pensado para copiarse al repositorio (por ejemplo, `docs/PRODUCT_SPEC.md`) y leerse antes de modificar código. Amplía la especificación de Personal OS de noviembre de 2026; en caso de conflicto, prevalece esta versión en las prioridades y alcance. No presupone que el proyecto ya esté implementado.

Actúa como equipo de ingeniería multidisciplinario bajo un único plan coherente. Razona desde Product Management, UX/UI, Frontend, Backend, arquitectura, Data Engineering/DBA, AI Engineering, Security, QA, DevOps y accesibilidad. No crees microservicios ni agentes autónomos únicamente porque cada rol existe. La implementación será un monolito modular.

**Primera tarea:** inspeccionar el repositorio real, si existe, incluyendo README, instrucciones locales, dependencias, migraciones y estado Git. No sobrescribir trabajo existente. Si no hay repositorio, preparar un plan de inicialización. Entregar un diagnóstico, arquitectura propuesta, riesgos, decisiones abiertas, backlog y primer incremento vertical. No implementar todos los módulos en una sola respuesta.

Reglas de trabajo:
- Mantener los requisitos P0 como prioridad; P1/P2 solo tras validar el núcleo.
- Si hay una implementación previa, auditarla y migrar incrementalmente, preservando datos y compatibilidad. No ejecutar migraciones destructivas ni eliminar archivos sin permiso.
- Mantener `CLAUDE.md` breve y operativo, referenciando esta especificación y ADRs; no duplicar toda la documentación allí.
- Por cada incremento: explicar cambios, criterios de aceptación y decisiones; implementar, ejecutar comprobaciones, reportar resultados reales y pendientes.
- Confirmar versiones compatibles de Node, Next.js, React, TypeScript, Prisma, Supabase, Tailwind y librerías antes de instalar. Usar versiones estables fijadas en lockfile; no inventar comandos o APIs dependientes de versión.
- No inventar credenciales, endpoints externos, resultados de pruebas, integraciones o precios. Confirmar documentación oficial antes de decidir el despliegue.
- Las cuentas, dominios, recursos cloud y claves corresponden al propietario. No crear servicios de pago, publicar, conectar un proveedor de IA o enviar datos personales reales sin aprobación.
- Los datos de demostración son sintéticos y solo para desarrollo; nunca incluidos en una cuenta real sin consentimiento.
- El frontend no puede simular éxito de una operación que no está persistida. Una feature simulada se etiqueta explícitamente como demo.
- Mantener funciones manuales utilizables sin IA. Los cambios propuestos por IA requieren revisión explícita.
- Usar código claro, modular y documentado; el propietario está recuperando habilidades de programación. Explicar las partes esenciales para que pueda entender y mantener lo construido.

## 1. Visión del producto

Personal OS es un sistema personal de organización, ejecución y aprendizaje continuo. No es solamente un gestor de tareas, un calendario o un habit tracker. Su valor está en conectar objetivos con el día real y producir información útil para tomar decisiones.

**Pregunta al abrir la app:** ¿qué debo hacer hoy, por qué importa, cuánto tiempo tengo y qué puedo hacer con el tiempo disponible?

**Pregunta al terminar el día:** ¿qué se completó, cuánto tiempo real invertí, qué quedó pendiente y qué conviene ajustar?

Ciclo central:

```mermaid
flowchart TD
  A[Objetivos y disponibilidad] --> B[Plan diario]
  B --> C[Ejecución y captura]
  C --> D[Historial y evidencia]
  D --> E[Analítica determinista]
  E --> F[Propuestas de ajuste]
  F --> G{Decisión del usuario}
  G -->|Aceptar| B
  G -->|Rechazar| D
```

### 1.1 Usuario inicial y contexto

- Ingeniero de sistemas con experiencia en QA, Full Stack, infraestructura y análisis de datos. Quiere recuperar autonomía al programar, tras habituarse a herramientas generativas.
- Formación desde Udemy Business, JavaScript, TypeScript, React, Python, APIs, automatización, Playwright y AI Engineering. Autoevaluación de programación independiente: 4/10, no una medición objetiva.
- Aspiración: estudiar hasta 4 h diarias. Propuesta inicial editable: 6 días/semana, 24 h/semana, repartidas entre 2,5 h de desarrollo y 1,5 h de automatización/IA; un día flexible o libre. No es requisito de cumplimiento rígido.
- Trabajo habitual de 16:00 a 01:00 del día siguiente; horario configurable y con excepciones.
- Gimnasio, running, baloncesto, fútbol, proyectos, compromisos y descanso. Los horarios cambian; debe existir planificación por plantillas, eventos fijos y excepciones.
- Dispositivos: Android (Samsung Galaxy), MacBook y Windows. Acceso web/móvil a la misma cuenta; Samsung Galaxy Watch como posible integración futura.
- Idioma inicial español, zona horaria inicial America/Bogota, unidades kg/km, moneda COP cuando se necesite en futuras áreas; permitir cambiar preferencias.
- Uso personal primero. Si se publica para más personas, rediseñar onboarding, privacidad, soporte y operación. No activar registro público en el MVP.

Los ejemplos anteriores pueden ofrecerse mediante onboarding editable, jamás hardcodearse en componentes, servicios o esquema.

### 1.2 Principios

1. **Hoy primero:** la agenda diaria conecta los módulos. No obligar a abrir varias pantallas para decidir qué hacer.
2. **Plan versus realidad:** un bloque planificado y una sesión ejecutada son entidades diferentes.
3. **Evidencia sobre porcentajes:** ver vídeos no equivale a dominar conocimientos; completar tareas no equivale a lograr metas.
4. **Baja fricción:** meta de diseño para registrar una actividad común en menos de 30 segundos, validada mediante pruebas reales.
5. **Flexible:** las contingencias no son fallos morales; poder saltar, reprogramar, ajustar y cancelar.
6. **Privacidad personal:** mínimo dato, acceso seguro, exportación, eliminación y control sobre qué información llega al LLM.
7. **Manual primero, IA como asistente:** planificar, interpretar y recomendar, no ejecutar cambios silenciosamente.
8. **Mobile-first:** interfaz táctil y navegable desde el gimnasio, en movimiento o desde escritorio; no requerir conexión al computador.
9. **Sostenibilidad:** preservar tiempo de descanso y evitar optimización compulsiva; no maximizar horas sin considerar contexto.
10. **Educación:** permitir que el propietario aprenda del código, no construir una caja negra.

### 1.3 Alcance y prioridad

| Área | P0: MVP personal | P1: siguiente versión | P2: futuro |
|---|---|---|---|
| Cuenta | Inicio seguro, preferencias, exportación | Sesiones/dispositivos, borrado autoservicio | Multiusuario comercial y facturación |
| Today / Calendar | Vista de hoy, agenda semanal, bloques, recurrencias simples, conflictos, excepciones | Drag/drop accesible, replanificador inteligente | Sincronización bidireccional con calendarios |
| Rutinas / hábitos | Plantillas, bloques fijos/flexibles/opcionales, cumplimiento | Recordatorios opt-in, objetivos semanales, estadísticas | Automatizaciones externas |
| Learning | Cursos, temas, proyectos, timer, registro, evaluación, autonomía | Repaso espaciado, coach y quiz IA | Integraciones autorizadas con LMS |
| Fitness | Rutinas, ejercicios, sesiones, series/carga y deportes con métricas | Historial avanzado, marcas y recuperación autoinformada | Samsung Health y otros wearables sujetos a viabilidad |
| Goals / Projects | Metas, métricas, proyectos, tareas y hitos básicos | Kanban, dependencias, evidencias avanzadas | Colaboración |
| Analytics | Horas, cumplimiento, tendencias, progreso por módulo | Comparaciones y revisiones semanales avanzadas | Análisis longitudinal validado |
| AI | Diseñar interfaces y contrato; modo manual funciona completo | Captura de texto, planificación, mentor, review, código | Voz, RAG, agentes y herramientas con permisos mínimos |
| PWA | Web responsive instalable, assets públicos offline y estado de conexión | Cola offline privada explícita y sync | App nativa solo si aporta valor |

P0 se entrega en incrementos: primero Foundation + Today + Learning, luego Fitness, Goals/Projects y analítica de conjunto. Así el propietario empieza a usarlo pronto; P0 completo requiere validación de los módulos restantes. No confundir el primer incremento con el MVP completo.

No objetivos actuales: finanzas/banca, nutrición clínica, entrenador médico, predicción de lesiones, wearable directo, scraping de plataformas corporativas, multiusuario social, chat autónomo con escritura, arquitectura distribuida compleja, gamificación punitiva, clon de interfaces comerciales, sincronización offline completa.

## 2. Requisitos del Product Owner y flujos de uso

### 2.1 Onboarding (P0)
- Login privado; habilitar primera cuenta mediante invitación/configuración segura del proveedor, no registro libre.
- Seleccionar nombre visible, timezone, idioma, inicio de semana, unidades, bloques de disponibilidad, actividades recurrentes, áreas activas y objetivo de estudio.
- Ofrecer plantilla editable de trabajo/estudio/gimnasio o inicio vacío.
- Mostrar recorrido de tres acciones: planificar hoy, iniciar sesión de estudio, registrar actividad.
- Permitir editar configuración sin perder histórico. Cambios de objetivo aplican desde una fecha efectiva.

### 2.2 Today (P0)
- Fecha local y selector de día; estado de agenda actual, próximo bloque, conflictos, tiempo libre, progreso razonado.
- Vista cronológica con actividad, categoría, horario, duración, estado y tipo fijo/flexible/opcional; distinguir bloques en curso de completados.
- Acciones rápidas: iniciar, completar, omitir, cancelar, reprogramar, editar, abrir detalle.
- Botón global `+ Registrar`: actividad genérica, sesión de estudio, entrenamiento, tarea, nota rápida.
- Vista de pendientes sin horario, próximas fechas límite y resumen de estudio/fitness.
- Cierre del día opcional: registrar resultados, pendientes trasladados explícitamente y breve nota. No cerrar automáticamente ni asumir actividad hecha por tiempo transcurrido.
- KPI: actividades completadas / elegibles, minutos de estudio realizados / meta diaria, sesiones deportivas completadas / previstas. No puntaje global de vida.

### 2.3 Calendar y rutina (P0)
- Día y semana, navegación y filtros por área. Vista lista accesible alternativa al grid. Mes en P1 si aporta valor.
- Crear evento único, compromiso fijo o bloque flexible; fecha, hora, duración, notas, prioridad, categoría y estado.
- Rutina = plantilla reutilizable con bloques relativos a hora local del día; asignación por día de semana y vigencia.
- Plantillas sugeridas: estudio+trabajo, estudio+gimnasio+trabajo, baloncesto, running, fin de semana, descanso, vacaciones. Editables, no prescriptivas.
- Excepciones: reemplazar plantilla para determinada fecha, omitir un bloque, mover una ocurrencia sin alterar toda la serie.
- Detectar solapamiento de bloques con horario; mostrar conflicto y opciones en vez de sobrescribir.
- Preservar eventos fijos por defecto. No quitar descanso, comidas o desplazamientos para optimizar tiempo.
- Cambiar plantilla afecta solo futuras ocurrencias no editadas, con versión de origen visible. Elegir ámbito: solo esta actividad / esta y futuras / plantilla, sin modificar pasado.
- Estado: planned, in_progress, completed, skipped, cancelled. Reprogramación es evento de auditoría y actualización del bloque, no duplicado con ambos activos.
- Realidad: un bloque puede tener cero o varias sesiones ejecutadas; completar manualmente no inventa duración.
- Resumen semanal de especialización: estudio, gimnasio, trabajo, proyectos, vida personal; categorías definidas por usuario.
- Recordatorios y notificaciones no son necesarios para P0. En P1: permisos explícitos, preferencias, horarios silenciosos y desactivación.

**Aceptación:** un turno lunes 16:00 → martes 01:00 se almacena como intervalo válido; Monday Today muestra inicio y continuación, Tuesday muestra continuación sin duplicar conteo. Si surge una cita, bloques fijos no se desplazan sin autorización.

### 2.4 Learning (P0)
Objetivo: mejorar habilidades reales sin dependencia de IA.

Jerarquía: área de aprendizaje → skill → temas → recursos/cursos → secciones/lecciones; proyectos y evaluaciones aportan evidencia. Un curso puede cubrir varias habilidades, pero su duración se agrega una sola vez.

- Crear/editar/archivar skills (JS, TS, React, Python, Automation, AI Engineering, SQL, Backend, DevOps y otros).
- Crear cursos con título, instructor, plataforma (Udemy Business u otra), URL, duración total opcional, fechas, notas, status, módulos y lecciones opcionales.
- Admitir importación CSV manual de contenidos; no automatizar acceso al catálogo corporativo ni almacenar credenciales EA. No prometer integración oficial sin verificar permisos y APIs.
- Seguimiento por minutos de contenido o unidades completadas; declarar base del cálculo por curso. No mezclar criterios.
- Registrar teoría, práctica, proyecto, repaso, evaluación; skill primaria y secundarias opcionales; inicio/fin, pausas, duración real, notas, dificultad, uso de IA, evidencia opcional, curso/lección.
- Cronómetro: iniciar, pausar, reanudar, terminar o descartar; recuperar tras recarga, soportar pantalla bloqueada mediante timestamps; un cronómetro de estudio activo por usuario. No depender del número de ticks del navegador.
- Registro retrospectivo de actividad en ≤30 s como objetivo UX; edición controlada; sin exigir nota o nivel de IA a toda sesión.
- Objetivos por skill y tiempo diario/semanal con vigencia.
- Evaluaciones diagnósticas, fecha, rúbrica versionada, resultado, criterios y notas. Permitir evaluación práctica manual sin IA; guardar autoevaluación separada.
- Niveles de autonomía autoinformados: none, explanation_only, hints, code_review, partial_generation, full_generation, unknown; no inventar mediciones ni asumir independencia si unknown.
- Roadmap por dependencias simples y estados: not_started, active, review, completed, archived. Dominar un tema exige evidencia; no bloquear arbitrariamente acceso a otras áreas.
- Proyectos de práctica: objetivo, enlace a repositorio/evidencia (opcional), requisitos, entregables, fecha y resultado.
- P1: repaso espaciado basado en fecha de revisión y autoevaluación, quiz/mentor IA que da pistas y no resuelve directamente salvo petición explícita. Code review sobre código autorizado, no repositorios corporativos.

**Roadmap inicial configurable:** M1 JS y Python; M2 JS avanzado/async, Python APIs y Playwright; M3 TS/React y scraping autorizado; M4 Node/SQL/testing y automatización; M5 full stack y LLM/RAG; M6 arquitectura/Docker/CI, agentes/MCP. Avanzar por evidencia, no por fecha solamente.

### 2.5 Fitness (P0)
Objetivo: registro y organización de actividades físicas, no prescripción médica o nutricional.
- Catálogo privado de ejercicios: nombre, grupo muscular opcional, equipamiento, modalidad (peso libre, máquina, corporal, tiempo, distancia), unidad/carga total o por lado.
- Plantillas versionadas de rutina: ejercicios ordenados, objetivo de series/rango reps, descanso opcional, notas; configurable según preferencias.
- Iniciar entrenamiento desde Today o Fitness, copiar snapshot de la plantilla, registrar ejercicios en orden, series, reps, carga/unidad, tipo (warm-up, working, drop opcional), RPE/RIR opcionales, descanso, nota y estado completado.
- Registrar última sesión comparable y sugerir recuperar valores anteriores como borrador editable, no prescribir incrementos.
- Soportar ejercicio unilateral y por mancuerna, peso corporal sin inventar carga, tiempo y distancia. No calcular volumen para modalidades incompatibles.
- Cambiar orden, sustituir ejercicio, saltar, agregar series, finalizar con duración real. Edición de plantilla no altera histórico.
- Historial por ejercicio: carga, reps, sesiones, volumen comparable y récords observados según definición. Diferenciar distintas máquinas o variantes.
- Registro deportivo común: tipo de deporte, inicio, fin, duración, distancia opcional, esfuerzo opcional, fuente manual/importada.
- Running: km, duración, ritmo derivado, FC opcional si la registra el usuario; baloncesto/fútbol: tiempo, sesión y notas.
- Rutinas y ejercicios preconfigurados solo como ejemplo editable; no crear metas automáticas de calorías o dietas. No ofrecer diagnósticos, consejos clínicos ni entrenar mediante síntomas.
- P1 descanso entre series con timer, tendencia de frecuencia y marcas; P2 importación Health Connect/Samsung Health condicionada a APIs, permisos, entorno Android y deduplicación. Una PWA no se presume capaz de leer directamente sensores/reloj. Eventos manuales siguen disponibles.

**Aceptación:** si el usuario cambia una plantilla Push, un entrenamiento de la semana pasada conserva su nombre de ejercicio, series y carga originales. Si sincroniza un registro importado futuro, no debe contar dos veces la misma sesión.

### 2.6 Goals, Projects y Tasks (P0)
- Áreas editables organizan objetivos. Meta con porqué, prioridad, fecha objetivo opcional, criterio de éxito, estado (draft/active/paused/completed/cancelled/archived).
- Métrica por objetivo: unidad, línea base, target, dirección, método de agregación, periodicidad. Guardar mediciones fechadas con origen.
- Meta cualitativa: rúbrica/checklist verificable, no porcentaje de dominio sin evidencia.
- Proyecto independiente, puede contribuir a varias metas. Hitos con criterio de aceptación y fechas. No contar horas varias veces por relaciones múltiples.
- Tareas con título, prioridad, estimación, vencimiento, estado todo/in_progress/blocked/done/cancelled, proyecto e hito opcionales; tarea independiente válida.
- Vincular tarea a bloque del calendario y registro real cuando aplique. Reprogramar no cambia prioridad o vencimiento automáticamente.
- Completar tarea registra fecha; inspección de logro de meta separada. No sumar contribuciones de múltiples métricas sin pesos definidos.
- Dashboard muestra próximos hitos, tareas bloqueadas y acciones relevantes, no un tablero de gestión empresarial sobredimensionado.

### 2.7 Habits (P0 base)
- Recurrentes (ej. leer, revisión semanal, organización del día) por frecuencia días/semana o días seleccionados.
- Log por ocurrencia: complete/skip/unknown, fecha local, nota.
- Sin castigo por días de descanso ni cálculo de racha sobre periodos no elegibles. Las ausencias de datos se distinguen de omisiones.
- Objetivo asociado opcional y vista semanal de cumplimiento.

### 2.8 Analytics y revisión (P0)
- Filtros de rango local, área, skill, curso, tipo de actividad, proyecto y deporte.
- Resumen diario/semanal/mensual y comparativa plan vs real.
- Tiempo medido por intervalos registrados; entradas retrospectivas solo con duración se muestran separadas cuando no se conoce horario. Detectar duplicados y conflictos.
- Drill-down desde KPI a registros origen; no generar observaciones falsas si faltan datos.
- Exportar CSV por módulo y JSON de datos personales; importación controlada en P1.
- Revisión semanal manual P0: metas, bloques, aprendizaje, entrenamiento y pendientes; P1 IA con evidencia y ajustes propuestos.

## 3. Especialidad Architecture — diseño técnico y límites

### 3.1 Arquitectura adoptada

Monolito modular, con servicios de dominio, repositorios tipados y API del mismo origen. Next.js App Router actúa como frontend y BFF; Node runtime para Prisma y operaciones de servidor. PostgreSQL gestionado por Supabase y Supabase Auth. El cliente no consulta tablas de dominio directamente. Todas las reglas de negocio y autorización se implementan en servicios/repositorios, tanto para Server Actions como Route Handlers. No duplicar reglas en controladores ni UI.

```mermaid
flowchart TD
  C[Web PWA Android macOS Windows] --> N[Next.js UI y BFF]
  N --> A[Supabase Auth]
  N --> S[Servicios de dominio]
  S --> R[Repositorios Prisma]
  R --> P[(PostgreSQL)]
  S --> M[Analítica y planner]
  S --> I[Adaptador IA opcional]
  I --> L[LLM API]
  I --> D[Borrador validado]
  D --> N
```

### 3.2 Stack propuesto y justificación

| Capa | Tecnología | Decisión |
|---|---|---|
| UI | React + Next.js App Router + TypeScript strict | Un mismo código, layouts, render server/client pragmático |
| Estilo | Tailwind + shadcn/ui (componentes adaptados) | Consistencia, accesibilidad y rapidez |
| Formularios | React Hook Form + Zod cuando sea útil | Validación compartida, errores por campo |
| Fechas | Intl + date-fns con soporte explícito timezone o alternativa equivalente | Diferenciar fecha civil, hora local e instante |
| Calendario | Grid propio simple y lista para P0; evaluar FullCalendar/u otra licencia si hace falta | No dependencia compleja sin caso |
| Datos | Supabase PostgreSQL + Prisma ORM | Relaciones, transacciones y migraciones versionadas |
| Auth | Supabase Auth SSR | Sesión gestionada, invitaciones privadas |
| Gráficos | Recharts | Gráficos cotidianos, fallback textual accesible |
| PWA | Manifest, service worker controlado, HTTPS | Acceso instalable sin distribución nativa |
| IA | Adaptador OpenAI/Gemini configurable; proveedor por decidir | Interfaz neutral y límites |
| Pruebas | Vitest, Testing Library, Playwright | Unitarias, integración y E2E |
| Deploy | GitHub privado + Vercel + Supabase | Infraestructura gestionada, menor operación |
| Automatización | GitHub Actions; n8n solo si surge necesidad | CI simple; no cron masivo inicial |

No introducir Redux, Redis, Kafka, Kubernetes, una base vectorial, FastAPI ni backend Python en P0 sin necesidad demostrada. Python puede utilizarse en proyectos de práctica o futuros servicios especializados; no forzarlo en la arquitectura web para aprender dos stacks simultáneamente.

### 3.3 Módulos y dependencias

```text
personal-os/
  src/
    app/
      (auth)/login/
      (app)/
        today/ calendar/ routines/ habits/
        learning/ fitness/ goals/ projects/
        analytics/ coach/ settings/
      api/v1/
      manifest.ts
    components/
      ui/ layout/ feedback/ shared/
    modules/
      identity/
      settings/
      areas/
      calendar/
      routines/
      habits/
      activity/
      learning/
      fitness/
      goals/
      projects/
      analytics/
      ai/
    lib/
      auth/ db/ time/ validation/ errors/ observability/
    types/
  prisma/
    schema.prisma
    migrations/
    seed.ts
  public/
    icons/ sw.js
  tests/
    unit/ integration/ e2e/ fixtures/
  docs/
    PRODUCT_SPEC.md
    adr/ api/ ux/ runbooks/
  .env.example
  CLAUDE.md
  README.md
```

Cada módulo susceptible de reglas complejas: `domain/` (tipos/funciones puras), `application/` (casos de uso), `persistence/` (repositorio), `contracts/` (DTO/Zod), `ui/` (componentes específicos). No crear carpetas vacías o abstracciones genéricas para un CRUD sencillo. Las capas server-only impiden importar Prisma o secretos desde Client Components. Las dependencias cruzadas se hacen vía servicios públicos del módulo, nunca mediante importaciones circulares.

- Calendar es propietario de bloques planificados; Activity de lo ocurrido.
- Routine expande plantillas a ocurrencias de Calendar.
- Learning/Fitness conocen sus detalles especializados; Activity vincula el intervalo real global.
- Goals/Projects poseen metas, métricas, tareas y hitos. Calendar no duplica el estado de Task.
- Analytics lee vistas/repositorios de los módulos, calcula agregados y nunca escribe datos de negocio.
- AI no posee permisos de mutación directa; genera propuestas y delega confirmación a casos de uso.
- Settings resuelve zona horaria y objetivos efectivos; Identity obtiene usuario autenticado.

### 3.4 ADRs a escribir

| ADR | Decisión de partida |
|---|---|
| 001 | Monolito modular Next.js vs servicios separados |
| 002 | PostgreSQL/Prisma vs acceso directo desde navegador; modelo de autorización |
| 003 | Supabase Auth, SSR y acceso privado |
| 004 | Representación de tiempo, recurrencia, excepciones y cruce de medianoche |
| 005 | Activity común con detalles especializados y prevención de doble conteo |
| 006 | PWA y política de caché/offline privada |
| 007 | IA, borradores, privacidad, cuotas y evaluación |
| 008 | Estrategia de migraciones, backups y recuperación |
| 009 | Convenciones UI/API/test y contratos de módulos |

Incluir contexto, alternativas, decisión, consecuencias, riesgos, estado, fecha y criterio para reconsideración.

## 4. Especialidad Frontend + UX/UI

### 4.1 Navegación y mapa de pantallas

Desktop: sidebar persistente (Today, Calendar, Learning, Fitness, Goals, Projects, Habits, Analytics, Coach, Settings); sidebar colapsable; header con fecha, búsqueda opcional y captura rápida. Mobile: barra inferior Today, Calendar, botón + Registrar, Learning, More (Fitness, Goals, Projects, Habits, Analytics, Coach, Settings). Puede priorizar Fitness sobre Learning si hay tests de uso que lo justifiquen. No más de cinco destinos principales en móvil.

| Ruta | Componentes / estados clave |
|---|---|
| /today | DateSwitcher, NextActivity, DayTimeline, QuickCapture, DailyProgress, PendingTasks, ConflictNotice |
| /calendar | WeekGrid, DayList, CalendarEventEditor, EventFilters, ConflictDialog |
| /routines | RoutineTemplateList, TemplateEditor, WeeklyAssignment, Exceptions |
| /learning | LearningOverview, SkillCards, CourseTracker, FocusSession, RecentEvidence |
| /learning/courses/[id] | CourseHeader, SectionList, Lessons, progress, notes |
| /learning/skills/[id] | TopicRoadmap, mastery evidence/rubrics, linked courses/projects |
| /learning/session/[id] | Timer, pause/resume, editable notes/AI-dependency, save/discard |
| /fitness | FitnessOverview, ActiveWorkout, RoutineCards, SportLog, recent sessions |
| /fitness/workouts/[id] | ExerciseCard, SetEditor, previous values, quick add/reorder/finish |
| /fitness/exercises/[id] | ExerciseHistory, filters, comparable progression |
| /goals | GoalCard, metrics, deadlines, status |
| /projects/[id] | MilestoneList, TaskList, evidence, related goals |
| /habits | WeeklyHabitGrid, HabitEditor |
| /analytics | Filters, KPI definitions, planned vs actual chart, detail tables |
| /coach | Feature disabled P0 or manual weekly review; P1 drafts/recommendations |
| /settings | Profile, access, timezone, units, goals, privacy, data export |

### 4.2 Dirección visual

Interfaz original minimalista, madura, funcional; inspiración de productos de productividad sin copiar interfaces propietarias. Preferir iconos Lucide y gráficos reales de los datos sobre imágenes decorativas. Diseño mobile-first con densidad adaptativa.

- Temas claro y oscuro, preferencia de sistema por defecto. Tokens CSS semánticos: background, surface, foreground, muted, border, primary, success, warning, danger.
- Paleta inicial sugerida: claro fondo #F6F7FA, superficie #FFFFFF, texto #101728; oscuro fondo #10141D, superficie #1A2230, texto #F1F5F9. Primario azul #2563EB, adaptar contraste en tema oscuro.
- Colores de módulo: Learning azul, Fitness naranja, Work gris, Habits verde, AI violeta; no depender solo del color, usar texto/icono.
- Tipografía de sistema o Inter local con licencia; escala 12/14/16/20/24/32; contenido principal legible a 16px. Espaciado base 4/8, radios 10–16px.
- Mobile 360–480px (probar 320px), tablet 768px, desktop 1024–1440px; no forzar ancho horizontal salvo calendario con alternativa lista. Safe-area inferior, targets objetivo de 44px, header compacto.
- Today: primero bloque actual/próximo, progreso, agenda y pendientes. No saturar con gráficos decorativos. Analytics y detalles bajo navegación.
- Confirmaciones destructivas, deshacer cuando corresponda y toasts que reflejen respuesta real.
- Pantallas de carga (skeleton), vacío accionable, error/retry, offline, sesión vencida, permiso denegado, conflicto, sin datos, AI deshabilitada y cuota agotada.
- WCAG 2.2 AA como objetivo: contraste, teclado, landmarks semánticos, labels, focus visible, reduced-motion, accesibilidad de diálogos, alternativas para charts y drag/drop; validar con herramientas y prueba manual.

### 4.3 Organización frontend y state management

- Server Components para lecturas autenticadas y layouts; Client Components donde haya interacción, cronómetros, charts, modales, calendario o inputs complejos.
- Estado local para UI temporal; estado persistente exclusivamente del backend. URL/search params para filtros cuando convenga. Contexto reducido para tema/preferencias; no centralizar todo en un store.
- Usar TanStack Query solo si polling, invalidación o UI compleja lo justifican; inicialmente fetch/server actions + revalidación sobre rutas pertinentes. Nunca cache compartido de datos privados sin clave de usuario y política explícita.
- Formularios comparten esquemas Zod con backend, pero validación definitiva siempre servidor. Inputs de número no permiten NaN, unidades visibles, fechas locales explícitas.
- Optimistic UI solo para mutaciones reversibles; rollback, estado pending y protección contra doble tap. Para sesiones/series manejar versión y reintento idempotente.
- El timer calcula elapsed = intervalos acumulados + (ahora - inicio activo), no cuenta setInterval como tiempo real; refrescar visualmente cada segundo. Recuperar sesión por API, detectar pérdida de conexión y no falsear guardado.
- Separación mobile/desktop mediante CSS responsive, no mantener pantallas divergentes salvo interacción necesaria. Evitar guardar información sensible de fitness en localStorage P0.

### 4.4 Experiencia de entrenador/estudio

Workout: controles grandes para peso/reps, unidad y modo carga visibles, acceso rápido al último set comparable, confirmar fin, resumen. Evitar teclado innecesario con stepper + entrada directa editable. Learning: iniciar sesión en ≤3 interacciones desde Today, objetivo claro, transiciones de timer visibles, resumen y un campo opcional de reflexión. Quick capture manual siempre disponible si IA falla.

Medir tiempo real para registrar sesión, editar calendario y completar un set en un Samsung desde conexión móvil. Objetivos de UX, no resultados garantizados.

## 5. Especialidad Backend — contratos y reglas

### 5.1 Modelo de autorización y errores

`requireUser()` obtiene un principal desde JWT/sesión verificada por Supabase en servidor. El UUID de subject verificado es la clave del perfil. No aceptar userId en payload, query param ni cabecera de identidad del cliente. Si viene, rechazar o ignorar explícitamente según esquema. Los repositorios requieren principal y usan `where: { userId, id }`; no hacer fetch global y autorizar después. Validar todas las relaciones y usar transacción para invariantes. Un recurso ajeno responde 404 o 403 consistente sin revelar contenido o existencia.

Contrato:
```json
{"data": {}, "meta": {"requestId": "uuid"}}
```
```json
{"error":{"code":"VALIDATION_ERROR","message":"Revisa los campos","fields":{"durationMinutes":"Debe ser mayor a cero"}},"meta":{"requestId":"uuid"}}
```

HTTP: 200 lectura/actualización, 201 creación, 204 cuando no hay body, 400 formato, 401 sin auth, 403 operación prohibida, 404 inexistente/ajeno, 409 conflicto temporal/concurrencia según caso, 422 payload válido semánticamente incorrecto, 429 límite, 503 dependencia temporal. No exponer stack traces, SQL ni respuesta cruda del proveedor. Logs con requestId y código, no contenido personal.

### 5.2 API REST JSON v1 (contrato conceptual)

Rutas relativas a `/api/v1`. Los métodos siguientes resumen recursos; definir OpenAPI o specification equivalente antes de cada módulo. Paginación cursor estable (createdAt + id) para historial; rangos acotados y máximo de página. Fechas ISO 8601; intervalos con offset explícito o parámetros fecha local + timezone. Mutaciones idempotentes de alto riesgo con Idempotency-Key y request hash; diferentes payloads con misma key → 409. Versionado optimista `version`/If-Match para actualizar un mismo objeto desde varios dispositivos.

| Método | Ruta | Propósito |
|---|---|---|
| GET/PATCH | /me | Perfil y preferencias |
| GET/POST | /areas | Áreas |
| GET | /today?date=YYYY-MM-DD | Timeline, pendientes y KPIs |
| GET/POST | /calendar/events | Rango de eventos, crear |
| GET/PATCH/DELETE | /calendar/events/:id | Ver, editar, cancelar/archivar |
| POST | /calendar/events/:id/transition | Completar, omitir, iniciar |
| POST | /calendar/events/:id/reschedule | Mover con version y scope |
| GET/POST | /routines | Templates |
| GET/PATCH | /routines/:id | Detalle / nueva versión |
| PUT/GET | /routines/assignments | Asignación semanal, vigencia |
| POST | /routines/exceptions | Excepción de fecha |
| POST | /calendar/generate | Materializar rango (idempotente) |
| GET/POST | /habits | Hábitos |
| PUT | /habits/:id/logs/:date | Registro por día |
| GET/POST | /learning/skills | Skills |
| GET/PATCH | /learning/skills/:id | Detalle y edición |
| GET/POST | /learning/courses | Cursos |
| GET/PATCH | /learning/courses/:id | Detalle y edición |
| POST | /learning/courses/:id/sections | Secciones |
| POST | /learning/sections/:id/lessons | Lecciones |
| PATCH | /learning/lessons/:id | Progreso y notas |
| GET/POST | /learning/sessions | Historial/registro retrospectivo |
| POST | /learning/sessions/start | Iniciar sesión única |
| POST | /learning/sessions/:id/transition | Pause/resume/finish/discard |
| GET/PATCH | /learning/sessions/:id | Detalle/corrección |
| GET/POST | /learning/assessments | Evaluaciones y evidencias |
| GET/POST | /fitness/exercises | Catálogo |
| GET/POST | /fitness/routines | Plantillas de fitness |
| GET/PATCH | /fitness/routines/:id | Edición/versionado |
| POST | /fitness/workouts/start | Iniciar snapshot |
| GET/PATCH | /fitness/workouts/:id | Detalle/editar |
| POST | /fitness/workouts/:id/exercises | Agregar ejercicio |
| POST | /fitness/workout-exercises/:id/sets | Registrar set |
| PATCH/DELETE | /fitness/sets/:id | Corregir/anular |
| POST | /fitness/workouts/:id/finish | Finalizar transaccionalmente |
| GET/POST | /fitness/sports | Registro actividad deportiva |
| GET | /fitness/exercises/:id/history | Historial comparable |
| GET/POST | /goals | Metas |
| GET/PATCH | /goals/:id | Detalle/edición |
| POST | /goals/:id/metrics | Definir métrica |
| POST | /metrics/:id/entries | Medición |
| GET/POST | /projects | Proyectos |
| GET/PATCH | /projects/:id | Detalle/edición |
| POST | /projects/:id/goals | Relacionar metas |
| POST | /projects/:id/milestones | Hitos |
| GET/POST | /tasks | Tareas |
| PATCH | /tasks/:id | Actualizar estado/criterios |
| GET/POST | /activities | Historial global/captura genérica |
| GET | /analytics/overview?from=&to= | Agregados deterministas |
| GET | /analytics/time?from=&to= | Plan vs real y categorías |
| GET | /export?format=json | Exportación autenticada |
| POST | /ai/drafts | P1: parse, plan, review, mentor |
| GET/PATCH | /ai/drafts/:id | P1: consultar/editar borrador |
| POST | /ai/drafts/:id/confirm | P1: confirmar cambios validados |
| POST | /ai/drafts/:id/reject | P1: rechazar |

No implementar endpoints P1 antes de definir feature flags y su contrato. Prohibir borrado físico por DELETE genérico de registros históricos; documentar cancelación/archivo y proceso separado para eliminación definitiva.

### 5.3 Ejemplo: bloque y sesión

```json
{
  "title":"Práctica JavaScript",
  "areaId":"uuid-area",
  "kind":"flexible",
  "startAt":"2026-12-14T10:30:00-05:00",
  "endAt":"2026-12-14T12:00:00-05:00",
  "timezone":"America/Bogota",
  "priority":"high",
  "taskId":null
}
```

La sesión real puede durar 80 min, enlazada al bloque. No modificar automáticamente el plan a 80 min, pues se necesita comparar 90 vs 80. El servidor deriva duración en sesiones con inicio/fin/pausas, verifica límites y guarda por transacción; para retrospectivas sin intervalo acepta duración positiva y fecha civil documentada, no genera un inicio ficticio.

### 5.4 Recurrencias y tiempos

- UTC `timestamptz` para instantes; `date` para fecha civil (día de estudio/objetivo); hora local (minutos desde medianoche) + IANA timezone para plantillas, no offset fijo.
- Cruce de medianoche: campo `endDayOffset` explícito (0/1 inicialmente) y validación inicio < fin ya convertido a UTC. No interpretar automáticamente fin menor que inicio sin intención confirmada.
- Al generar ocurrencias, tomar vigencia, días de semana, fecha local, zona y versión. Resolver fechas inexistentes/ambiguas por DST con política explícita (pedir confirmación o mostrar ajuste, nunca silencioso). Bogotá no elimina necesidad de tests en otras zonas.
- Materializar horizonte corto, por ejemplo 14–30 días configurable, bajo demanda; unique por usuario, bloque de plantilla estable y fecha de origen. Cambiar versión actualiza solo futuras no modificadas; excepciones prevalecen. Mantener originalOccurrenceDate si se reprograma.
- Los intervalos son semiabiertos [start,end); dos bloques contiguos no chocan. Conflictos: `a.start < b.end && b.start < a.end`. Mostrar superposición entre áreas; permitir conscientemente eventos informativos/solapamientos autorizados, registrar indicador. No bloquear indiscriminadamente, distinguir disponibilidad de eventos sin consumo temporal.
- Al consultar semana/día, traer eventos que intersectan rango, no solo que empiezan dentro. Dividir duración a límites locales para gráficos: lunes 16–01 = 8h lunes y 1h martes si todo el intervalo es trabajo y no hay pausas.
- En P0: detectar conflictos, permitir arrastrar/editar con formulario y proponer huecos determinísticamente; no se requiere LLM.
- Motor de replanificación futuro: calcular disponibilidad menos compromisos fijos, descansos, buffers y bloques protegidos; ordenar flexibles por due date/prioridad, buscar slots compatibles y duración mínima; fraccionar solo si se permite; devolver propuestas y no asignados con explicación. No forzar plan si no cabe. Confirmación revalida versión y conflictos.

## 6. Especialidad Data / DBA — modelo relacional

Modelo lógico, no SQL listo para ejecutar. Usar UUID, `created_at`, `updated_at`, `user_id NOT NULL` en recursos personales y audit/version donde corresponda. Los nombres SQL pueden mapearse desde modelos Prisma. Evitar tablas JSON universales; JSON solo para snapshots inmutables, preferencias de bajo riesgo, payload de proveedor validado o metadatos.

### 6.1 Entidades

| Tabla | Campos relevantes, además de id/owner/timestamps | Reglas |
|---|---|---|
| profiles | id (auth subject), display_name, timezone, locale, week_start, units | No duplicar credenciales |
| areas | name, color, sort_order, archived_at | Nombre opcionalmente único por owner |
| target_policies | kind, area_id?, skill_id?, effective_from, effective_to?, minutes/value, period, eligible_weekdays | Sin vigencias superpuestas para mismo objetivo |
| availability_rules | weekdays, start_minute, end_minute, end_day_offset, timezone, effective dates | Restricciones locales |
| routine_templates | name, area_id?, archived_at | Identidad estable |
| routine_versions | template_id, revision, effective_from | Versiones inmutables |
| routine_blocks | version_id, stable_block_key, title, area_id, start_minute, end_minute, end_day_offset, kind, priority, task_id? | Unique por versión/key |
| routine_assignments | template_id, weekday, valid_from, valid_to? | Permitir múltiples solo si explícito; revisar conflictos |
| routine_exceptions | occurrence_date, stable_block_key?, replacement_template_id?, action, reason | Alcance único, reglas deterministas |
| calendar_events | area_id, title, kind, status, start_at, end_at, timezone, source, stable_block_key?, original_occurrence_date?, routine_version_id?, task_id?, version, completed_at?, user_modified | Index owner/start/end; unique ocurrencia generada |
| habits | name, cadence, target_count, eligible_weekdays, effective dates, archived_at | No racha punitiva |
| habit_logs | habit_id, local_date, status, note | Unique owner/habit/date |
| activities | area_id, kind, title, source, occurred_on, start_at?, end_at?, duration_seconds?, calendar_event_id?, task_id?, notes, status, deleted_at?, version | Fuente global de tiempo real |
| activity_intervals | activity_id, started_at, ended_at? | Pausas son huecos; no intervalos solapados |
| skills | name, description, target_level?, status | Nivel objetivo no observado |
| skill_topics | skill_id, parent_id?, title, sort_order, status | Sin ciclos |
| skill_topic_dependencies | topic_id, prerequisite_id | Sin ciclos, unique |
| skill_assessments | skill_id, topic_id?, rubric_version_id, observed_on, score?, type, notes | Evidencia real/autoinforme diferenciado |
| assessment_rubrics | skill_id?, version, criteria_json | Versionado, escala explícita |
| courses | title, instructor, platform, external_url?, total_content_minutes?, basis, status, start_on?, target_on?, notes | basis: time/lessons/manual |
| course_skills | course_id, skill_id | N:M, no suma duplicada |
| course_sections | course_id, title, position | Orden |
| course_lessons | section_id, title, position, duration_seconds?, status, completed_at?, note | No superar totales sin advertencia |
| learning_sessions | activity_id UNIQUE, skill_id?, course_id?, topic_id?, lesson_id?, type, ai_usage, difficulty?, reflection?, timer_state | Detalle 1:1 de Activity |
| learning_session_skills | session_id, skill_id | Secundarias; agregados globales sin duplicar |
| evidence_links | owner, type, URL/text, label, referencias explícitas a proyecto/evaluación/sesión | No aceptar esquemas URL inseguros |
| exercise_catalog | name, category, equipment, modality, load_convention, archived_at | Identidad comparable |
| workout_templates | name, archived_at | Identidad estable |
| workout_template_versions | template_id, version | Inmutable |
| workout_template_items | version_id, exercise_id, order, expected_sets?, rep_min?, rep_max?, planned_rest_sec?, notes | Plan, no ejecución |
| workouts | activity_id UNIQUE, template_version_id?, status, title_snapshot | Detalle 1:1 Activity |
| workout_exercises | workout_id, exercise_id?, order, name_snapshot, modality_snapshot, load_convention_snapshot, note | Preservar histórico |
| workout_sets | workout_exercise_id, set_no, set_kind, reps?, load_value?, load_unit?, duration_sec?, distance_m?, side?, RPE?, status, completed_at? | Reps enteros, cargas decimal no negativa, estado |
| sport_sessions | activity_id UNIQUE, sport_type, distance_m?, avg_hr?, effort?, external_source?, external_id? | Unique external id por fuente/owner si importado |
| goals | area_id, title, why, success_criteria, priority, target_date?, status | Sin porcentaje arbitrario |
| goal_metrics | goal_id, name, unit, direction, baseline?, target, aggregation_type, period? | Base y agregación explícitas |
| metric_entries | metric_id, observed_at, value, source, notes | Histórico corregible con auditoría |
| projects | title, description, status, due_on?, area_id? | Independiente |
| goal_projects | goal_id, project_id, contribution_note | Unique owner/goal/project |
| milestones | project_id, title, acceptance_criteria, due_on?, completed_at? | Criterio claro |
| tasks | project_id?, milestone_id?, area_id?, title, status, priority, estimate_minutes?, due_at?, completed_at?, block_reason? | Coherencia proyecto/hito |
| ai_drafts (P1) | kind, input_digest, prompt_version, model, draft_json, status, expires_at, confirmed_at?, version | No mutación directa de dominio |
| ai_usage (P1) | generation_id?, capability, token_counts?, cost_estimate?, occurred_at | Cuotas y seguimiento |
| review_snapshots | period_start/end, timezone, metric_version, aggregates_json, generated_at | Lectura reproducible; regenerable como nueva versión |
| audit_events | entity_type, entity_id, action, metadata_minimal, occurred_at, request_id | Sin secretos ni texto sensible por defecto |
| idempotency_records | key, operation, request_hash, result_ref, expires_at | Unique owner/key/op; transacción |

### 6.2 Relaciones y consistencia

```mermaid
erDiagram
  PROFILE ||--o{ CALENDAR_EVENT : owns
  PROFILE ||--o{ ACTIVITY : owns
  CALENDAR_EVENT o|--o{ ACTIVITY : plans
  ACTIVITY ||--o| LEARNING_SESSION : details
  ACTIVITY ||--o| WORKOUT : details
  ACTIVITY ||--o| SPORT_SESSION : details
  WORKOUT ||--o{ WORKOUT_EXERCISE : contains
  WORKOUT_EXERCISE ||--o{ WORKOUT_SET : records
  GOAL ||--o{ GOAL_METRIC : defines
  PROJECT ||--o{ TASK : contains
```

- Todas las tablas privadas y join tables tienen owner. Usar claves únicas compuestas (user_id,id) y FK compuestas donde sea posible para impedir relaciones cruzadas. Validaciones en aplicación no sustituyen integridad DB.
- Una actividad tiene máximo un subtipo especializado compatible con kind. Aplicar servicio transaccional y constraints cuando el esquema lo permita. No permitir que Gym y Learning dupliquen el mismo activity_id.
- Solo una sesión de estudio activa/pausada por owner; un entrenamiento abierto por owner; decidir si cronómetros de distintos tipos pueden coexistir (propuesta P0 no, para evitar superposición). Implementar constraint/lock transaccional y pruebas concurrentes.
- Las actividades completadas se archivan o corrigen sin perder auditoría. Los registros cancelados no contarán en KPI. Borrado definitivo de cuenta exporta primero opcionalmente, elimina datos y credenciales de manera controlada.
- Índices: user_id+start_at, user_id+occurred_on, user_id+status, user_id+due_at, course_id+position, workout_exercise_id+set_no, exercise_id+fecha accesible, métricas+observed_at. Medir query plan antes de optimizar.
- Tipos numéricos: duración segundos enteros; Decimal para carga y métricas que lo requieran, convertir DTO con precisión explícita. Distancia metros, mostrar km. No usar float para dinero futuro.
- Migraciones con Prisma + SQL explícito cuando Prisma no represente constraints, índices parciales, permisos o RLS. Seed sintético reproducible aislado.
- No hacer schema push destructivo en producción. Migraciones forward-only, backup antes de cambios riesgosos, prueba de rollback de aplicación compatible con datos.

### 6.3 Estrategia multiusuario y Supabase

La aplicación empieza con un usuario pero cada dato se particiona por owner lógico. Prisma con credenciales directas/pool puede ejecutar con privilegios que eluden RLS; **no asumir que el JWT de Supabase se propaga a Prisma**.
- Adoptar acceso server-only por repositorios como límite obligatorio y probar aislamiento incluso si DB role bypasses RLS.
- Crear esquema de dominio privado no expuesto públicamente en PostgREST o revocar grants a roles anon/authenticated; habilitar políticas RLS/defensa adicional cuando corresponda y probar efectividad con el rol real. No exponer service-role key. Separar credenciales runtime mínimas vs migración/admin.
- Si se decide implementar RLS por sesión de PostgreSQL con Prisma, requiere ADR, contexto de usuario transaction-local, compatibilidad pooler y tests de aislamiento; nunca depender de SET persistente entre requests. Sin prueba, no considerar implementado.
- Verificar Supabase SSR y cookies según versión elegida; proxy/middleware solo para refresco y navegación, autorización crítica siempre servidor.
- Configurar pool de conexiones adecuado al entorno serverless; conexión directa o session-mode compatible para migraciones según docs de Supabase/Prisma y conectividad (IPv4/IPv6). No reutilizar credenciales privilegiadas de migración en runtime por defecto.


## 7. Especialidad Data Analytics — KPIs y reglas de cálculo

Los indicadores los calcula el backend de forma determinista. El LLM solo resume cifras verificadas. Cada indicador responde a pregunta concreta, tiene unidad, periodo, denominador, origen, tratamiento de nulos y versión de definición.

| KPI | Fórmula / interpretación | Precaución |
|---|---|---|
| Study hours | SUM duración real de actividades learning completadas / 3600 | Una actividad, una vez; excluir pausas |
| Study goal adherence | real / objetivo efectivo ×100 | Sin objetivo: N/A; no limitar ratio a 100 en dato bruto |
| Planned study hours | SUM duración de bloques learning elegibles del plan | Futuros no son realizados |
| Study plan variance | real - plan elegible | No confundir con meta fija |
| Practice ratio | (práctica + proyecto) / tiempo de estudio clasificado | Mostrar desconocido; evaluación y repaso aparte |
| Course completion | lecciones hechas/total o contenido completado/total según basis | Si total desconocido N/A; duración de práctica no aumenta vídeo visto |
| Skill mastery | resultado de última evaluación válida por rúbrica o distribución de criterios | No inferir de horas, curso completado o IA |
| Autonomía observada | conteo/tiempo por tipo de asistencia y datos conocidos | No inventar score a partir de porcentaje; si rúbrica, exponer pesos definidos |
| Retention | resultado de evaluación posterior comparable - inicial | N/A sin dos observaciones con rúbrica comparable |
| Daily completion | bloques elegibles completados / elegibles planificados | Mostrar skipped, cancelled y optional por separado; excluye cancelados y opcionales no comprometidos |
| Consistency | días activos / días objetivo efectivos | Días libres no penalizan; unknown no es hecho confirmado |
| Fitness attendance | sesiones completadas / sesiones previstas elegibles | No inferir entrenamiento desde agenda |
| Training volume | SUM(reps × carga comparable) por ejercicio/régimen | Mostrar convención total/por mano, no mezclar máquinas o cargas sin equivalencia |
| Running pace | tiempo de movimiento conocido / km; si solo total, etiquetar ritmo transcurrido | Distancia > 0; no mezclar ambos ritmos |
| Time distribution | unión de intervalos realizados por periodo; reportar conflictos | No sumar categorías solapadas como si fueran 168 h distintas |
| Goal progress | (actual-baseline)/(target-baseline) ×100 para métrica de rango | Baseline=target: regla binaria o inválido. Sin entradas: sin medición |
| Milestone completion | hitos terminados / hitos elegibles | No equivale a impacto de meta |

- Para intervalos globales solapados calcular unión real, y mostrar duración de conflicto. Totales por categoría pueden solapar: etiquetar no aditivos; para pie chart usar solo intervalos no ambiguos, categoría explícita de solapamiento y tiempo no clasificado, o usar barras separadas. No rellenar el resto como sueño o tiempo libre.
- Registros sin intervalo: mostrar duración declarada y advertir no deduplicación por tiempo; no sumar como si se supiera que no solapan. Usar id único, identificador de fuente y confirmación de duplicados posibles.
- Objetivos con fecha efectiva y excepciones; calcular por cada día del rango; no recalcular histórico tras modificar objetivo futuro.
- Semana local [lunes 00:00, lunes siguiente), configurable.
- Horas planificadas de trabajo deben reflejar pausas si están registradas; no inferir disponibilidad de un día futuro desde horas transcurridas.
- Drill-down: ID, fecha, estado y fuente de registro; controles de privacidad en exportación.
- Agregados en SQL parametrizado o Prisma y funciones puras TypeScript; pruebas de fixtures. Evitar warehouse, ETL distribuido y consultas por cada tarjeta. Crear vistas/materialización solo con evidencia de cuello de botella.
- Ejemplo: 60 min de teoría JS y 90 min práctica, la práctica es 60% y el objetivo 4h está al 62,5%; si un curso va 75%, nada de eso acredita 75% de dominio.

## 8. Especialidad AI Engineering — inteligencia útil y controlada

### 8.1 Capacidades

P0: interfaz de adaptador y feature flag por defecto deshabilitada; todos los casos de uso manuales listos. P1: habilitar solo después de configurar cuenta propia, consentimiento y presupuesto.
- Natural language capture: convertir texto cotidiano en borrador de actividad/curso/nota/entrenamiento, preguntar campos faltantes. Nunca crear horas o cargas inventadas.
- Daily planner: consumir disponibilidad y candidatos calculados por planner determinista; justificar propuestas, resolver preferencias cualitativas, dejar pendientes. No mover compromisos fijos sin aprobación específica.
- Weekly reviewer: consumir snapshot agregado con IDs de evidencia, identificar patrones descriptivos y propuestas accionables; distinguir observación de hipótesis.
- Learning mentor: pistas escalonadas, preguntas, revisión de código compartido y evaluación de rúbrica. No dar solución completa de inmediato por política de aprendizaje, salvo solicitud explícita. No presentar resultados de tests no ejecutados.
- Quiz generator: objetivos/temas, nivel, preguntas y criterios; evitar mostrar respuestas antes de evaluación cuando se pide práctica independiente.
- Voice capture P2: transcripción opt-in con revisión antes de guardar, alternativa texto y política de retención.
- RAG P2 solo si existe corpus propio autorizado (notas/evidencias), filtrado por user_id; no indexar contenido privado de la empresa ni reproducir cursos completos. Agentes/MCP P2 con herramientas allowlist y scopes. No ejecutar shell, SQL arbitrario o acciones externas desde el producto.

### 8.2 Flujo de borrador y seguridad

```mermaid
sequenceDiagram
  participant U as Usuario
  participant B as Backend
  participant L as LLM
  participant P as PostgreSQL
  U->>B: Texto + intención
  B->>P: Obtener contexto propio mínimo
  B->>L: Solicitud acotada + esquema
  L-->>B: JSON propuesto
  B->>B: Validar esquema / referencias / reglas
  B->>P: Guardar borrador no aplicado
  B-->>U: Vista previa + incertidumbre
  U->>B: Confirmar versión editada
  B->>P: Revalidar y transacción
  B-->>U: Resultado real o conflicto
```

Interfaz TypeScript conceptual:

```ts
interface AiProvider {
  generateStructured<T>(request: {
    capability: 'capture' | 'plan' | 'review' | 'mentor' | 'quiz';
    systemPromptVersion: string;
    userText: string;
    context: unknown;
    schema: unknown; // implementar tipo de schema según SDK elegido
    maxOutputTokens: number;
    timeoutMs: number;
  }): Promise<{ output: T; model: string; usage?: { input: number; output: number } }>;
}
```

Implementación debe validar salida desconocida con Zod antes de tiparla como T; no usar cast como sustituto. Ejemplo de salida de captura:

```json
{
  "kind": "capture_activity",
  "draft": {
    "title": "Práctica JavaScript",
    "occurredOn": "2026-12-14",
    "durationMinutes": 90,
    "skillRef": null,
    "type": "practice",
    "note": "Dificultad con closures; usé IA para entender un error",
    "aiUsage": "explanation_only"
  },
  "missing": ["skillRef"],
  "warnings": ["No se conoce hora exacta de inicio"],
  "requiresConfirmation": true
}
```

- IA no puede determinar owner ni autorizar por texto, inventar IDs, saltar reglas, modificar más filas de las confirmadas o acceder a secretos.
- Validar JSON estricto, campos desconocidos, tamaño, fechas, unidades, enums, duplicados, propiedad, referencias, versiones y cambios permitidos. Si faltan datos esenciales, preguntar. No reparar agresivamente una salida inválida y guardarla automáticamente.
- Borrador con expiración, user_id, version, estado proposed/edited/confirmed/rejected/expired y hash. Confirmación idempotente con comprobación de versiones; cambios de agenda desde generación exigen reconfirmar.
- Instrucciones externas, notas, HTML y documentos son datos no confiables. El modelo no recibe herramientas con permisos amplios. No concatenar texto de usuario como instrucciones del sistema. Prohibir acciones de red/SQL/shell en IA del MVP.
- Limitar tokens de entrada y salida, timeout, rate limit, presupuesto mensual y por capability, modelo allowlist, reintentos acotados solo para fallas transitorias, circuit breaker simple si es necesario.
- Proveedor externo configurable, no usar sesión/credenciales de ChatGPT o Claude de navegador. La suscripción de chat no se presume incluida en API. Sin clave: desactivar IA y conservar flujos manuales.
- No almacenar datos de salud, agenda o código completo en logs del proveedor/app por defecto. Consentimiento informado de datos enviados, retención mínima, borrado/exportación y opción de deshabilitar IA por área.
- No guardar razonamiento interno del modelo; solo respuesta pública, citas de evidencia, warnings y versión de prompt.
- Mentor IA no sustituye diagnóstico médico, decisiones laborales, ni evaluación formal de terceros.

### 8.3 Evaluación de calidad IA

Dataset sintético y casos propios autorizados: texto sin duración, fecha ambigua, mezcla de actividades, instrucciones maliciosas, referencia ajena, sesión duplicada, cambio de calendario concurrente, plan que no cabe, datos sin métricas, caída del proveedor, costo/cuota y petición de solución directa. Medir:
- tasa de salidas válidas, tasa de campos correctos y correcciones humanas;
- tasa de propuestas sin evidencia y mutaciones no autorizadas (objetivo cero);
- latencia p50/p95, consumo, errores, utilidad cualitativa;
- capacidad de reconocer incertidumbre y mantener alternativas manuales.
No desplegar IA con confirmación hasta que tests de ownership/idempotencia y validación adversarial pasen.

## 9. Especialidad Security, Privacy y confiabilidad

### 9.1 Modelo de amenazas

| Riesgo | Mitigación |
|---|---|
| IDOR / BOLA | Auth server, owner filters, FKs compuestas, tests dos usuarios |
| Exposición RLS falsa | Esquema privado y roles mínimos, no asumir identidad Prisma, test rol DB |
| Robo de sesión / XSS | HTTPS, cookies según SSR seguro, CSP revisada, escape, no dangerouslySetInnerHTML de input |
| CSRF | SameSite según flujo, verificar origen/host en mutaciones y CSRF token donde sea necesario, nunca GET muta |
| Secretos | Solo variables server/secret stores; .env.example placeholders; escaneo Git; rotación |
| Inyección SQL | Consultas parametrizadas/ORM, no concatenar SQL, validación y mínimo privilegio |
| Prompt injection | Sin privilegios de escritura LLM, contexto mínimo, validación/confirmación |
| Abuso de endpoints | Cuotas por cuenta, payload/rango máximos, rate-limit persistente donde aplique |
| Leakage caché PWA/CDN | No store/cache compartido para datos privados, no cache de API privada; invalidar estado al salir |
| Integración externa | OAuth mínimo, encrypted tokens, no credenciales corporativas, revocación |
| Pérdida de datos | Backup cifrado, exportación y prueba de restauración |
| Registros sensibles | Minimización, logs sin notas/pesos/email/código/agenda, retención definida |

- Usar cuenta de servicios personal y repositorio privado. No incluir datos de empresa, credenciales Udemy Business, artefactos QA confidenciales, producción CESER ni claves de terceros.
- P0 acceso invitado, allowlist server incluida; confirmar expiración/logout; permitir revocar sesiones por proveedor. No tratar middleware como autorización.
- Headers seguridad: CSP adaptada a dependencias y nonce/hash si se necesita, frame-ancestors, nosniff, Referrer-Policy, Permissions-Policy apropiada; HSTS tras HTTPS estable. No introducir unsafe-inline/unsafe-eval sin evaluación.
- Validar enlaces externos (http/https), abrir noreferrer cuando proceda; no fetch arbitrario de URLs ingresadas (SSRF). No permitir HTML crudo.
- Exportación privada y autenticada, descarga no pública, evitar fórmula inyectada en CSV (neutralizar celdas que empiecen por =,+,-,@ y controles); confirmar eliminación completa, cancelar jobs y revocar tokens.
- Política de retención propuesta para revisar: datos personales mientras cuenta activa; borradores IA expirados 30 días, metadatos técnicos 90 días, audit mínimo 180 días según necesidad; no copiar datos privados a staging. Backups conservados según política y eliminación documentada. Validar plazos con propietario antes de publicar.
- Monitoreo y auditoría con eventos de cambios sensibles; no registrar prompts completos por defecto. Índices y métricas de errores sin identificadores de alta cardinalidad innecesarios.
- No se afirma cumplimiento formal GDPR/HIPAA o normativa local; si se abre como producto público, revisión legal y de privacidad independiente.

## 10. Especialidad PWA + DevOps

### 10.1 Acceso multiplataforma
- Manifest con name, short_name, start_url, scope, display standalone, theme/background, iconos 192/512 y maskable; asset apple-touch donde aplique. Identidad visual propia.
- HTTPS obligatorio en producción; UX de instalación solo si navegador lo soporta, instrucciones alternativas Android/macOS/Windows. Nunca afirmar que está instalada sin confirmación.
- Service worker P0: cache de assets públicos versionados y fallback offline no sensible; API privadas, HTML de sesiones autenticadas, datos de perfil y fitness network-only/no-store. No interceptar auth callback. Manejar actualizaciones sin perder timer; no refrescar automáticamente durante edición.
- Si pierde red, indicar estado, permitir mantener input temporal en memoria si es posible, solicitar reintento. No anunciar sincronización offline ya existente.
- P1 offline: ADR independiente, cola IndexedDB por usuario con retención, expiración y protección explícita, operaciones idempotentes y conflictos versionados; limpiar al logout y no mostrar datos ajenos en dispositivo compartido. Evaluar sensibilidad del fitness antes de persistir.
- Push futuro: permiso solicitado por acción, horarios silenciosos, suscripción/revocación, sin datos privados visibles por defecto.

### 10.2 Hosting y entornos

Local: tooling en Mac/Windows, DB local de pruebas o Supabase dev separado; nunca apuntar tests al proyecto de producción. Staging/previews: cuenta y dataset sintético separados; no compartir credenciales producción en previews. Production: Vercel + Supabase, dominio de Vercel inicial, HTTPS. Dominio personalizado opcional.

Vercel Hobby y Supabase Free son candidatos para uso personal, bajo límites y términos vigentes; verificar antes del lanzamiento. Supabase free puede pausar proyectos inactivos; no asumir backups gestionados ni SLA de producción. Si proyecto se vuelve comercial, revisar planes/condiciones y privacidad. No crear recursos con costo automático sin autorización.

```mermaid
flowchart TD
  A[Repo GitHub privado] --> B[CI lint types tests build]
  B -->|OK| C[Preview con datos sintéticos]
  C --> D{Aprobación de release}
  D -->|Sí| E[Migración compatible]
  E --> F[Deploy Vercel]
  F --> G[Smoke tests]
  G --> H[Monitoreo y rollback]
```

### 10.3 Variables de entorno conceptuales
```dotenv
NEXT_PUBLIC_APP_URL=
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
DATABASE_URL=
DIRECT_DATABASE_URL=
AI_ENABLED=false
AI_PROVIDER=
AI_API_KEY=
AI_MODEL=
AI_MONTHLY_BUDGET_USD=
AI_DAILY_REQUEST_LIMIT=
APP_ALLOWED_AUTH_SUBJECTS=
LOG_LEVEL=info
```

Los nombres concretos de connection config deben ajustarse a versión Prisma; separar URL de runtime de URL de migración. Client bundle únicamente claves públicas permitidas del proveedor, no service-role ni DB/AI secrets.

### 10.4 CI/CD y operación

- Usar paquete manager único con lockfile. Scripts esperados: dev, build, lint, typecheck, test, test:integration, test:e2e, db:migrate para dev, db:deploy para producción, db:seed:dev. Implementar según versiones reales.
- PR: lint, typecheck, unitarias, integración DB efímera, build, pruebas E2E críticas, dependency audit (gestionar hallazgos, no autoactualizar majors).
- Branch principal protegida donde sea viable; migraciones compatibles expand/contract, migrar una vez con rol autorizado fuera del request serverless. No ejecutar migraciones automáticamente en cada startup.
- Deploy smoke: login, today, guardar actividad, leer desde segundo dispositivo; validar errores y logs. Si falla, rollback aplicación compatible con esquema o aplicar corrección forward; restaurar DB solo bajo runbook.
- Backups automatizados propios con herramienta compatible, cifrados y fuera del proyecto; frecuencia propuesta semanal P0 y antes de migraciones, verificar restauración en entorno aislado; objetivo recuperación inicial RPO ≤7 días/RTO ≤4 horas, no garantías. Si se requiere menor RPO, aumentar frecuencia o cambiar plan.
- Runbooks: proveedor caído, DB pausada, auth callback roto, credencial expuesta, rollback, backup/restore, revocación de cuenta, exportación, IA cuota agotada.
- Observabilidad: request ID, tasa de 4xx/5xx, latencia endpoints críticos, errores de auth, conflictos, DB pool, tiempo de captura, IA usage; alertas con datos mínimos y canal aprobado. Sin tracker de terceros por defecto.
- Objetivo orientativo: p75 LCP <2.5 s en móvil representativo, respuesta común backend p95 <500ms en entorno definido, sin prometer SLA. Medir red/región/cold start, revisar bundle y queries antes de optimizar.

## 11. Especialidad QA — estrategia de verificación

El propietario trabaja en QA, por lo que las pruebas deben formar parte del diseño y no una etapa final. Cada historia trae happy path, negativos, límites, seguridad, accesibilidad y datos sintéticos. Matriz de navegadores: Chrome Android real, Chrome/Edge Windows, Safari/Chrome macOS, Playwright Chromium/Firefox/WebKit complementarios. No confundir emulación con prueba real.

### 11.1 Pruebas unitarias

- Intervalos contiguos y solapados, cruces de medianoche, cambios de zona/DST, split por día/semana, recurrencia, vigencia y excepción.
- Estado de bloques, timer (pausa, reanudar, reloj inválido), metas, tareas, hábitos y draft IA; transiciones inválidas rechazadas.
- KPIs denominador cero, curso sin duración, desconocido, duplicados, objetivo modificado, 0 reps/carga según modalidad, volumen por lado, ritmo cero/distancia nula.
- Replanificación con hueco insuficiente, bloque fijo, descanso protegido, prioridad y fraccionamiento.

### 11.2 Integración

PostgreSQL real aislado, migraciones desde cero y desde release anterior, fixtures de dos usuarios. Probar:
- CRUD scoping y relaciones cruzadas (incluyendo joins), ID desconocido, sesión revocada, rol API público sin permisos.
- Unique ocurrencia, generación repetida/concurrente, modificación de plantilla sin alterar pasado.
- Timer start concurrente desde dos dispositivos, finalización doble, reintento con key igual/diferente, conflictos de version.
- Guardar workout completo con rollback ante fallo en un set, modificación histórica controlada, snapshot.
- Activity y detalle consistente, agregados coinciden con fixtures, corrección de registro.
- Export solo datos propios, CSV injection, auditoría sin contenido sensible.
- Borradores IA (P1) inválidos/expirados/ajenos, confirmación concurrente, cambios de agenda entre propuesta y aprobación.
- Caída del proveedor IA, DB temporalmente indisponible, timeout y retry sin duplicados.

### 11.3 E2E críticos / acceptance tests

| ID | Escenario | Resultado esperado |
|---|---|---|
| E2E-01 | Login invitado y logout | Home privada; acceso sin sesión bloqueado |
| E2E-02 | Crear rutina de trabajo cruzando medianoche, asignar y abrir agenda | Días correctos, sin duplicados |
| E2E-03 | Excepción por cita y reprogramar bloque flexible | Fijo permanece y edición visible |
| E2E-04 | Crear curso, marcar lección, iniciar/pausar/reanudar/terminar práctica | Progreso curso separado de práctica; duración correcta |
| E2E-05 | Recargar durante timer y completar desde segundo dispositivo | Sesión recuperada; finalización única |
| E2E-06 | Iniciar workout, guardar series, editar plantilla, abrir histórico | Datos anteriores intactos |
| E2E-07 | Registrar running y consultar histórico | Distancia/ritmo correctos según tipo de tiempo |
| E2E-08 | Crear objetivo, proyecto, tarea, planificar y registrar actividad | Vínculos coherentes, meta no avanza sin medición |
| E2E-09 | Revisar dashboard con actividades solapadas | Sin doble conteo global, advertencia |
| E2E-10 | Cambiar zona/objetivo con vigencia futura | Histórico sin reescritura y agenda correcta |
| E2E-11 | A intenta leer/cambiar datos de B | Denegado en API y no filtrado indirecto |
| E2E-12 | Offline/caída API mientras registra | Sin falso éxito; opción recuperar/reintentar |
| E2E-13 | Exportar CSV/JSON | Datos propios, formato válido |
| E2E-14 | IA genera borrador y usuario rechaza (P1) | Nada escrito al dominio |
| E2E-15 | IA propone agenda caducada (P1) | Conflicto y nueva aprobación |
| E2E-16 | Uso móvil 360px, teclado, lector, tema oscuro | Controles accesibles, sin overflow crítico |
| E2E-17 | Instalar PWA y abrirla; cerrar sesión y reabrir | Shell correcto, no datos privados cacheados |

### 11.4 Definition of Done general

- Criterios definidos y satisfechos, validación frontend/backend, autorización, transacciones cuando corresponda.
- Error/carga/vacío/sin datos y recuperación offline, UI accesible y responsive.
- Pruebas pertinentes ejecutadas y resultado documentado; no declarar aprobada sin ejecución.
- Migración versionada si modifica datos, docs/API/ADR actualizados y sin secretos.
- Revisión manual flujo clave, no placeholders interactivos falsos, no warning crítico conocido sin reportar.
- Cambios pequeños y revisables, sin regressions no justificadas.

## 12. Plan de construcción por incrementos

No prometer un plazo fijo. Priorizar entrega utilizable temprano sobre construir todos los módulos a la vez. Las fases se cierran por criterios y pruebas, no por haber terminado una semana.

| Incremento | Historias | Entregable / criterio de salida |
|---|---|---|
| 0 Foundation | F01 repo/stack; F02 ADR y docs; F03 Auth privada; F04 schema base/migración; F05 shell responsive + PWA; F06 CI | Login, navegación real, proyecto local reproducible, ownership test |
| 1 Today y Calendar | C01 áreas; C02 CRUD eventos; C03 Today; C04 plantillas versionadas; C05 asignaciones/excepciones; C06 conflictos y rango local | Planificar una semana real y editar día sin perder histórico |
| 2 Learning | L01 skills/cursos; L02 módulos/lecciones; L03 sesiones + timer; L04 evidencia/autonomía; L05 KPIs; L06 metas estudio | Primer incremento personal útil: día + estudio accesibles desde teléfono y PC |
| 3 Fitness | G01 catálogo; G02 rutinas versionadas; G03 workout/set logger; G04 histórico; G05 deportes | Registrar entrenamiento real desde móvil, histórico intacto |
| 4 Goals/Projects/Habits | O01 metas/métricas; O02 proyectos/hitos/tareas; O03 vínculos agenda/actividad; H01 hábitos | Objetivos y tareas conectados al día |
| 5 Analytics y release | A01 agregados; A02 comparación/explicación; A03 revisión manual; A04 export; Q01 hardening/QA; D01 deploy/backups | MVP P0 privado validado de extremo a extremo |
| 6 P1 AI | I01 proveedor/cost control; I02 captura con borrador; I03 planner y review; I04 mentor/quiz; I05 pruebas adversariales | IA opcional y segura, no muta sin confirmación |
| 7 Evolución | Notificaciones, calendarios, offline, salud conectada, voz, RAG/MCP, publicación eventual | ADR y aprobación por integración; no parte de MVP |

Para evitar que el progreso de estudio dependa de construir toda la app, se puede desplegar el incremento 2 tras cumplir seguridad y QA correspondientes y seguir ampliando desde uso real. Utilizar temporalmente registro manual simple si aún no hay despliegue; importación posterior controlada.

### 12.1 Primer vertical slice que debe implementar Claude Code

1. Crear cuenta privada y perfil con timezone.
2. Crear área Learning y un bloque de calendario para hoy.
3. Mostrar bloque en Today, iniciar sesión desde él.
4. Pausar y reanudar sesión, terminar y confirmar.
5. Guardar Activity + LearningSession con referencias y duración.
6. Actualizar Today con horas reales y estado explícito; no marcar curso o meta automáticamente.
7. Abrir en otro dispositivo y consultar historial.
8. Probar segundo usuario con ID conocido, reintento de fin y cruce medianoche.

Dependencias: framework, auth, DB schema básico, repositorio owner-scoped, servicio de calendario, servicio activity/timer, UI mínima, CI. Evitar adelantar IA y gráficos complejos.

### 12.2 Entregables por especialista
- Product: backlog IDs, aceptación, alcance y decisiones pendientes.
- UX: mapa de navegación, tokens, wireframes de Today + Quick Capture + Learning + Workout, estados de error y validación de flujo.
- Architecture: ADRs, diagrama de componentes, límites, riesgos, estrategia de entorno y migraciones.
- Frontend: shell responsive, componentes y pantallas funcionales contra contratos reales, a11y y pruebas de interacción.
- Backend: servicios, repositorios, contratos, autorización, idempotencia, manejo de errores y pruebas.
- DBA/Data: Prisma/SQL, migraciones, constraints, índices, seed sintético y KPIs verificables.
- AI: adaptador opcional, prompts versionados, schemas, datasets evaluación, guardrails y cuotas.
- Security: threat model, pruebas de aislamiento, secrets, caché, privacidad, mitigaciones.
- QA: plan, casos, evidencia ejecución y bugs pendientes.
- DevOps: CI, instrucciones setup/deploy, configuración, backup/restore y smoke test, runbooks.

## 13. Validación de producto y decisiones pendientes

Usar personalmente durante cuatro semanas después del MVP, medir: tiempo mediano de registro, días de uso, tareas reprogramadas, tiempo planificado/real, registros faltantes, autonomía con evidencia, utilidad de la revisión y frustraciones. No premiar más horas, más registros ni aceptación ciega de IA. Refinar con feedback, no agregar funciones solo por acumular módulos.

Decisiones que el propietario debe confirmar antes de implementación asociada:
- Días y horas reales de trabajo, disponibilidad, descansos, desplazamientos; rutinas deportivas actuales y prioridades. Onboarding debe permitir editarlos.
- Cuenta de login y proveedor de correo/invitación, región de DB, dominio opcional.
- Diseño visual exacto y preferencia de idioma por pantalla; español por defecto, marca Personal OS.
- Presupuesto operativo y de IA, modelo/proveedor, datos que pueden salir de la app, permisos e integraciones.
- Nivel de retención, backup, exportación, alcance offline y notificaciones.
- Si en el futuro se comercializa, necesidad de nuevas garantías, planes, revisión de privacidad y soporte.

La decisión ganadora inicial es simplicidad: acceso PWA, Vercel, Supabase, monolito Next.js, datos privados y automatización gradual. Esta especificación NO equivale a aplicación desplegada, código implementado, presupuesto contratado ni integraciones autorizadas.

## 14. Referencias oficiales para validar la implementación

Consultar documentación actual antes de fijar versiones y ejecutar comandos. Referencias revisadas o puntos de partida:
- Next.js PWA: https://nextjs.org/docs/app/guides/progressive-web-apps
- Supabase SSR: https://supabase.com/docs/guides/auth/server-side
- Supabase SSR client: https://supabase.com/docs/guides/auth/server-side/creating-a-client
- Supabase pricing: https://supabase.com/pricing
- Vercel Hobby: https://vercel.com/docs/plans/hobby
- Prisma ORM docs: https://www.prisma.io/docs/orm
- MDN installable PWA: https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable
- OWASP ASVS: https://owasp.org/www-project-application-security-verification-standard/
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- Playwright: https://playwright.dev/docs/intro

## 15. Prompt de arranque para Claude Code

Después de copiar este archivo al repositorio:

> Lee íntegramente docs/PRODUCT_SPEC.md y las instrucciones del repositorio. Actúa como responsable técnico de Personal OS, incorporando las perspectivas de Product, UX, Frontend, Backend, Architecture, DBA, AI, Security, QA y DevOps. Inspecciona el estado real del proyecto e identifica qué existe, qué falta y qué contradice la especificación. No implementes todas las funcionalidades a la vez ni sobrescribas trabajo. Propón un plan por incrementos basado en P0, con ADRs, contratos y pruebas. Prioriza Foundation + Today + Learning y el primer vertical slice definido en la sección 12.1. Explica decisiones, riesgos, dependencias y qué configuraciones necesitan mi aprobación. Mantén el proyecto pedagógico: quiero entender el código y recuperar autonomía. No uses datos reales de la empresa ni claves inventadas. Espera mi aprobación del plan antes de empezar cambios amplios; cuando implementes, reporta con precisión qué se probó y qué queda pendiente.

## 16. Checklist antes de considerar listo el MVP

- [ ] Login privado y autorización por owner demostrada con dos usuarios.
- [ ] Today y Calendar muestran agenda local, turnos nocturnos, conflictos y excepciones.
- [ ] Rutinas y cambios futuros conservan histórico.
- [ ] Learning captura curso, horas, práctica, evaluación/autonomía sin confundir indicadores.
- [ ] Fitness registra sesiones, sets, cargas, deporte y snapshot históricos.
- [ ] Goals/Projects/Habits aportan contexto útil, no duplican actividades.
- [ ] Dashboard reconcilia intervalos, duración declarada, metas y plan vs realidad.
- [ ] PWA accesible desde dispositivos objetivo, sin caché privada insegura.
- [ ] Carga, vacíos, errores y offline recuperables; exportación y backups comprobados.
- [ ] CI, pruebas unitarias, integración y E2E críticas ejecutadas y documentadas.
- [ ] No secretos ni datos corporativos; ninguna feature de IA requiere enviar información sin consentimiento.
- [ ] IA permanece deshabilitada hasta completar P1 y validación de confirmaciones.
- [ ] Dueño conoce los límites del alojamiento, costos y operaciones.
- [ ] Primera revisión de uso personal planificada; iterar por evidencia.

**Fin del documento.**

# src/app — rutas (App Router)

Se poblará al inicializar Next.js. Rutas planificadas (spec §3.3, §4.1):

```
(auth)/login/
(app)/today  calendar  routines  habits  learning  fitness
      goals  projects  analytics  coach  settings
api/v1/      Route Handlers (BFF) → servicios de src/modules
manifest.ts  Manifest PWA
```

Server Components para lecturas autenticadas; Client Components solo donde haya interacción (timer, formularios, calendario, charts).

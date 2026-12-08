---
fecha: 2026-12-07
agente: Antigravity
tipo: recuerdo
tags: [routapp, arquitectura, mapa, leaflet, ux, sonarcloud, railway]
---

# RoutApp — Unificación en `UnifiedCaracasMap` (`/parada` y `/sistema`)

## Contexto
`/parada` (`MapCaracas.tsx`) y `/sistema` (`MapView` en `SistemaApp.jsx`) mantenían implementaciones de mapa separadas con sobrecarga visual inicial (líneas principales/consolidadas y POIs cargados por defecto) y discrepancias de capas.

## Decisión
- **Componente único:** `apps/routapp/src/shared/geo/UnifiedCaracasMap.tsx` (junto a `rutappGeo.ts` y `pois.ts`) parametrizado únicamente por `surface: 'kiosk' | 'mobility'` (sin `variant`/`mode`).
- **Base limpia bajo demanda:** por defecto solo se renderizan tiles OSM, polígonos sutiles (municipios/Ávila) y vías menores en zoom alto; las rutas base/consolidadas aparecen solo con toggle "Red", `selectedRouteCodes`, `consultedRoute` o `plan` activo, y las rutas aéreas (`metadata.mode || modo`) en `#8B5CF6` punteado.
- **UX táctil en `kiosk`:** 0 POIs por defecto y buscador flotante (`>=44px`) con toggles independientes (`aria-pressed`) para las 10 categorías de `POI_CATEGORIES`, manteniendo `BUG-04` (`sameOriginDest`), Bus/Walk, GPS live, Metro y alertas en `/parada`, más `zIndex: 40` en `TripPlannerPanel.jsx` para `/sistema`.
- **Resiliencia:** manejo explícito de rechazo (`.catch()`) en `ensureRutAppGeoLoaded()` para cumplir `typescript:S9383` en SonarCloud.

## Verificación y despliegue
- Commits `1d843f2` y `6748ecf` en `RoutApp-Integracion` (`main`).
- `tsc --noEmit` (0), `npm run build:app` OK, `npm run verify` (25/25 OK), validación visual en `/ucm-preview`, `/parada` y `/sistema` (escritorio, móvil `390x844` y tótem `540x960`), `sonar analyze secrets --stdin` (0 hallazgos).
- SonarCloud Quality Gate en `main`: `OK`; Railway `production`: `SUCCESS` (`rutapp-web` en `6748ecf`, `rutapp-gateway` en `1d843f2`).

*agente: Antigravity*

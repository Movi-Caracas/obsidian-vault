---
fecha: 2026-12-20
agente: DeepSeek Harness
tipo: recuerdo
proyecto: RoutApp-Integracion
tags: [proyecto, routapp, auditoria, seguridad, CRITICO, bloqueador, railway, supabase]
prioridad: critico
estado: bloqueado
commit_auditado: 6748ecf
---

# 🚨 Auditoría Seguridad + Producción — RoutApp-Integracion (2026-12-20)

> [!danger] CRÍTICO — BLOQUEADOR DE SEGURIDAD ACTIVO EN PRODUCCIÓN
> Las **cuentas demo con contraseñas hardcodeadas** siguen activas en Railway. `POST /api/auth/login` contra `https://rutapp-gateway-production.up.railway.app` con la cuenta demo de administrador devuelve **HTTP 200**, `rol: "admin"`, `activo: true` (sin exponer credenciales aquí; ver ubicación abajo).
> **Veredicto: BLOQUEADORES A CORREGIR** (no listo para despliegue).

---

## Resumen ejecutivo

- ✅ **Funcionalidad:** los bugs críticos de **Laura en Movilidad** (`BUG-11/17/24`), el **idioma real** (`BUG-20`), la **voz** (`BUG-02`) y el **GPS→`here`** (`BUG-16`) ya están **resueltos** en `main` (`6748ecf`).
- ✅ **Calidad:** `tsc --noEmit`, `npm run build:app` y `npm run verify` pasan (**25/25**); SonarCloud Quality Gate = **Passed**.
- 🔴 **Seguridad:** credenciales demo **activas en producción** (bloqueador crítico confirmado empíricamente).

---

## 🔴 Bloqueadores críticos (actúen primero)

### AUTH-01 — Cuentas demo con contraseñas hardcodeadas activas en producción
- **Ubicación:** `services/gateway/src/lib/auth.js:29-98` (contraseñas demo por defecto en `:44`, `:60-61`, `:77-78`, `:94-95`). También reproducidas en `scripts/verify_integration.mjs:103` y `:121`.
- **Evidencia (producción):** login demo `admin@rutapp.ve` → **200** con `rol:"admin"` y `activo:true`; igual `parada`, `conductor` y `pasajero` → 200. El `id` devuelto es UUID ⇒ las cuentas existen en **Supabase producción** (no solo en memoria).
- **Impacto:** con `rol:"admin"` se accede a `/api/geojson/upload` (`services/gateway/src/server.js:195`) y `/api/orchestrator` (`:303`) vía `requireAdminSession` (`:179-193`).
- **Acción:** en Supabase producción eliminar/desactivar `movi_users` con `correo IN ('admin@rutapp.ve','parada@rutapp.ve','pasajero@rutapp.ve','conductor@rutapp.ve')`; forzar `RUTAPP_DEMO_AUTH=false`; quitar las contraseñas demo del repo (o al menos de `scripts/`).

### AUTH-02 — Fallback silencioso a modo demo + sin validación al arranque
- **Ubicación:** `services/gateway/src/lib/auth.js:107-110` (`isDemoAuthEnabled()` devuelve true si no hay Supabase) y `services/gateway/src/server.js:39` (`loadLocalEnv()` sin validar `SUPABASE_URL`/`SUPABASE_SERVICE_ROLE_KEY`).
- **Acción:** en `server.js` hacer `exit(1)` si faltan `SUPABASE_URL`+`SUPABASE_SERVICE_ROLE_KEY` en producción y exigir `RUTAPP_DEMO_AUTH=false`.

---

## 🟠 Hallazgos medios

- **AUTH-03** — `services/gateway/src/parada/admin.js:101-109` (default `analista`/`analista1` en `:106`). Mitigado en prod (probe → 401), pero es fallback latente. **Acción:** eliminar el fallback hardcodeado.
- **AUTH-04** — `/api/telemetry/batch` **público sin auth** escribe en Supabase con service-role (`server.js:208` + `lib/supabase.js:8,21-22`). **Acción:** autenticar/limitar ese endpoint; no usar service-role para ingesta anónima.
- **AUTH-05** — Toda consulta usa `SUPABASE_SERVICE_ROLE_KEY` ⇒ RLS bypaseado en servidor (`lib/supabase.js:21-22`). **Acción:** `anon` para lecturas públicas.
- **AUTH-06** — Backdoor `/api/auth/dev` (`routes/auth.js:455-477`) emite sesión admin si `TOTEM_DEV_CODE` está seteado. **Acción:** confirmar que está vacío en Railway.
- **GEO-01** — Bug geometría `lib/consolidated-routes.js:110`: `{ lat: lat1, lng: lat1 }` debe ser `lng: lng1`. Afecta parada más cercana en el último vértice.

## 🟡 Hallazgos bajos

- **AUTH-07** — Rate-limiting en memoria (no distribuido): `routes/auth.js:151-167`, `parada/admin.js:145-156`.
- **AUTH-08** — `.gitignore:7-9` no cubre `.env.production`/`.env.staging`.
- **AUTH-09** — TTL de sesión 7 días sin rotación (`lib/auth.js:13`).
- **AUTH-10** — Frontend sin refresco periódico de sesión / sin interceptor 401 global (`apps/routapp/src/auth/AuthContext.tsx:74-99`).
- **AUTH-11** — `requireAdminSession` solo lee cookie, no Bearer (`server.js:181`).
- **MAP-01** — Input de búsqueda táctil en **36px** (< 44px): `apps/routapp/src/shared/geo/UnifiedCaracasMap.tsx:967` (los botones/toggles sí cumplen 44px en `:1041-1052`).

---

## Estado de bugs (BUG-01..33) — actualizado a `main`

| Bug | Estado | Evidencia |
|:--|:--|:--|
| BUG-11/17/24 Laura en Movilidad | ✅ Resuelto | `SistemaApp.jsx:1881-1892` (sin `&& data`), `:2816-2844` (query→consolidado/geocode), CSS en `sistema/index.tsx:10` |
| BUG-20 idioma real | ✅ Resuelto | `sistema/i18n.js:104` (`tSys`), 100+ claves × 7 idiomas |
| BUG-02 voz femenina | ✅ Resuelto | `SistemaApp.jsx:443-451` (`speakLauraText`) |
| BUG-16 GPS→`here` | ✅ Resuelto | `SistemaApp.jsx:2579` |
| BUG-19/32 Eventos→Contratiempos | ✅ Resuelto (Sistema) | `i18n.js` usa "Contratiempos" |
| BUG-10/23 perfil | ⚠️ Parcial | persiste a `localStorage` (`:485`,`:2053`) pero **no** en `/api/auth/me` |
| BUG-18 / BUG-27 | ⏳ No re-verificado | requiere navegador real (Playwright) |

## Regresiones `UnifiedCaracasMap` (verificadas)

- ✅ `surface: 'kiosk' | 'mobility'` — `UnifiedCaracasMap.tsx:14,109`.
- ✅ Áreas aéreas `#8B5CF6` + punteado — `:477-484` y `:745-748`.
- ⚠️ Buscador ≥44px **parcial** — input en 36px (`:967`).
- ✅ `ensureRutAppGeoLoaded().catch()` — `:184-190`.

## Verificación producción (Railway)

- `GW /health` 200 (0.79s) · `WEB /healthz` 200 (0.53s) · `WEB /health` 404 (esperado, el web solo expone `/healthz`).
- `/api/routes/consolidated/C230-CAB` (MetroCable `aerialway`), `/C212-CAT` (`light_rail`), `/C001` (bus): **200** con GeoJSON `LineString` válido (21/44/53 puntos).
- **Sin errores intermitentes** observados (8/8 ~0.5s).

## Calidad / build / SonarQube

- `git log -5`: `6748ecf` → `1d843f2` → `5c9f27e` → `daab517` → `d5a95b9`.
- `tsc --noEmit` ✅ · `npm run build:app` ✅ (2828 módulos, 11.35s) · `npm run verify` ✅ 25/25.
- SonarCloud (`Movi-Caracas_RoutApp-Integracion`): **Quality Gate Passed**. Totales: bugs 64 · vulnerabilidades 31 · code_smells 94 (acumulados).

---

## Próximos pasos (para el equipo)

1. 🔴 **AUTH-01** — limpiar cuentas demo en Supabase producción + `RUTAPP_DEMO_AUTH=false`.
2. 🔴 **AUTH-02** — validación de env al arranque (fail-fast).
3. 🟠 AUTH-04/05 — sacar service-role del endpoint público de ingesta.
4. 🟠 GEO-01 — corregir `lng: lat1` en `consolidated-routes.js:110`.
5. ⏳ Completar contraste geometría vs `routes_geojson` (requiere MCP `supabase`).
6. ⏳ SonarCloud: issues críticos en archivos recientes (requiere token).

## Pendientes / no verificable (con causa)

- Contraste `routes_geojson` de Supabase: el endpoint consolidado sirve archivo local (`rutas_consolidadas.json`), con **otro namespace** de códigos (C001..C233) vs Supabase (R1..R5/L1..L5/MB1..MB6). Requiere credenciales MCP `supabase`.
- SonarCloud "new_*" e issues por archivo: requieren token (el badge público solo da totales + Quality Gate).
- `TOTEM_DEV_CODE` en Railway: requiere acceso a variables de entorno.
- Working tree con cambios **sin commitear** sobre `main` (`App.tsx`, `AdOverlay.tsx`, `DestinationView.tsx`, `MapCaracas.tsx`, `ads.ts`, `server.js`, `package.json`, `eventos.jsonl`, `start-dsh.ps1`, `.dsh/*`).

> Nota: **cero secretos** — las contraseñas/keys NO se escribieron aquí; se referencian por `archivo:línea`.

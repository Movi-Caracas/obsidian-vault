---
fecha: 2026-12-24
agente: DeepSeek Harness
tipo: proyecto
proyecto: RoutApp-Integracion
tags: [proyecto, routapp, cronograma, plan, seguridad, IMPORTANTE]
prioridad: alta
rama: urban-giggle
remoto: alterna (RoutApp-Integracion-Alterna)
---

# Cronograma de trabajo paso a paso — RoutApp-Integracion

> [!warning] IMPORTANTE — Orden de ejecución obligatorio
> Ejecutar **en orden**. Los Pasos 1 y 2 son **bloqueadores críticos de seguridad en producción** y deben ir primero, antes de cualquier trabajo de funcionalidad.
> Fuentes: [[2026-12-20_routapp-auditoria-seguridad-critica]] · `docs/EVALUACION_PENDIENTES_2026-12-23.md` (repo).

---

## Paso 1 — 🔴 CRÍTICO: eliminar cuentas demo de producción

- **Objetivo:** desactivar/eliminar las cuentas demo (`admin@rutapp.ve`, `parada@rutapp.ve`, `pasajero@rutapp.ve`, `conductor@rutapp.ve`) que hoy inician sesión en Railway con contraseñas hardcodeadas.
- **Evidencia:** login demo `admin@rutapp.ve` → HTTP 200 con `rol: "admin"` (auditoría 2026-12-20).
- **Archivos implicados:** `services/gateway/src/lib/auth.js:29-98` (definición), Supabase `movi_users` (datos).
- **Acciones:**
  1. En Supabase producción: `DELETE`/`activo=false` de `movi_users` con esos `correo`.
  2. En Railway: forzar `RUTAPP_DEMO_AUTH=false`.
  3. Quitar contraseñas demo hardcodeadas de `lib/auth.js` y de `scripts/verify_integration.mjs:103,121`.
- **Criterio de aceptación:** `POST /api/auth/login` con la cuenta demo admin devuelve **401/404** (ya no 200).

## Paso 2 — 🔴 CRÍTICO: validación de entorno al arranque (fail-fast)

- **Objetivo:** evitar el fallback silencioso a modo demo si Supabase no está configurado.
- **Archivos implicados:** `services/gateway/src/lib/auth.js:107-110`, `services/gateway/src/server.js:39`.
- **Acciones:** en `server.js`, validar al arrancar que `SUPABASE_URL` y `SUPABASE_SERVICE_ROLE_KEY` existan (y `RUTAPP_DEMO_AUTH=false`) en producción; `process.exit(1)` con mensaje claro si faltan.
- **Criterio:** levantar el gateway sin esas variables en modo producción falla con error explícito (no arranca en demo).

## Paso 3 — 🟠 service-role fuera de endpoints públicos

- **Objetivo:** no usar `SUPABASE_SERVICE_ROLE_KEY` en ingestas anónimas.
- **Archivos:** `services/gateway/src/lib/supabase.js:8,21-22`, `services/gateway/src/server.js:208` (`/api/telemetry/batch`).
- **Acciones:** usar clave `anon` para lecturas/ingestas públicas; autenticar o rate-limitar `/api/telemetry/batch`.
- **Criterio:** endpoint público no ejecuta consultas con service-role.

## Paso 4 — 🟠 corregir bug de geometría (GEO-01)

- **Objetivo:** corregir `lng` incorrecto en el cálculo de parada más cercana.
- **Archivo:** `services/gateway/src/lib/consolidated-routes.js:110` → `{ lat: lat1, lng: lat1 }` debe ser `{ lat: lat1, lng: lng1 }`.
- **Criterio:** `getBestStopForRoute` devuelve coordenadas correctas en el último vértice de cada segmento.

## Paso 5 — persistir perfil en backend (BUG-10/23)

- **Objetivo:** sincronizar perfil con el backend (no solo `localStorage`).
- **Archivos:** `apps/routapp/src/modules/sistema/SistemaApp.jsx:485,2053,2502`, `services/gateway/src/routes/auth.js`.
- **Acciones:** crear/reutilizar endpoint `PATCH /api/auth/me`; `localStorage` pasa a ser caché offline.
- **Criterio:** cambios de `ProfileTab` persisten tras logout/login.

## Paso 6 — completar i18n en `/sistema` (BUG-20 residual)

- **Objetivo:** traducir cadenas españolas directas restantes (toasts, estados vacíos, formularios).
- **Archivos:** `apps/routapp/src/modules/sistema/i18n.js`, `SistemaApp.jsx`.
- **Criterio:** cambiar `lang` traduce toda la UI visible (no quedan literales ES duros).

## Paso 7 — unificar voz/TTS

- **Objetivo:** toda narración usa `speakLauraText` (no `speechSynthesis` directo).
- **Archivos:** `SistemaApp.jsx:443-451`, `apps/routapp/src/shared/laura/lauraClient.ts`.
- **Criterio:** voz femenina + idioma correcto + cancelación al cambiar idioma en `/sistema`.

## Paso 8 — QA visual en navegador (Playwright)

- **Objetivo:** validar `/parada` y `/sistema` en navegador real.
- **Acciones:** Playwright sobre `/`, `/login`, `/parada`, `/sistema`; verificar `AdOverlay` + videos `1.mp4..5.mp4`, cero errores de consola, cero 4xx/5xx inesperadas.
- **Criterio:** evidencia de consola limpia y render correcto.

## Paso 9 — verificación final de release

- **Acciones:** `npm run build:app`, `npm run verify` (25/25), escaneo de secretos, SonarCloud Quality Gate `OK`, Railway ambos servicios `SUCCESS`.
- **Criterio:** checklist de AGENTS.md completo en verde.

---

## Regla de cierre por paso

Cada paso se considera cerrado solo con: código + evidencia de ejecución + prueba específica + sin variables indefinidas + build/verify verde + sin secretos nuevos (ver `docs/EVALUACION_PENDIENTES_2026-12-23.md` "Criterio de cierre recomendado").

> Nota: **cero secretos** — se referencian ubicaciones (`archivo:línea`), nunca valores.

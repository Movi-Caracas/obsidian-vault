---
fecha: 2026-12-06
agente: Antigravity
tipo: proyecto
proyecto: RoutApp-Integracion
tags: [proyecto, routapp, movilidad, railway, supabase]
---

# RoutApp-Integracion

**Repositorio:** `C:\Users\USUARIO\Documents\GitHub\RoutApp-Integracion`  
**Instrucciones:** `AGENTS.md` (enlazado a esta bóveda) y `.agents/skills/obsidian-rutinas/SKILL.md`.

## Resumen
Monorepo de integración (`apps/routapp/` Vite + React, `services/gateway/` Express, `packages/shared/`) para módulos Parada / Tótem y Sistema / Movilidad (`/sistema`), con Supabase y despliegue en Railway (`lucid-ambition`).

> [!danger] 🔴 CRÍTICO — Bloqueador de seguridad activo en producción (2026-12-20)
> Las cuentas demo con contraseñas hardcodeadas **siguen activas en Railway** (`admin@rutapp.ve` inicia sesión con `rol: admin`). **No desplegar / corregir antes de continuar.**
> Detalle completo, `archivo:línea` y plan de acción: [[2026-12-20_routapp-auditoria-seguridad-critica]].

> [!todo] ✅ Cronograma de trabajo paso a paso subido (2026-12-24)
> El plan de ejecución ordenado (Pasos 1–9, con bloqueadores críticos primero) está en: [[RoutApp-Integracion-Cronograma-Trabajo]].

## Estado y pendientes conocidos
- [x] (2026-12-07) Unificar mapa en `UnifiedCaracasMap` para `/parada` y `/sistema`, pasar SonarCloud Quality Gate (`OK` en `6748ecf`) y desplegar en Railway.
- [x] (2026-12-20) Bugs Laura en Movilidad (`BUG-11/17/24`), idioma real (`BUG-20`), voz (`BUG-02`) y GPS→`here` (`BUG-16`) **resueltos** en `main`.
- [x] (2026-12-20) `tsc --noEmit`, `build`, `verify` (25/25) y SonarCloud Quality Gate **Passed**.
- [x] (2026-12-20) `/api/routes/consolidated/:code` verificado en producción (200, GeoJSON válido).
- [ ] 🔴 **AUTH-01**: eliminar cuentas demo de Supabase producción + `RUTAPP_DEMO_AUTH=false`.
- [ ] 🔴 **AUTH-02**: validación de variables de entorno al arranque (fail-fast).
- [ ] Contraste geometría vs Supabase `routes_geojson` (requiere MCP `supabase`).

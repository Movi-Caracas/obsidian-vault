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

## Estado y pendientes conocidos (2026-12-07)
- [x] Unificar mapa en `UnifiedCaracasMap` para `/parada` y `/sistema`, pasar SonarCloud Quality Gate (`OK` en `6748ecf`) y desplegar en Railway (`rutapp-web` `6748ecf` y `rutapp-gateway` `1d843f2` en `SUCCESS`).
- [ ] Verificar `/api/routes/consolidated/:code` en producción.
- [ ] Revisar `docs/AUDITORIA_BUGS_ESTADO_REAL.md` antes de nuevos fixes.

---
fecha: 2026-12-06
agente: Antigravity
tipo: proyecto
proyecto: RutApp
tags: [proyecto, rutapp, totem, pi-innova]
---

# RutApp

**Repositorio:** [PIINNOVA/RutApp](https://github.com/PIINNOVA/RutApp)
**Ruta local:** `C:\Users\usuario\Documents\GitHub\RutApp`
**Instrucciones:** `README.md` del repositorio y `protocolo.md` de esta bóveda. No hay `AGENTS.md` en la raíz del checkout actual.

## Resumen
Monorepo `rutapp` con las interfaces `apps/sistema` y `apps/totem`, paquetes compartidos, gateway y configuración de Supabase. Los scripts de raíz disponibles incluyen `dev:totem`, `build:totem` y `lint:totem`.

## Recuperación en el equipo actual (2026-12-19)
- Repositorio privado `PIINNOVA/RutApp`, rama `master`; checkout superficial/selectivo y limpio.
- Incluye `apps/sistema`, `apps/totem` (excepto videos publicitarios), `packages`, `services`, `docs` y `supabase`. Se excluyeron `copias` (311 MB), assets históricos y videos (58 MB) para limitar la descarga; pueden incorporarse después si hacen falta.
- `npm ci` completado y `npm run build:totem` verificado correctamente.
- El paquete de desarrollo `lightswind` expone `lightswind-ui-mcp` (`npx lightswind mcp`), pero no se encontró configuración MCP de workspace y no lo activé. No guardar API keys ni otros secretos en la bóveda.
- El vault está en `C:\Users\usuario\Documents\obsidian-vault-1`; Obsidian Desktop no está instalado en este equipo.

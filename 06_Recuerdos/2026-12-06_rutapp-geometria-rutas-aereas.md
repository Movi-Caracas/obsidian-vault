---
fecha: 2026-12-06
agente: DeepSeek Harness
tipo: recuerdo
tags: [routapp, geojson, osm, mapa]
---

# RoutApp — geometría real de rutas aéreas (OSM)

**Contexto:** el mapa de `/sistema` solo tenía trazados de 2-5 puntos para teleférico, MetroCable y Cabletrén.

**Decisión:** usar Overpass/OSM como fuente de geometría y dibujar las rutas `aerialway`/`light_rail` siempre visibles con color violeta #8B5CF6.

**Alcance:** 10 rutas actualizadas en `services/gateway/data/maps/rutas_consolidadas.json` y en Supabase `routes_geojson` (C212/C213 CAT, C230-C235 CAB, C274/C275 TEL). Rollback en `%TEMP%\routapp_geom_rollback_20261206.sql`.

**Commit:** `5c9f27e` en `RoutApp-Integracion` (main).

*agente: DeepSeek Harness*

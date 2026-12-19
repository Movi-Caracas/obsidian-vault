---
tipo: protocolo
version: 1.0
ultima_actualizacion: 2026-12-19
orquestador: Antigravity
agentes:
  - Antigravity
  - DeepSeek Harness
  - Little LLM
  - Hermes
---

# Protocolo de Memoria Compartida (Fuente Única de Verdad)

**Ruta oficial de la bóveda:** `C:\Users\usuario\Documents\obsidian-vault-1`

> **Regla #0 — Lee la bóveda antes de empezar:**
> Todo agente (`Antigravity`, `DeepSeek Harness`, `Little LLM`, `Hermes`) debe consultar `protocolo.md`, revisar `06_Recuerdos/` relevantes y leer los **últimos 3 días** en `05_Diario/` antes de ejecutar una tarea nueva o tomar decisiones de arquitectura.

---

## 1. Agentes del Ecosistema

| Agente | Rol principal | Dónde vive su configuración |
| :--- | :--- | :--- |
| **Antigravity** | Orquestador central, arquitectura y ejecución compleja | `C:\Users\USUARIO\.gemini\GEMINI.md` y skill `obsidian-shared-memory` |
| **DeepSeek Harness** | Desarrollo, edición de repositorios y automatización local (`@deepseek-ai/dsh`) | `C:\Users\USUARIO\.dsh\AGENTS.md` y `AGENTS.md` de workspaces |
| **Little LLM** | Tareas ligeras, resúmenes rápidos y proxy local (LiteLLM) | `07_Agentes/little-llm/system-prompt-y-config.md` |
| **Hermes** | Agente autónomo con skill nativa de Obsidian (Nous Research) | `07_Agentes/hermes/config-obsidian-skill.md` |

---

## 2. Estructura de la Bóveda (PARA + Extensiones)

| Carpeta | Propósito | Qué guardar aquí |
| :--- | :--- | :--- |
| `00_Bandeja_de_Entrada/` | Captura rápida | Ideas sin clasificar, tareas entrantes o notas temporales (procesar hacia PARA). |
| `01_Proyectos/` | Esfuerzos activos con meta y fecha | Un archivo o subcarpeta por proyecto activo (ej. `RoutApp-Integracion.md`). |
| `02_Areas/` | Responsabilidades continuas | Mantenimiento, infraestructura, finanzas, salud, estándares técnicos. |
| `03_Recursos/` | Referencias e intereses | Guías, snippets, documentación reutilizable. |
| `04_Archivo/` | Elementos finalizados o inactivos | Proyectos cerrados y notas históricas ya comprimidas. |
| `05_Diario/` | Bitácora diaria y resúmenes | Notas `YYYY-MM-DD.md` y `Resumenes_Semanales/YYYY-WXX.md`. |
| `06_Recuerdos/` | Memoria de largo plazo | Decisiones arquitectónicas, logros e hitos duraderos (`YYYY-MM-DD_tema.md`). |
| `07_Agentes/` | Operaciones del ecosistema | Configs por agente, plantillas y logs técnicos breves en `07_Agentes/logs/`. |

---

## 3. Reglas de Escritura (Cero Redundancia)

1. **No vuelques chats completos:** guardar transcripciones enteras ralentiza la búsqueda y consume tokens innecesariamente. Guarda únicamente **resúmenes concisos, decisiones y resultados verificados**.
2. **Una sola fuente de verdad:** antes de crear una nota nueva, busca si ya existe una nota sobre el tema y actualízala en su sección correspondiente.
3. **Frontmatter mínimo obligatorio** al crear notas nuevas:
   ```yaml
   ---
   fecha: YYYY-MM-DD
   agente: Antigravity | DeepSeek Harness | Little LLM | Hermes
   tipo: diario | recuerdo | proyecto | log | recurso
   tags: [tema]
   ---
   ```
4. **Cero secretos:** nunca escribas API keys, contraseñas, tokens, `.env` ni cadenas de conexión con credenciales en la bóveda.
5. **Control de cambios con Git:** la bóveda está versionada con Git. Haz commits pequeños y claros tras cambios relevantes para poder revisar historial y resolver conflictos entre agentes.

---

## 4. Rutinas de Memoria Compartida

### A. Revisión Previa a Tareas (Obligatoria)
Antes de iniciar trabajo sustancial:
1. Lee `05_Diario/` de los **últimos 3 días** disponibles.
2. Revisa `01_Proyectos/<proyecto>.md` (si aplica) y `06_Recuerdos/` vinculados.
3. Evita repetir errores ya documentados o contradecir decisiones vigentes.

### B. Resumen de la Mañana
Al iniciar la jornada (idealmente ejecutado por `Hermes`, `Little LLM` o `Antigravity`):
- Revisa los diarios recientes en `05_Diario/`.
- Extrae exactamente **5 puntos clave** para el día (prioridades, bloqueos, decisiones pendientes) usando `07_Agentes/plantillas/resumen-manana.md`.

### C. Diario de Noche (Fin de Jornada)
Al cerrar una sesión o jornada, el agente activo añade su bloque en `05_Diario/YYYY-MM-DD.md` (sin sobrescribir entradas de otros agentes) usando `07_Agentes/plantillas/diario-de-noche.md` con 4 secciones:
- **Trabajo realizado**
- **Aprendizajes**
- **Decisiones** (si son duraderas, enlazar o copiar resumen en `06_Recuerdos/`)
- **Pendientes**

### D. Compresión Semanal
Cada fin de semana (o cada 7 días):
- Un agente consolida los 7 diarios de `05_Diario/` en `05_Diario/Resumenes_Semanales/YYYY-WXX.md` usando `07_Agentes/plantillas/compresion-semanal.md`.
- Promueve decisiones duraderas a `06_Recuerdos/` y mueve diarios antiguos procesados a `04_Archivo/` si la bóveda crece demasiado.

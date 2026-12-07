# Hermes (Nous Research) — Conectado a la Bóveda de Obsidian

## Archivos configurados en este equipo (`HERMES_HOME`)
En tu instalación de **Hermes Agent Canary** (`v0.23.6`), `HERMES_HOME` vive en `C:\Users\USUARIO\AppData\Local\hermes`:

1. **Variable de entorno de la skill oficial `obsidian`:**
   - Archivo: `C:\Users\USUARIO\AppData\Local\hermes\.env`
   - Valor configurado: `OBSIDIAN_VAULT_PATH=C:/Users/USUARIO/Documents/ObsidianVault`
2. **Identidad y regla de arranque (`SOUL.md`):**
   - Archivo: `C:\Users\USUARIO\AppData\Local\hermes\SOUL.md`
   - Añadida la directiva *"Read the vault before starting"* apuntando a `protocolo.md`, `06_Recuerdos/` y los últimos 3 días de `05_Diario/`, firmando como `agente: Hermes`.
3. **Skills disponibles en Hermes:**
   - Skill oficial: `C:\Users\USUARIO\AppData\Local\hermes\skills\note-taking\obsidian\SKILL.md`
   - Skill de rutinas compartidas: `C:\Users\USUARIO\AppData\Local\hermes\skills\note-taking\obsidian-shared-memory\SKILL.md`
4. **Proveedor LiteLLM local (`http://127.0.0.1:4000/v1`):**
   - Archivo: `C:\Users\USUARIO\AppData\Local\hermes\config.yaml`
   - Modelo por defecto: `gemini-flash-lite` (`provider: custom`, `api_key: "${LITELLM_MASTER_KEY}"`) — actualizado desde `gemini-flash` porque `gemini/gemini-2.5-flash` devolvió 404 en Google AI.
   - Aliases disponibles con `/model`: `little-flash`, `little-lite`, `little-pro`, `little-deepseek`, `little-r1`, `little-llama`, `little-codestral`.

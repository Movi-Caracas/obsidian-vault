# Hermes (Nous Research) — Configuración de referencia

> Esta es la configuración de la PC anterior; Hermes no está instalado en el equipo actual.

## Configuración anotada de la PC anterior (`HERMES_HOME`)
En tu instalación de **Hermes Agent Canary** (`v0.23.6`), `HERMES_HOME` vive en `C:\Users\USUARIO\AppData\Local\hermes`:

1. **Variable de entorno de la skill oficial `obsidian`:**
   - Archivo: `C:\Users\USUARIO\AppData\Local\hermes\.env`
   - Valor previsto en este equipo: `OBSIDIAN_VAULT_PATH=C:/Users/usuario/Documents/obsidian-vault-1`
2. **Identidad y regla de arranque (`SOUL.md`):**
   - Archivo: `C:\Users\USUARIO\AppData\Local\hermes\SOUL.md`
   - Añadida la directiva *"Read the vault before starting"* apuntando a `protocolo.md`, `06_Recuerdos/` y los últimos 3 días de `05_Diario/`, firmando como `agente: Hermes`.
3. **Skills disponibles en Hermes:**
   - Skill oficial: `C:\Users\USUARIO\AppData\Local\hermes\skills\note-taking\obsidian\SKILL.md`
   - Skill de rutinas compartidas: `C:\Users\USUARIO\AppData\Local\hermes\skills\note-taking\obsidian-shared-memory\SKILL.md`
4. **Proveedor de modelos en `C:\Users\USUARIO\AppData\Local\hermes\config.yaml`:**
   - **Principal (programación ardua):** `provider: deepseek`, `default: deepseek-v4-pro` (API nativa de DeepSeek con soporte V4 `thinking` y `deepseek-flash` como fallback/auxiliar).
   - **Aliases `/model`:** `pro-code` (`deepseek/deepseek-v4-pro`), `fast-code` (`deepseek/deepseek-flash`), `little-lite` (`gemini-flash-lite` vía LiteLLM `http://127.0.0.1:4000/v1`), además de los aliases `little-*` del proxy LiteLLM.

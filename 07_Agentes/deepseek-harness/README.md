# DeepSeek Harness (`@deepseek-ai/dsh`) — Memoria Compartida

## Archivos configurados en este equipo
1. `C:\Users\USUARIO\.dsh\AGENTS.md` (regla base de DeepSeek Harness).
2. `C:\Users\USUARIO\Documents\deepseek-harness\default-workspace\AGENTS.md` (workspace por defecto registrado en `.dsh\storages\workspace.json`).
3. `C:\Users\USUARIO\.claude\CLAUDE.md` (compatibilidad con CLI/harness basado en `CLAUDE.md`).

## Cómo vincular un repositorio específico (ej. `RoutApp-Integracion`)
Si quieres que DeepSeek Harness o Antigravity lean la bóveda automáticamente al abrir un proyecto de `C:\Users\USUARIO\Documents\GitHub\<repo>`, añade estas líneas al `AGENTS.md` de ese repositorio:

```markdown
## Memoria Compartida (Obsidian)
- **Lee la bóveda antes de empezar:** consulta `C:\Users\USUARIO\Documents\ObsidianVault\protocolo.md`, `06_Recuerdos/` relevantes y los últimos 3 días de `05_Diario/`.
- Al finalizar una sesión relevante, añade un resumen conciso en `05_Diario/YYYY-MM-DD.md` identificado como `DeepSeek Harness` (o el agente activo) y evita volcar chats completos.
```

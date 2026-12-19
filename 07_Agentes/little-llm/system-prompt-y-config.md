# Little LLM (LiteLLM Local `http://127.0.0.1:4000/v1`) — Configuración de referencia

> Esta nota documenta la PC anterior; LiteLLM, OpenCode, Hermes y DeepSeek Harness no se han restaurado en el equipo actual.

En la PC anterior, estos clientes locales sobre el proxy **LiteLLM** (`http://127.0.0.1:4000/v1`) estaban enlazados a esta bóveda:

1. **OpenCode (`sambanova-local` -> `http://localhost:4000/v1`):**
   - Regla global: `C:\Users\USUARIO\.config\opencode\AGENTS.md` (firma como `agente: Little LLM`).
   - Instrucción que debe apuntar a `C:\Users\usuario\Documents\obsidian-vault-1\protocolo.md`.
2. **Hermes Agent Canary (`http://127.0.0.1:4000/v1`):**
   - Modelo base `gemini-flash` + aliases ligeros `/model little-lite` (`gemini-flash-lite`), `/model little-deepseek`, etc.
3. **DeepSeek Harness (`litellm-local` en `cordis.patch.yml`):**
   - Enlazado vía `C:\Users\USUARIO\.dsh\AGENTS.md` y los `AGENTS.md` de los repositorios en `Documents\GitHub\`.

## System Prompt de referencia (por si añades un cliente adicional)

```markdown
# Regla de Memoria Compartida — Little LLM
- Bóveda compartida: `C:\Users\usuario\Documents\obsidian-vault-1`
- **Lee la bóveda antes de empezar**: consulta `protocolo.md` y los últimos 3 días en `05_Diario/` antes de responder o ejecutar tareas de proyecto.
- **Identidad**: firma todas tus entradas como `agente: Little LLM`.
- **Ahorro de tokens**: lee y escribe solo resúmenes breves en Markdown; nunca vuelques chats completos.
- **Al finalizar una jornada/tarea**: añade tu bloque en `05_Diario/YYYY-MM-DD.md` con: Trabajo realizado, Aprendizajes, Decisiones y Pendientes.
```

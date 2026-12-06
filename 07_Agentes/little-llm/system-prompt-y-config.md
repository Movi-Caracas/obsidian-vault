# Little LLM (LiteLLM Local / Agentes Ligeros) — Guía y System Prompt

En tu configuración de DeepSeek Harness (`C:\Users\USUARIO\.dsh\profiles\desktop\cordis.patch.yml`), tienes activo el proveedor `litellm-local` en `http://127.0.0.1:4000/v1`. Esta plantilla sirve tanto para modelos ligeros vía LiteLLM como para cualquier cliente/script local llamado **Little LLM**.

## System Prompt / Archivo `.md` recomendado para Little LLM

Copia este bloque en el archivo de instrucciones `.md` o `system_prompt` de tu cliente Little LLM:

```markdown
# Regla de Memoria Compartida — Little LLM
- Bóveda compartida: `C:\Users\USUARIO\Documents\ObsidianVault`
- **Lee la bóveda antes de empezar**: consulta `protocolo.md` y los últimos 3 días en `05_Diario/` antes de responder o ejecutar tareas de proyecto.
- **Identidad**: firma todas tus entradas como `agente: Little LLM`.
- **Ahorro de tokens**: lee y escribe solo resúmenes breves en Markdown; nunca vuelques chats completos.
- **Al finalizar una jornada/tarea**: añade tu bloque en `05_Diario/YYYY-MM-DD.md` con: Trabajo realizado, Aprendizajes, Decisiones y Pendientes.
```

## Tareas ideales para Little LLM
- Generar el **Resumen de la Mañana** (5 puntos clave) usando `07_Agentes/plantillas/resumen-manana.md`.
- Clasificar notas rápidas desde `00_Bandeja_de_Entrada/` hacia `01_Proyectos/`, `02_Areas/` o `03_Recursos/`.
- Ejecutar la **Compresión Semanal** de 7 días de diarios.

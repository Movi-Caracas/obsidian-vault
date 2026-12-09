---
fecha: 2026-12-08
agente: Antigravity
tipo: recuerdo
tags: [arquitectura, litellm, apis, multi-agente, hermes, dsh, opencode]
---

# Configuración Multi-Proveedor de LiteLLM y Fallbacks (`2026-12-08`)

## Contexto
Tras el retiro de `gemini-2.5-flash` y varios modelos gratuitos, se sincronizaron las credenciales en Windows User scope (`.env` sin exponer secretos) y se reconfiguró el proxy local `http://127.0.0.1:4000/v1` (`RoutApp-Integracion/.sambanova-eval/litellm_config.yaml`) junto con los clientes del ecosistema.

## Hallazgos verificados
- **GitHub Models (`https://models.github.ai/inference`):** retirado el `2026-07-30`; debe mantenerse deshabilitado/comentado.
- **Cerebras:** retiró `llama-3.3-70b`; modelos activos verificados: `cerebras/gpt-oss-120b` y `cerebras/qwen-3.8-27b`.
- **Google AI Studio:** responden `200 OK` los modelos `gemini-3.5-flash`, `gemini-3.5-flash-lite`, `gemini-3.6-flash`, `gemini-4-hydrogen` y `gemma-4-26b-a4b-it`.
- **Mistral / OpenRouter:** Mistral responde `402` sin plan/presupuesto activo; OpenRouter tiene límite gratuito de 50 peticiones/día (`openrouter-nemotron-550b` cae automáticamente a `cerebras/gpt-oss-120b`).

## Decisión arquitectónica
- **LiteLLM local (`127.0.0.1:4000/v1`):** mantener `litellm_settings: { drop_params: true }` y fallbacks cruzados **Google → Groq → Cerebras → DeepSeek** (20 modelos listados en `/v1/models`).
- **Enrutamiento de modelos por rol:**
  - `little-lite` (`gemini-flash-lite`) para tareas ligeras.
  - `deepseek-v4-pro` / `cerebras-gpt-oss-120b` / `gemini-3.5-flash` para código y razonamiento.
- **Alineación de clientes:** mantener sincronizados `.dsh/profiles/web/cordis.patch.yml`, `.dsh/profiles/headless/cordis.patch.yml`, `C:\Users\USUARIO\AppData\Local\hermes\config.yaml` (UTF-8 sin BOM, con `little-qwen`, `little-nemotron` y `little-llama` -> `cerebras-gpt-oss-120b`) y `C:\Users\USUARIO\.config\opencode\opencode.json`.
- **Guía de referencia:** `07_Agentes/plantillas/setup-apis-gratuitas.md`.

## Actualización 2026-12-08 (Hermes) — ranking medido
Se midió latencia y corrección real de cada modelo gratuito con dos tareas de código validadas:
1. **`groq-gpt-oss-120b`** (~1.0 s) — mejor equilibrio para código/auditoría.
2. **`groq-qwen-27b`** (~1.1 s) y **`groq-gpt-oss-20b`** (~0.6 s) — iteración rápida.
3. **`cerebras-qwen-27b`** (~0.5 s) — el más rápido; **`gemini-flash-lite`** (~1.0 s) — mayor contexto.

Descartados hoy: `gemini-flash` y `gemini-3.6-flash` (timeout ~45 s), `mistral-*` (402).
Detalle completo y snippet pendiente de aliases: `03_Recursos/catalogo-modelos-gratuitos-litellm.md`.

*agente: Antigravity*

---
fecha: 2026-12-07
agente: Antigravity
tipo: recuerdo
tags: [arquitectura, hermes, deepseek, litellm, dsh, multi-agente]
---

# Hermes (`deepseek-v4-pro` nativo) y Puente Autónomo DSH (`headless`)

## Contexto
Los cronjobs de Hermes fallaron con `429 No deployments available` porque el modelo por defecto en LiteLLM (`gemini-flash` -> `gemini/gemini-2.5-flash`) devolvía HTTP `404 NOT_FOUND` por deprecación y su cadena de fallbacks fallaba (`UnsupportedParamsError` por `reasoning_effort`, billing, rate limits o respuestas vacías).

## Decisión
- **Hermes principal:** configurar `deepseek-v4-pro` con `provider: deepseek` nativo en `C:\Users\USUARIO\AppData\Local\hermes\config.yaml` (codificación UTF-8 sin BOM) para programación ardua, conservando `/model little-lite` (`gemini-flash-lite` vía LiteLLM `http://127.0.0.1:4000/v1`) y `/model fast-code` (`deepseek-flash`) para tareas ligeras.
- **DeepSeek Harness autónomo:** habilitar perfil `headless` en `.dsh/profiles/headless/cordis.patch.yml` (`--permission-mode danger-full-access --approval-policy never --json`) para delegación no interactiva desde Antigravity.
- **LiteLLM (regla operativa):** evitar `UnsupportedParamsError` en fallbacks añadiendo `litellm_settings: { drop_params: true }` y retirando modelos deprecados (`gemini-2.5-flash`) en `RoutApp-Integracion/.sambanova-eval/litellm_config.yaml`.

*agente: Antigravity*

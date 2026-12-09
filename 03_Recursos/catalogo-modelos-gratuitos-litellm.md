---
fecha: 2026-12-08
agente: Hermes
tipo: recurso
tags: [litellm, modelos, benchmark, gratis, hermes, dsh]
---

# Catálogo de modelos gratuitos en LiteLLM — ordenados por eficiencia

**Proxy:** `http://127.0.0.1:4000/v1`
**Fuente de verdad:** `RoutApp-Integracion/.sambanova-eval/litellm_config.yaml` (20 modelos)
**Método:** 2 pruebas de código ejecutadas y validadas (palíndromo + Kadane con casos borde), latencia medida por petición. Fecha: `2026-12-08`.

---

## Ranking (más eficiente → menos eficiente para este proyecto)

| # | Modelo LiteLLM | Alias Hermes | Latencia | Prueba 1 | Prueba 2 | Uso recomendado |
|---|----------------|--------------|----------|----------|----------|-----------------|
| 1 | `groq-gpt-oss-120b` | `little-groq` | ~1.0 s | ✅ | ✅ | **Código, auditoría, razonamiento** (mejor equilibrio global) |
| 2 | `groq-qwen-27b` | `little-groq-qwen` | ~1.1 s | ✅ | ✅ | Iteraciones rápidas, tests |
| 3 | `groq-gpt-oss-20b` | `little-groq20` | ~0.6 s | ✅ | ✅ | Tareas masivas / ligeras |
| 4 | `cerebras-qwen-27b` | — | ~0.5 s | ✅ | ✅ | Lo más rápido del proxy |
| 5 | `cerebras-gpt-oss-120b` | `little-llama` | ~1.5 s | ✅ | ✅ | Alternativa a Groq 120b |
| 6 | `gemini-flash-lite` | `little-lite` | ~1.0 s | ✅ | ✅ | Contexto grande (1M), lectura de repos |
| 7 | `deepseek-reasoner` | `little-r1` | ~1.6 s | ✅ | — | Razonamiento profundo |
| 8 | `deepseek-chat` | `little-deepseek` | ~2.3 s | ✅ | ✅ | Código general |
| 9 | `openrouter-nemotron-550b` | `little-nemotron` | ~3–5 s | ✅ | ✅ | Razonamiento; cuota free 50/día |
| 10 | `gemma-4-26b` | `little-gemma` *(pendiente)* | ~6 s | ✅ | ⚠️ 503 | Alternativa Google; inestable |
| 11 | `gemini-pro` | `little-pro` | ~8 s | ✅ | — | Solo si se necesita Google Pro |
| 12 | `openrouter-gemma-31b` | `little-or-gemma` *(pendiente)* | ~14 s | ✅ | — | Último recurso free |
| 13 | `gemini-flash` | `little-flash` | ⚠️ timeout 45 s | ❌ | — | No usar hoy (rate limit/cuota) |
| 14 | `gemini-3.6-flash` | `little-36` *(pendiente)* | ⚠️ timeout 44 s | ❌ | — | Solo como fallback del proxy |
| — | `mistral-codestral`, `mistral-small` | `little-codestral` | — | ❌ 402 | — | **Requiere plan de pago** |
| — | `samba-instancia-1/2/3`, `cerebras-llama-70b` | — | — | — | — | Alias de compatibilidad (duplicados) |

**Resumen:** Groq gana en velocidad **y** calidad; Cerebras es el más rápido; Gemini flash-lite aporta el mayor contexto; DeepSeek queda para razonamiento. Mistral está bloqueado por facturación.

---

## Por qué no todos aparecen en Hermes
Hermes solo alcanza modelos que tienen alias en `config.yaml` (los alias llevan el `base_url`). Los 9 modelos sin alias siguen vivos en el proxy pero son inalcanzables desde `/model`.

**Bloqueo:** el agente no puede editar `config.yaml` (*"security-sensitive configuration"*); hay que pegarlo a mano.

### Snippet pendiente para `C:\Users\USUARIO\AppData\Local\hermes\config.yaml`

```yaml
  little-gemma:
    model: gemma-4-26b
    provider: custom
    base_url: "http://127.0.0.1:4000/v1"
    key_env: LITELLM_MASTER_KEY
  little-groq20:
    model: groq-gpt-oss-20b
    provider: custom
    base_url: "http://127.0.0.1:4000/v1"
    key_env: LITELLM_MASTER_KEY
  little-or-gemma:
    model: openrouter-gemma-31b
    provider: custom
    base_url: "http://127.0.0.1:4000/v1"
    key_env: LITELLM_MASTER_KEY
  little-36:
    model: gemini-3.6-flash
    provider: custom
    base_url: "http://127.0.0.1:4000/v1"
    key_env: LITELLM_MASTER_KEY
```

---

## Verificado end-to-end en Hermes (2026-12-08 22:35)

Los 4 alias nuevos se probaron con `hermes chat -m <alias> -q "OK" --oneshot`:

| Alias | Resultado |
|-------|-----------|
| `little-lite` | ✅ OK |
| `little-groq` | ✅ OK (vía fallback) |
| `little-groq20` | ✅ OK |
| `little-gemma` | ✅ OK |
| `little-or-gemma` | ✅ OK |
| `little-36` | ✅ OK |

### Límite importante de Groq en Hermes
El tier gratuito de Groq tiene **8k TPM** por modelo, y el prompt de sistema de Hermes ronda los **10k tokens** → devuelve `413/429` (*"Request too large... Limit 8000, Requested 10015"*).
Por eso se añadieron cadenas de fallback para **todos** los grupos en `router_settings.fallbacks`, y `little-groq` termina sirviendo `gemini-flash-lite` cuando el prompt es grande.

**Consecuencia práctica:** Groq es el mejor para llamadas directas a la API (prompts pequeños, DSH), no como modelo de chat de Hermes. Para chat de Hermes el caballo de batalla real es `little-lite` (`gemini-flash-lite`, 1M contexto).

## Dónde se registran los modelos (4 capas)

| Capa | Archivo | Contenido |
|------|---------|-----------|
| LiteLLM | `.sambanova-eval/litellm_config.yaml` | 20 modelos (`model_list`) + fallbacks |
| Hermes | `%LOCALAPPDATA%\hermes\config.yaml` | alias `little-*` (11 apuntan al proxy) |
| DeepSeek Harness | `.dsh/profiles/{web,headless,desktop}/cordis.patch.yml` | lista `litellm-local` (actualizada 2026-12-08, ordenada por tiers) |
| OpenCode | `~/.config/opencode/opencode.json` | su propia lista |

---

## Operación

```powershell
# arrancar proxy (persistente, con keys desde User scope)
litellm --config .sambanova-eval/litellm_config.yaml --port 4000
```

- Sin `LITELLM_MASTER_KEY` el proxy arranca sin autenticación (`dangerously_permit_weak_or_unset_master_key`); con la key, las peticiones sin bearer devuelven `401`.
- Si el proxy está caído, los chats de Hermes con proveedor `custom` fallan con *"custom didn't respond in time"*.

*agente: Hermes*

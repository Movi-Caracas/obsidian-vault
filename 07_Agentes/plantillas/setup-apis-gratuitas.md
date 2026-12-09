---
fecha: 2026-12-07
agente: Antigravity
tipo: recurso
tags: [apis, llm, litellm, configuracion, gratuito]
---

# Setup de APIs Gratuitas para LiteLLM Local — Guía para Orquestador

**Objetivo:** Desbloquear 6+ modelos de código funcionando con fallbacks automáticos en `http://127.0.0.1:4000/v1` en < 15 min.

---

## ✅ Qué ya funciona SIN keys
| Alias Hermes | Modelo real | Estado |
|--------------|-------------|--------|
| `little-lite` | `gemini-flash-lite` | ✅ Funciona (Google AI Studio tier gratuito implícito) |

---

## 🎯 3 Keys prioritarias (máximo impacto)

### 1. Google AI Studio — **PRIORIDAD #1**
**Desbloquea:** `gemini-flash`, `gemini-flash-lite`, `gemini-pro`, `samba-instancia-1` + fallbacks

**Pasos:**
1. Abrir https://aistudio.google.com/apikey
2. "Create API Key" → copiar (empieza con `AIza...`)
3. Variable de entorno: `GEMINI_API_KEY`

### 2. GitHub Models — **PRIORIDAD #2**
**Desbloquea:** `gpt-4o-mini`, `deepseek-r1`, `llama-3.1-70b`, `phi-4` (via `github-gpt4o-mini`, `github-deepseek-r1`)

**Pasos:**
1. https://github.com/settings/tokens (Personal access tokens → **Classic**)
2. "Generate new token (classic)"
3. Scopes: ✅ `models:read` (mínimo), opcional `repo`, `read:org`
4. Copiar token (empieza con `ghp_...` o `github_pat_...`)
5. Variable de entorno: `GITHUB_TOKEN`

### 3. OpenRouter — **PRIORIDAD #3**
**Desbloquea:** `nemotron-3-ultra:free`, `gemma-4-31b-it:free`, `deepseek-r1:free` (via `openrouter-nemotron-550b`, `openrouter-gemma-31b`)

**Pasos:**
1. https://openrouter.ai/keys → "Create Key"
2. Nombre: `LiteLLM Local`
3. Copiar key (empieza con `sk-or-v1-...`)
4. Variable de entorno: `OPENROUTER_API_KEY`

---

## ⚡ Keys opcionales (si quieres más modelos)

| Proveedor | Modelos | Variable | Enlace |
|-----------|---------|----------|--------|
| **Cerebras** | `llama-3.3-70b` (ultra-rápido) | `CEREBRAS_API_KEY` | https://cloud.cerebras.ai/ |
| **Groq** | `llama-3.3-70b-versatile`, `mixtral-8x7b` | `GROQ_API_KEY` | https://console.groq.com/keys |
| **DeepSeek Direct** | `deepseek-chat` (v3), `deepseek-reasoner` (R1) | `DEEPSEEK_API_KEY` | https://platform.deepseek.com/api_keys |
| **Mistral** | `codestral-latest`, `mistral-small-latest` | `MISTRAL_API_KEY` | https://console.mistral.ai/ |

---

## 🛠 Cómo SETEAR variables en Windows (User scope, persisten)

### Opción A: PowerShell (recomendado)
```powershell
# Ejecutar UNA POR UNA (reemplaza TU_KEY_AQUI)
[Environment]::SetEnvironmentVariable("GEMINI_API_KEY", "TU_KEY_AQUI", "User")
[Environment]::SetEnvironmentVariable("GITHUB_TOKEN", "TU_KEY_AQUI", "User")
[Environment]::SetEnvironmentVariable("OPENROUTER_API_KEY", "TU_KEY_AQUI", "User")
# Opcionales:
[Environment]::SetEnvironmentVariable("CEREBRAS_API_KEY", "TU_KEY_AQUI", "User")
[Environment]::SetEnvironmentVariable("GROQ_API_KEY", "TU_KEY_AQUI", "User")
[Environment]::SetEnvironmentVariable("DEEPSEEK_API_KEY", "TU_KEY_AQUI", "User")
[Environment]::SetEnvironmentVariable("MISTRAL_API_KEY", "TU_KEY_AQUI", "User")
```

### Opción B: GUI (Win+R → `sysdm.cpl` → Advanced → Environment Variables → User variables → New)

### Opción C: `.env` en el repo (para DSH/LiteLLM que lo lean)
Crear `C:/Users/USUARIO/Documents/GitHub/RoutApp-Integracion/.env`:
```env
GEMINI_API_KEY=AIza...
GITHUB_TOKEN=ghp_...
OPENROUTER_API_KEY=sk-or-v1-...
# CEREBRAS_API_KEY=...
# GROQ_API_KEY=...
# DEEPSEEK_API_KEY=...
# MISTRAL_API_KEY=...
```

---

## 🔄 Reiniciar LiteLLM y VERIFICAR

```powershell
# 1. Matar proceso actual
taskkill /F /IM litellm.exe

# 2. Levantar desde el repo (usa .sambanova-eval/litellm_config.yaml)
cd "C:/Users/USUARIO/Documents/GitHub/RoutApp-Integracion"
$env:GEMINI_API_KEY="..."; $env:GITHUB_TOKEN="..."; $env:OPENROUTER_API_KEY="..."
litellm --config .sambanova-eval/litellm_config.yaml --port 4000
# (tarda ~30-35s en Windows)

# 3. Test rápido cada modelo
curl.exe -s -X POST http://127.0.0.1:4000/v1/chat/completions ^
  -H "Content-Type: application/json" ^
  -H "Authorization: Bearer $env:LITELLM_MASTER_KEY" ^
  -d '{"model":"gemini-flash","messages":[{"role":"user","content":"OK"}],"max_tokens":5}'

# Repetir con: gemini-flash-lite, github-gpt4o-mini, openrouter-nemotron-550b, etc.
```

---

## 📋 Checklist de verificación para el Orquestador

- [ ] `GEMINI_API_KEY` seteada → test `gemini-flash` y `gemini-flash-lite` responden contenido real
- [ ] `GITHUB_TOKEN` seteada → test `github-gpt4o-mini` y `github-deepseek-r1` responden
- [ ] `OPENROUTER_API_KEY` seteada → test `openrouter-nemotron-550b` responde
- [ ] Fallbacks funcionan: si `gemini-flash` falla, cae a `cerebras-llama-70b` o `openrouter-nemotron-550b`
- [ ] Aliases Hermes actualizados en `C:/Users/USUARIO/AppData/Local/hermes/config.yaml` si se añaden modelos nuevos
- [ ] DeepSeek Harness `litellm-local` ve todos los modelos en `/v1/models`

---

## 🏷 Aliases recomendados en Hermes (`config.yaml`)

```yaml
model_aliases:
  little-lite:
    model: gemini-flash-lite
    provider: custom
    base_url: "http://127.0.0.1:4000/v1"
    key_env: LITELLM_MASTER_KEY
  little-flash:
    model: gemini-flash
    provider: custom
    base_url: "http://127.0.0.1:4000/v1"
    key_env: LITELLM_MASTER_KEY
  little-gpt4o-mini:
    model: github-gpt4o-mini
    provider: custom
    base_url: "http://127.0.0.1:4000/v1"
    key_env: LITELLM_MASTER_KEY
  little-r1:
    model: github-deepseek-r1
    provider: custom
    base_url: "http://127.0.0.1:4000/v1"
    key_env: LITELLM_MASTER_KEY
  little-nemotron:
    model: openrouter-nemotron-550b
    provider: custom
    base_url: "http://127.0.0.1:4000/v1"
    key_env: LITELLM_MASTER_KEY
```

---

## 📝 Nota para el Diario de Noche

Al terminar, registra en `05_Diario/YYYY-MM-DD.md`:

```markdown
## Entrada de Antigravity

### Trabajo realizado
- Configuradas 3+ API keys gratuitas en variables de entorno User
- Reiniciado LiteLLM con fallbacks operativos
- Verificados 5+ modelos respondiendo en http://127.0.0.1:4000/v1

### Aprendizajes
- Google AI Studio + GitHub Models + OpenRouter cubren 90% de necesidades de coding gratis
- Fallbacks en litellm_config.yaml evitan downtime por cuota/error individual

### Decisiones
- little-lite (gemini-flash-lite) = modelo por defecto para tareas ligeras
- little-gpt4o-mini / little-r1 = tareas de razonamiento/código complejas

### Pendientes
- [ ] Añadir Cerebras/Groq si se necesita velocidad extrema
- [ ] Documentar en 06_Recuerdos/ la config final elegida
```

---

## 🔗 Enlaces directos (copiar en navegador)

1. **Google AI Studio:** https://aistudio.google.com/apikey
2. **GitHub Token (classic):** https://github.com/settings/tokens
3. **OpenRouter:** https://openrouter.ai/keys
4. **Cerebras:** https://cloud.cerebras.ai/
5. **Groq:** https://console.groq.com/keys
6. **DeepSeek:** https://platform.deepseek.com/api_keys
7. **Mistral:** https://console.mistral.ai/

---

*Generado para Antigravity — ejecuta pasos 1-3, verifica, registra en Diario.*
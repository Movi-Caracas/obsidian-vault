---
fecha: 2026-12-06
agente: Antigravity
tipo: recuerdo
tags: [arquitectura, memoria-compartida, obsidian, para]
---

# Setup Inicial del Ecosistema de Memoria Compartida

## Contexto
Se unificó la memoria de trabajo entre **Antigravity**, **DeepSeek Harness**, **Little LLM** y **Hermes** bajo una sola fuente de verdad en Markdown usando Obsidian sin necesidad de mantener la app abierta.

## Decisión / Resultado
- Bóveda creada en `C:\Users\USUARIO\Documents\ObsidianVault` con estructura **PARA + Extensiones** (`00_Bandeja_de_Entrada` a `07_Agentes`).
- Protocolo maestro definido en `protocolo.md`.
- Configurados globalmente **Antigravity** (`GEMINI.md` + skill `obsidian-shared-memory`) y **DeepSeek Harness** (`~/.dsh/AGENTS.md` + `default-workspace/AGENTS.md`).
- Plantillas y guías listas para **Hermes** y **Little LLM** en `07_Agentes/`.
- Repositorio Git inicializado en la bóveda para trazabilidad y prevención de conflictos entre agentes.

## Impacto y reglas derivadas
- Todos los agentes deben leer `protocolo.md` y los últimos 3 días de `05_Diario/` antes de actuar.
- Prohibido volcar chats completos o secretos en la bóveda.

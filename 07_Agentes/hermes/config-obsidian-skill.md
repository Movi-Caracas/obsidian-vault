# Hermes (Nous Research) — Conexión a la Bóveda de Obsidian

## 1. Instalación base
Descarga e instala Hermes desde su repositorio oficial en GitHub (Nous Research: `NousResearch/hermes-agent`) siguiendo su README para terminal o escritorio.

## 2. Activación de la Skill de Obsidian
Activa la skill de Obsidian dentro de Hermes y apunta su ruta de bóveda exactamente a:

```text
C:\Users\USUARIO\Documents\ObsidianVault
```

Ejemplo de configuración de entorno o archivo de perfil (ajusta al formato de config de tu versión de Hermes):

```yaml
skills:
  obsidian:
    enabled: true
    vault_path: "C:\\Users\\USUARIO\\Documents\\ObsidianVault"
```

## 3. Instrucción de Sistema para Hermes (`.md` / `SOUL.md` / `AGENTS.md`)
Añade este bloque al archivo de instrucciones de Hermes:

```markdown
## Memoria Compartida (Obsidian)
- Lee la bóveda antes de empezar: `C:\Users\USUARIO\Documents\ObsidianVault\protocolo.md`, `06_Recuerdos/` relevantes y los últimos 3 días de `05_Diario/`.
- Identifícate siempre como `Hermes` en el frontmatter o encabezado de tus notas.
- No vuelques conversaciones completas: guarda únicamente resúmenes concisos en `05_Diario/YYYY-MM-DD.md` (Trabajo realizado, Aprendizajes, Decisiones, Pendientes).
```

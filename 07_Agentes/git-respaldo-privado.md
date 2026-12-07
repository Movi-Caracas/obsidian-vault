# Respaldo Privado en GitHub para ObsidianVault

La bóveda en `C:\Users\USUARIO\Documents\ObsidianVault` ya está versionada localmente con Git (`master`) y tiene `.gitignore` configurado para excluir secretos y estado local de Obsidian.

## Cómo crear el repo privado y enlazar `origin` en 2 pasos

1. **Inicia sesión en GitHub CLI** (solo la primera vez, abre tu navegador para autorizar tu cuenta `Movi-Caracas`):
   ```powershell
   gh auth login --web --git-protocol https
   ```
2. **Crea el repositorio privado y sube la rama `master` como `origin`:**
   ```powershell
   cd C:\Users\USUARIO\Documents\ObsidianVault
   gh repo create obsidian-vault --private --source . --remote origin --push
   ```

A partir de ese momento, cualquier agente (o tú manualmente) podrá sincronizar la bóveda con `git push`.

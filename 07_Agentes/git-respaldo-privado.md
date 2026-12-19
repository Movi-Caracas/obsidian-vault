# Respaldo Privado en GitHub para Obsidian

La bóveda en `C:\Users\usuario\Documents\obsidian-vault-1` está versionada con Git (`master`) y enlazada al repositorio privado `Movi-Caracas/obsidian-vault`. El `.gitignore` excluye secretos y estado local de Obsidian.

## Sincronizar la bóveda en este equipo

1. Comprueba que GitHub CLI siga autorizado:
   ```powershell
   gh auth status
   ```
2. Actualiza la rama local:
   ```powershell
   cd C:\Users\usuario\Documents\obsidian-vault-1
   git pull --ff-only origin master
   git status -sb
   ```

Antes de publicar notas, revisa `git status` y añade solo los archivos Markdown que quieras sincronizar. Nunca subas API keys, `.env`, contraseñas ni tokens.

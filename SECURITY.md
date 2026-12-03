# Política de seguridad

Si detectas una vulnerabilidad o fuga accidental de credenciales en alguno de los repositorios de **Gymbox-HuggingFace**, por favor comunícalo de forma privada a:

- **Correo:** `gymbox.desarrollo@gmail.com`

## Buenas prácticas en esta organización
- Nunca subir tokens (`hf_...`, `ghp_...`, claves de OpenRouter u otras APIs) al historial de Git.
- Usar archivos `.env` locales (ignorados en `.gitignore`) y *GitHub Actions Secrets* (`HF_TOKEN`) para automatizaciones.

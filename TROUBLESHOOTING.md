# Historial de problemas y soluciones

La siguiente tabla contiene incidentes ocurridos durante la construcción real del proyecto.

| Problema real | Causa | Solución aplicada | Prevención |
|---|---|---|---|
| GitHub Actions construía Jenkins además de app/db | El workflow limitado inicialmente levantaba todo Compose | Se cambió el flujo para construir y levantar únicamente `app db` | Probar el alcance del workflow y revisar el archivo YAML |
| Jenkins no encontraba el cliente Docker | El paquete `docker.io` no instalaba explícitamente `docker-cli` | Se agregó `docker-cli` y `git` al Dockerfile Jenkins | Fijar y verificar explícitamente todas las herramientas del agente |
| Docker Compose perdió la contraseña después de cambiar `.env` | PostgreSQL conserva las credenciales en `db_data` | Ejecutar `docker compose down -v` antes de levantar nuevamente | Documentar que cambiar `.env` exige recrear el volumen |
| PowerShell interpretaba `curl` como alias de `Invoke-WebRequest` | Incompatibilidad de parámetros y comillas JSON | Usar `Invoke-RestMethod` o `curl.exe --data-binary "@payload.json"` | Mantener scripts CI en Bash y usar comandos explícitos |
| La primera consola Jenkins era demasiado alta para el PDF | Captura de página completa superaba el espacio vertical | Se recapturó solo el tramo final con `Finished: SUCCESS` | Capturar regiones pequeñas y verificar las dimensiones antes de compilar |
| El diagrama TikZ desbordaba el ancho del texto | Elementos y etiquetas excedían `\textwidth` | Se envolvió el diagrama con `\resizebox{\textwidth}{!}{...}` | Validar warnings de TeX y ajustar figuras antes de cerrar la entrega |
| Tectonic devolvió código 1 aunque generó el PDF | Warnings de maquetación considerados como fallo por el ejecutable | Compilar con el script y validar el archivo PDF además del código | Verificar texto, páginas y absence de placeholders |
| GitHub Actions falló al construir con un tag de imagen inexistente | Dockerfile contenía `python:3.12-slim-tag-inexistente` | Se restauró `python:3.12-slim` y se publicó el commit correcto | Mantener imágenes base fijas y probadas; registrar build fallido y corrección |
| CircleCI falló inmediatamente al preparar el contenedor Flask | `docker compose create` no admite la opción `--no-deps` | Se retiró la opción y se separó la creación del inicio del contenedor | Consultar `docker compose <subcomando> --help` al cambiar de comandos Compose |

## Evidencia
Las imágenes reales están en `docs/figuras/` y `docs/figuras/entrega2/`.

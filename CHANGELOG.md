# Historial de cambios

Todos los cambios relevantes se documentan en este archivo.
Este proyecto sigue [Versionado Semántico](https://semver.org/spec/v2.0.0.html).

## [3.1.2] - 2026-12-02
### Agregado
- El endpoint `/` de la API informa su versión (`version`); el cambio a 3.1.2 se usó
  en la sustentación para disparar Jenkins, CircleCI y GitHub Actions.
- Enlace del video de sustentación en el informe final.

## [3.1.0] - 2026-11-30
### Agregado
- GitHub Actions publica la imagen de la API en GitHub Container Registry
  (`ghcr.io/savitaradso/proyecto-ci-app`) después de pasar las pruebas.
- `docker-compose.ci.yml` para que Jenkins pruebe en un proyecto Compose aislado.
- Comparación con tiempos medidos y costos reales de Jenkins, CircleCI y GitHub Actions.

### Corregido
- CircleCI: `exec -T` y `psql -P pager=off` evitan que el paginador bloquee el job;
  se agrega `no_output_timeout: 3m`.
- CircleCI ya no pasa `--no-deps` a `docker compose create`.
- Jenkins instala Docker Compose v2 desde el repositorio oficial de Docker.
- Jenkins prueba la API dentro de la red de Compose en lugar de `localhost`.

### Cambiado
- `pollSCM` se declara en el `Jenkinsfile`.
- Informe final reescrito con evidencia propia de los tres pipelines en verde.

## [3.0.0] - 2026-11-30
### Agregado
- Configuración consolidada de Jenkins, GitHub Actions y CircleCI.
- Prueba completa app-postgres con resolución DNS `db`, POST, GET y consulta psql.
- Documento final, historial de problemas y evidencias verificadas disponibles.
- Limpieza automática de contenedores y volúmenes con `down -v`.

### Mejorado
- Jenkins ahora construye y prueba los contenedores, no solo la imagen Flask.
- GitHub Actions incluye ejecución manual, construcción de app/db y pruebas de integración.
- Se agrega el flujo equivalente de CircleCI en una máquina Docker; no se verificó un build exitoso en este corte.

## [2.0.0] - 2026-11-24
### Agregado
- Jenkins como tercer servicio de Docker Compose.
- Imagen Jenkins con Docker CLI y Git.
- `Jenkinsfile` con Checkout, Build y Test.
- Poll SCM y pipeline SCM para disparo automático.
- Informe PDF de la Entrega 2.

### Seguridad
- Puertos de Jenkins limitados a `127.0.0.1`.
- Contraseñas fuera del repositorio y de las capturas.

## [1.0.0] - 2026-11-10
### Agregado
- API Flask y PostgreSQL en contenedores separados.
- Red propia de Docker Compose y volumen persistente.
- Comunicación por el nombre de servicio `db`.
- GitHub Actions para construir y probar app y base de datos.
- `.env.example` y exclusión de `.env`.
- Informe PDF de la Entrega 1.

[3.1.2]: https://github.com/SavitarADSO/-nfasis-Profesional-I-Integraci-n-Continua-/releases/tag/v3.1.2
[3.1.0]: https://github.com/SavitarADSO/-nfasis-Profesional-I-Integraci-n-Continua-/releases/tag/v3.1.0
[3.0.0]: https://github.com/SavitarADSO/-nfasis-Profesional-I-Integraci-n-Continua-/releases/tag/v3.0.0
[2.0.0]: https://github.com/SavitarADSO/-nfasis-Profesional-I-Integraci-n-Continua-/releases/tag/v2.0.0
[1.0.0]: https://github.com/SavitarADSO/-nfasis-Profesional-I-Integraci-n-Continua-/releases/tag/v1.0.0

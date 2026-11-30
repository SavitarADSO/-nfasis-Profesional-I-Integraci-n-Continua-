# Responsabilidades y opiniones

## Integrante

**Miguel Angel Aguilar Luna** (GitHub: `SavitarADSO`)

Responsable de todas las partes del proyecto; la autoría se verifica en el historial
de commits y en las etiquetas:

- Entrega 1 (`v1.0.0`): contenedores Flask y PostgreSQL, red y volúmenes, GitHub Actions inicial.
- Entrega 2 (`v2.0.0`): Jenkins en Docker Compose, `Jenkinsfile` y Poll SCM.
- Entrega 3 (`v3.0.0`, `v3.1.0`): CircleCI, GitHub Actions con publicación en GHCR,
  correcciones de los pipelines, comparación de herramientas, documentación y evidencias.

## Opiniones sobre las herramientas

- **Docker y Compose:** hacen el entorno reproducible; los mismos comandos funcionan en
  el equipo y en los tres servicios de CI. Hay que cuidar los nombres de proyecto y los
  volúmenes, porque `down -v` borra datos sin pedir confirmación.
- **Jenkins:** da control total y corre dentro de la red propia, pero exige mantener la
  imagen, los plugins y las credenciales. Sin una URL pública depende del sondeo, que
  agrega hasta cinco minutos de espera.
- **CircleCI:** muestra cada paso con su salida, lo que permitió encontrar el paginador de
  `psql` que bloqueaba el job. Sus créditos son finitos, así que conviene configurar
  límites de tiempo.
- **GitHub Actions:** es la más integrada con el repositorio; con un solo YAML construye,
  prueba y publica la imagen sin costo para un repositorio público. Es la recomendada
  para este proyecto.

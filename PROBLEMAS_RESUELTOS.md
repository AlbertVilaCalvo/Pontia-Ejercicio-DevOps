# Problemas resueltos y decisiones técnicas

Resumen de las principales incidencias y mejoras aplicadas respecto al ejemplo base de clase.

## Problemas encontrados y soluciones

- **Base de datos para la API en Azure:** la aplicación necesita una conexión a PostgreSQL para crear las tablas al arrancar. Como el equipo carecía de acceso administrativo a Azure, optamos por una base de datos externa. **Solución:** creamos una base de datos gratuita en **[Neon](https://neon.com/)** y guardamos los datos de conexión en los cuatro secretos `POSTGRES_*` de GitHub. La API se conecta por el puerto `5432`.
- **`401 Unauthorized` en Docker Hub (`build-pipeline.yml`):** el token inicial no tenía permisos de push. **Solución:** se regeneró `DOCKERHUB_TOKEN` con permisos de lectura y escritura.
- **`AADSTS700016` en `azure/login`:** Azure no encontró la aplicación en el directorio indicado. **Solución:** volvimos a configurar los secretos `AZURE_*` y el inicio de sesión funcionó.
- **Permiso `listSecrets/action` denegado en Azure ([PR #4](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/4)):** `az containerapp registry set` fallaba por falta de permisos. **Solución:** se hizo público el repo de Docker Hub (`joseppi314/pontia-ejercicio-devops`) y se comentó ese paso.
- **Puerto de ingress incorrecto en Azure ([PR #5](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/5)):** la app escuchaba en `8080` y Azure apuntaba a `80`. **Solución:** se añadió `az containerapp ingress update --target-port 8080` antes del despliegue.
- **Dependencia `requests` no instalada ([PR #1](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/1)):** faltaba `requests` para los tests. **Solución:** se añadió `requests` al grupo `dev` (`uv add --dev requests`).
- **Hadolint [DL3066](https://github.com/hadolint/hadolint/wiki/DL3066) info: Non-numeric user-id may not be resolvable by host system ([PR #1](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/1)):** Hadolint pedía UID numérico. **Solución:** se cambió `USER nonroot` por `USER 999`.

## Mejoras añadidas en CI/CD

- **Tags separados y cola segura (`build-pipeline.yml`):** primero se publica la imagen con `github.sha` y en otro paso se actualiza `:latest` solo si el commit sigue siendo el `HEAD` de `main` (`git ls-remote`). Se usa `concurrency` con `cancel-in-progress: false` y `queue: max` para no interrumpir pushes ni perder builds intermedios.
- **`shell: bash` (`pipefail`):** asegura que un fallo en `git ls-remote` haga fallar el workflow en lugar de pasar en silencio.
- **`timeout-minutes: 10`:** evita que un job colgado consuma el máximo por defecto de 6 horas.
- **Actions fijadas por SHA:** todas las actions externas apuntan a un commit SHA con la versión en comentario para mantener consistencia y seguridad.
- **Comprobaciones de CI (`integration-pipeline.yml`):** Ruff comprueba el formato y analiza el código Python. Hadolint revisa el `Dockerfile`. También se ejecutan pruebas de integración con PostgreSQL `18.7-alpine3.24` y se comprueba que la imagen de Docker se pueda construir.
- **Dependencias entre jobs:** mediante `needs`, el job `tests` espera a que pasen las dos comprobaciones de Ruff. El job `validate-build-docker-image` espera además a que pase Hadolint. Ambos jobs pueden ejecutarse en paralelo.
- **Cancelación de ejecuciones anteriores:** `cancel-in-progress: true` cancela la ejecución en curso cuando se inicia otra para la misma pull request, para ahorrar minutos de ejecución en GitHub Actions.
- **Protección de `main` y trabajo en equipo:** desarrollo en ramas con Pull Requests revisadas en equipo y GitHub Ruleset exigiendo los **5 checks de CI**, historial lineal y resolución de hilos antes de mergear.
- **Mínimo privilegio:** `permissions: contents: read` en los workflows y ejecución de la aplicación en el contenedor como usuario sin privilegios de administrador (`USER 999`).
- **Dependencias de producción:** `uv sync --no-dev --locked` en el `Dockerfile` excluye las dependencias de desarrollo y hace que la construcción de la imagen falle si `uv.lock` está desactualizado.

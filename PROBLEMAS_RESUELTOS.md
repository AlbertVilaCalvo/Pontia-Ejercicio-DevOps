# Problemas resueltos y decisiones técnicas

Resumen de las principales incidencias y mejoras aplicadas respecto al ejemplo base de clase.

## Problemas encontrados y soluciones

- **PostgreSQL en Azure sin acceso de administrador:** el Service Principal no permite crear volúmenes persistentes (`AzureFile`) y `database.py` usa el puerto `5432`. **Solución:** se desplegó una base de datos gratuita en **Neon Postgres** (IPv4, puerto `5432`) y se cargaron sus credenciales en los 4 secrets `POSTGRES_*` de GitHub.
- **`401 Unauthorized` en Docker Hub (`build-pipeline.yml`):** el token inicial no tenía permisos de push. **Solución:** se regeneró `DOCKERHUB_TOKEN` con lectura/escritura.
- **`AADSTS700016` en `azure/login`:** error de credenciales/tenant. **Solución:** se corrigieron los secrets `AZURE_*`.
- **Permiso `listSecrets/action` denegado en Azure (PR #4):** `az containerapp registry set` fallaba por falta de permisos. **Solución:** se hizo público el repo de Docker Hub (`joseppi314/pontia-ejercicio-devops`) y se comentó ese paso.
- **Puerto de ingress incorrecto en Azure (PR #5):** la app escuchaba en `8080` y Azure apuntaba a `80`. **Solución:** se añadió `az containerapp ingress update --target-port 8080` antes del despliegue.
- **Dependencia `requests` y usuario no-root (PR #1):** faltaba `requests` para los tests y Hadolint pedía UID numérico. **Solución:** se añadió `requests` al grupo `dev` y se cambió `USER nonroot` por `USER 999`.

## Mejoras añadidas en CI/CD

- **Tags separados y cola segura (`build-pipeline.yml`):** primero se publica la imagen con `github.sha` y en otro paso se actualiza `:latest` solo si el commit sigue siendo la punta de `main` (`git ls-remote`). Se usa `concurrency` con `cancel-in-progress: false` y `queue: max` para no interrumpir pushes ni perder builds intermedios.
- **`shell: bash` (`pipefail`):** asegura que un fallo en `git ls-remote` haga fallar el workflow en lugar de pasar en silencio.
- **`timeout-minutes: 10`:** evita que un job colgado consuma el máximo por defecto de 6 horas.
- **Actions fijadas por SHA:** todas las actions externas apuntan a un commit SHA con la versión en comentario para mantener consistencia y seguridad.
- **Lints, dependencias y validación de build (`integration-pipeline.yml`):** Ruff (formato + lint), Hadolint (`Dockerfile`), tests con PostgreSQL `18.7-alpine3.24` y `validate-build-docker-image`, encadenados con `needs` y con `cancel-in-progress: true`.
- **Protección de `main` y trabajo en equipo:** desarrollo en ramas con Pull Requests revisadas en equipo y GitHub Ruleset exigiendo los **5 checks de CI**, historial lineal y resolución de hilos antes de mergear.
- **Mínimo privilegio:** `permissions: contents: read` en los workflows y `uv sync --no-dev --locked` en el `Dockerfile`.

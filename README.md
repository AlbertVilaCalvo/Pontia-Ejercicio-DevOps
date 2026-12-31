# Ejercicio DevOps

Actividad final del módulo 4 — Máster en IA, Cloud Computing & DevOps de Pontia.

## Integrantes

- **Albert Vila Calvo** (`AlbertVilaCalvo`): Desarrollo de la API FastAPI con PostgreSQL (el código es del ejercicio del módulo Contenedores y Virtualización), logging, `Dockerfile` y `docker-compose.yaml`, protección de `main` (GitHub Ruleset), [PR #1](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/1) (`integration-pipeline.yml`), [PR #4](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/4) (comentar job `Configure Docker Hub registry`), [PR #5](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/5) (cambio puerto ingress a `8080`), creación de la base de datos PostgreSQL externa en [Neon](https://neon.com/) y revisión de [PR #2](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/2) y [PR #3](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/3).
- **Josep Pi Serra** (`joseppi`): [PR #3](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/3) (`deployment-pipeline.yml` hacia Azure Container Apps), configuración de variables y secrets en GitHub, configuración del repositorio y token en Docker Hub, y revisión de [PR #1](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/1) y [PR #2](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/2).
- **Najib Bahij** (`RafaelEnGranada`): [PR #2](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/2) (`build-pipeline.yml` para construir y publicar la imagen en Docker Hub).

## Descripción del proyecto

API REST de gestión de notas construida con **FastAPI**, **SQLModel** y **PostgreSQL** (`18.7-alpine3.24`), gestionada con **uv** y formateada/validada con **Ruff**.

### Endpoints

- `GET /notes`: Devuelve hasta 20 notas. Para obtener solo las vencidas, usa `GET /notes?expired=true`.
- `GET /notes/{id}`: Obtiene una nota por su identificador.
- `POST /notes`: Crea una nota con título, contenido y, opcionalmente, una fecha límite.
- `POST /notes/{id}/complete`: Marca la nota como completada y devuelve la nota actualizada.
- `PATCH /notes/{id}`: Actualiza el título, el contenido, el estado de finalización o la fecha límite de una nota.
- `DELETE /notes/{id}`: Elimina una nota por su identificador.

### Estructura de directorios

```text
Pontia-Ejercicio-DevOps/
├── .github/
│   └── workflows/
│       ├── integration-pipeline.yml   # CI: formato, análisis estático, Hadolint, tests y verificación de la construcción de la imagen
│       ├── build-pipeline.yml         # CD (construcción): crea y publica la imagen en Docker Hub al actualizar main
│       └── deployment-pipeline.yml    # CD (despliegue): despliegue manual en Azure Container Apps
├── backend/
│   ├── api/
│   │   ├── repositories/
│   │   │   └── notes.py               # Capa de acceso a datos con SQLModel/Session
│   │   ├── routes/
│   │   │   └── notes.py               # Endpoints REST y manejo de errores HTTP
│   │   ├── services/
│   │   │   └── notes.py               # Lógica de negocio y logging de operaciones
│   │   ├── database.py                # Conexión a PostgreSQL y creación de tablas
│   │   ├── main.py                    # App FastAPI, configuración de logging y startup
│   │   ├── models.py                  # Modelo Note y métodos de dominio
│   │   └── schemas.py                 # Esquemas de validación (NoteCreate, NoteUpdate)
│   ├── .dockerignore                  # Excluye .venv, cachés, tests y README de la imagen
│   ├── Dockerfile                     # Imagen de producción (python:3.14-slim-trixie, usuario no-root)
│   ├── pyproject.toml                 # Dependencias, entrypoint FastAPI y reglas Ruff
│   ├── README.md                      # Documentación original de la API (módulo 2)
│   ├── test_notes_api.py              # Tests de integración HTTP contra la API
│   └── uv.lock                        # Lockfile reproducible de dependencias
├── .env.example                       # Plantilla de variables de entorno de PostgreSQL
├── .gitignore                         # Archivos ignorados por Git (.venv, .env, __pycache__)
├── docker-compose.yaml                # Entorno local: backend + db con red, volumen y healthcheck
├── PROBLEMAS_RESUELTOS.md             # Incidencias encontradas, decisiones técnicas y soluciones
└── README.md                          # Documentación principal del repositorio
```

### Función de cada componente

- **`backend/api/`**: arquitectura en capas (`routes` → `services` → `repositories`) con validación de entrada (`schemas.py`), modelo de dominio (`models.py`), conexión obligatoria a PostgreSQL por variables de entorno (`database.py`) y logging estructurado de operaciones y errores `404`.
- **`backend/Dockerfile`**: imagen de producción basada en `python:3.14-slim-trixie` + `uv:0.13.17`, instalación bloqueada sin dependencias de desarrollo (`uv sync --no-dev --locked`), ejecución con usuario no-root (`USER 999`) en el puerto `8080`.
- **`docker-compose.yaml`**: levanta `backend` y `db` (`postgres:18.7-alpine3.24`) dentro de la red `mynet`, con volumen persistente `postgres_data` y healthcheck (`pg_isready`) para esperar a que la base de datos esté lista antes de iniciar la API.
- **`.github/workflows/`**: automatización completa CI/CD (ver sección [Pipelines](#pipelines)).
- **`PROBLEMAS_RESUELTOS.md`**: registro de los problemas encontrados durante el desarrollo y despliegue, junto con las mejoras aplicadas respecto al ejemplo de clase.

## Pipelines

1. `integration-pipeline.yml` - Comprueba el formato del código (`ruff format --check`), analiza el código Python (`ruff check`) y el Dockerfile ([Hadolint](https://github.com/hadolint/hadolint)), ejecuta tests de integración con PostgreSQL en un contenedor de servicio y verifica que se pueda construir la imagen de Docker. El ruleset de GitHub «Protect main branch» exige superar las cinco comprobaciones para integrar cambios en `main`.
2. `build-pipeline.yml` - Construye y publica la imagen de Docker en Docker Hub (`joseppi314/pontia-ejercicio-devops`). Primero etiqueta la imagen con el SHA del commit. En un step aparte, actualiza la etiqueta `latest` solo si ese commit sigue siendo el último de `main` (así evita que ejecuciones simultáneas asignen la etiqueta a una imagen equivocada).
3. `deployment-pipeline.yml` - Despliega la aplicación de notas en Azure Container Apps (`ca-devops-grupo-1`). Configura el puerto (`targetPort`) del ingress a `8080` y pasa a la aplicación los secretos de conexión a la base de datos PostgreSQL de [Neon](https://neon.com/). El despliegue se inicia manualmente desde GitHub Actions (`workflow_dispatch`).

## Variables y secretos de GitHub

Las pipelines de construcción y despliegue necesitan las siguientes variables y secretos, configurados a nivel de repositorio en **Settings → Secrets and variables → Actions**. La pipeline de integración no necesita ninguno.

### Variables

| Nombre                     | Descripción                                              | Pipelines                 |
| -------------------------- | -------------------------------------------------------- | ------------------------- |
| `DOCKERHUB_USERNAME`       | Usuario de Docker Hub propietario de la imagen           | Construcción y despliegue |
| `DOCKERHUB_REPOSITORY`     | Nombre del repositorio de la imagen en Docker Hub        | Construcción y despliegue |
| `AZURE_RESOURCE_GROUP`     | Grupo de recursos de Azure que contiene la Container App | Despliegue                |
| `AZURE_CONTAINER_APP_NAME` | Nombre de la Container App                               | Despliegue                |

### Secretos

| Nombre                  | Descripción                                                       | Pipelines    |
| ----------------------- | ----------------------------------------------------------------- | ------------ |
| `DOCKERHUB_TOKEN`       | Token de acceso de Docker Hub con permisos de lectura y escritura | Construcción |
| `AZURE_CLIENT_ID`       | ID de aplicación (cliente) del service principal                  | Despliegue   |
| `AZURE_CLIENT_SECRET`   | Secreto de cliente del service principal                          | Despliegue   |
| `AZURE_SUBSCRIPTION_ID` | ID de la suscripción de Azure                                     | Despliegue   |
| `AZURE_TENANT_ID`       | ID del tenant (directorio) de Azure                               | Despliegue   |
| `POSTGRES_DB`           | Nombre de la base de datos                                        | Despliegue   |
| `POSTGRES_USER`         | Usuario de la base de datos                                       | Despliegue   |
| `POSTGRES_PASSWORD`     | Contraseña de la base de datos                                    | Despliegue   |
| `POSTGRES_HOST`         | Host de la base de datos, sin protocolo ni puerto                 | Despliegue   |

## Ejecución local de la aplicación

```shell
cp .env.example .env
# Ajusta los valores de .env según sea necesario

# Inicia todos los servicios
docker compose up --build

# Consulta el estado de los servicios
docker compose ps

# Detén todos los servicios y conserva los datos de la base de datos
docker compose down
# Detén todos los servicios y elimina los datos de la base de datos
docker compose down --volumes
```

Abre http://localhost:8080/docs en el navegador.

## Ejecución de los tests

Los tests de integración (`backend/test_notes_api.py`) hacen peticiones HTTP a `http://127.0.0.1:8000`, el puerto por defecto de `fastapi dev`. El servicio `backend` de Docker Compose usa el puerto `8080`, por lo que hay que iniciar la API aparte con [uv](https://docs.astral.sh/uv/).

Antes de empezar:

- Abre dos terminales en la raíz del repositorio.
- Crea el archivo `.env` (ver la sección anterior) con las credenciales de la base de datos local de Docker Compose.
- Comprueba que ningún otro PostgreSQL esté usando el puerto `5432`.

En el primer terminal, inicia la base de datos y la API:

```shell
docker compose up --detach --wait db

cd backend
uv sync --locked
# localhost sustituye al valor de POSTGRES_HOST de .env, que solo funciona dentro de la red de Docker
POSTGRES_HOST=localhost uv run --env-file ../.env fastapi dev
```

Espera a que FastAPI muestre `Application startup complete` y, en el segundo terminal, ejecuta los tests:

```shell
cd backend
uv run test_notes_api.py
```

Si todos los tests pasan, el comando termina sin mostrar ningún error.

Al terminar, detén FastAPI con `Ctrl+C`, vuelve a la raíz del repositorio con `cd ..` y ejecuta `docker compose stop db` para detener PostgreSQL y conservar los datos.

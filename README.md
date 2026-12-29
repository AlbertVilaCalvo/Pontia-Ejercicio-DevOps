# Ejercicio DevOps

Actividad final del módulo 4 — Máster en IA, Cloud Computing & DevOps de Pontia.

## Members

- **Albert Vila Calvo** (`AlbertVilaCalvo`): Desarrollo de la API FastAPI con PostgreSQL (el código es del ejercicio del módulo Contenedores y Virtualización), logging, `Dockerfile` y `docker-compose.yaml`, protección de `main` (GitHub Ruleset), [PR #1](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/1) (`integration-pipeline.yml`), [PR #4](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/4) (comentar job `Configure Docker Hub registry`), [PR #5](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/5) (cambio puerto ingress a `8080`), creación de la base de datos PostgreSQL externa en [Neon](https://neon.com/) y revisión de [PR #2](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/2) y [PR #3](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/3).
- **Josep Pi Serra** (`joseppi`): [PR #3](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/3) (`deployment-pipeline.yml` hacia Azure Container Apps), configuración de variables y secrets en GitHub, configuración del repositorio y token en Docker Hub, y revisión de [PR #1](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/1) y [PR #2](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/2).
- **Najib Bahij** (`RafaelEnGranada`): [PR #2](https://github.com/AlbertVilaCalvo/Pontia-Ejercicio-DevOps/pull/2) (`build-pipeline.yml` para construir y publicar la imagen en Docker Hub).

## Project overview

API REST de gestión de notas construida con **FastAPI**, **SQLModel** y **PostgreSQL** (`18.7-alpine3.24`), gestionada con **uv** y formateada/validada con **Ruff**.

### Endpoints

- `GET /notes`: Retrieve a list of notes, optionally filtered by expiration (`expired=true`).
- `GET /notes/{id}`: Retrieve a specific note by its ID.
- `POST /notes`: Create a new note with a title and content.
- `PATCH /notes/{id}`: Update an existing note's title, content, completed status or deadline.
- `DELETE /notes/{id}`: Delete a note by its ID.

### Directory structure

```text
Pontia-Ejercicio-DevOps/
├── .github/
│   └── workflows/
│       ├── integration-pipeline.yml   # CI: formato, lint, Hadolint, tests y build de validación
│       ├── build-pipeline.yml         # CD (build): build y push a Docker Hub en main
│       └── deployment-pipeline.yml    # CD (deploy): despliegue manual en Azure Container Apps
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
│   ├── test_python.py                 # Tests de integración HTTP contra la API
│   └── uv.lock                        # Lockfile reproducible de dependencias
├── .env.example                       # Plantilla de variables de entorno de PostgreSQL
├── .gitignore                         # Archivos ignorados por Git (.venv, .env, __pycache__)
├── docker-compose.yaml                # Entorno local: backend + db con red, volumen y healthcheck
├── PROBLEMAS_RESUELTOS.md             # Incidencias encontradas, decisiones técnicas y soluciones
└── README.md                          # Documentación principal del repositorio
```

### What each part does

- **`backend/api/`**: arquitectura en capas (`routes` → `services` → `repositories`) con validación de entrada (`schemas.py`), modelo de dominio (`models.py`), conexión obligatoria a PostgreSQL por variables de entorno (`database.py`) y logging estructurado de operaciones y errores `404`.
- **`backend/Dockerfile`**: imagen de producción basada en `python:3.14-slim-trixie` + `uv:0.13.17`, instalación bloqueada sin dependencias de desarrollo (`uv sync --no-dev --locked`), ejecución con usuario no-root (`USER 999`) en el puerto `8080`.
- **`docker-compose.yaml`**: levanta `backend` y `db` (`postgres:18.7-alpine3.24`) dentro de la red `mynet`, con volumen persistente `postgres_data` y `healthcheck` (`pg_isready`) para esperar a que la base de datos esté lista antes de iniciar la API.
- **`.github/workflows/`**: automatización completa CI/CD (ver sección siguiente).
- **`PROBLEMAS_RESUELTOS.md`**: registro de los problemas encontrados durante el desarrollo y despliegue, junto con las mejoras aplicadas respecto al ejemplo de clase.

## Run the app

Run the app locally:

```shell
cp .env.example .env
# Modify the values in .env as needed

# Start all services
docker compose up --build

# View service status
docker compose ps

# Stop everything, but keep the database data
docker compose down
# Stop everything and discard the database data
docker compose down --volumes
```

Open http://localhost:8080/docs in your browser.

## Pipelines

1. `integration-pipeline.yml` - Continuous Integration pipeline for checking code format (`ruff format --check`), linting Python (`ruff check`) and Dockerfile (`Hadolint`), running integration tests against a PostgreSQL `18.7-alpine3.24` service container, and validating the Docker image build (`validate-build-docker-image`). The 5 checks are required to merge into the `main` branch via GitHub Ruleset (`Protect main branch`).
2. `build-pipeline.yml` - Builds and pushes the Docker image to Docker Hub (`joseppi314/pontia-ejercicio-devops`), tagging it with the commit SHA first and updating the `latest` tag in a separate step only if the commit is still the tip of `main`. Uses `concurrency` (`cancel-in-progress: false`, `queue: max`) and `shell: bash` (`pipefail`).
3. `deployment-pipeline.yml` - Deploys the notes application to Azure Container Apps (`ca-devops-grupo-1`), sets ingress `targetPort` to `8080`, and injects the PostgreSQL connection secrets (`Neon`). Deployment is manually triggered via GitHub Actions `workflow_dispatch`.

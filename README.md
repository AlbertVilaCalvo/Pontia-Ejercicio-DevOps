# Ejercicio DevOps

Actividad final del módulo 4 Máster en IA, Cloud Computing & DevOps de Pontia.

## Members

- Albert Vila Calvo
- Josep Pi Serra
- Najib Bahij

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

1. `integration-pipeline.yml` - Continuous Integration pipeline for checking code format, linting Python (ruff) and Dockerfile (Hadolint), running tests, and validating Docker image build. The 5 checks are required to merge into the `main` branch.
2. `build-pipeline.yml` - Builds and pushes the Docker image to Docker Hub, tagging it with the commit SHA and updating the `latest` tag if the commit is the tip of the `main` branch.
3. `deployment-pipeline.yml` - Deploys the notes application to Azure Container Apps. Deployment is manually triggered via GitHub Actions workflow dispatch.

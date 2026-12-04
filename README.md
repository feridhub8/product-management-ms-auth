# product-management-ms-auth

Authentication microservice of the product-management project.

Specs and changes for this service live in the `product-management-specs` repository.

## Environments

| Environment | How it runs | Profile | Port |
|---|---|---|---|
| local | `./gradlew bootRun` | `local` | 9004 |
| dev | Docker (`docker-compose.dev.yml`) | `dev` | 9104 |
| prod | Docker (`docker-compose.yml`) | none | 9204 |

Inside the containers the service listens on 8080.

## Requirements

Every machine that runs the containers needs the shared Docker network. Create it once:

```bash
docker network create product-management_network
```

## Run

Local (requires JDK 21):

```bash
./gradlew bootRun
```

When running from IntelliJ or another IDE instead, set "Active profiles" to `local`.

Dev:

```bash
docker compose -f docker-compose.dev.yml up --build -d
docker compose -f docker-compose.dev.yml down
```

Prod:

```bash
docker compose up --build -d
docker compose down
```

## API docs

Swagger UI is available in local (http://localhost:9004/swagger-ui.html) and dev (http://localhost:9104/swagger-ui.html). It is disabled in prod.

Swagger UI has an Authorize button for a bearer JWT. The service does not issue or check tokens yet.

## Test

```bash
./gradlew test
```

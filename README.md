# E-commerce Store — Spring Boot Services

Backend source for the companion [React storefront](https://github.com/gurusumiran25/E-commerce-website). The repository contains three Spring Boot services and an API gateway.

## Tech stack

- Java 17 and Spring Boot
- Spring Data JPA
- MySQL
- Spring Cloud Gateway
- Maven

## Service layout

- `backendone/` — catalog services for products, categories, sections, and reviews
- `backendtwo/` — cart and order service
- `backendthree/` — user service
- `backendone/backend-gateway/` — routes frontend requests to the services

The gateway listens on port 8090. Its routes currently target services on ports 8081, 8082, and 8083.

## Database configuration

The services use the local `project_db` MySQL database. Set `DB_USERNAME` and `DB_PASSWORD` in the environment before starting them. The database URL can be overridden with `DB_URL`.

Example for Linux or macOS:

```bash
export DB_URL="jdbc:mysql://localhost:3306/project_db"
export DB_USERNAME="your_local_username"
export DB_PASSWORD="your_local_password"
```

PowerShell:

```powershell
$env:DB_URL = "jdbc:mysql://localhost:3306/project_db"
$env:DB_USERNAME = "your_local_username"
$env:DB_PASSWORD = "your_local_password"
```

## Run locally

Start MySQL and create `project_db`. Run each service from its project directory, then start the gateway. The gateway is under `backendone/backend-gateway/`; its included Maven wrapper can be used with `./mvnw spring-boot:run` (Windows: `mvnw.cmd spring-boot:run`). The backend-one project includes a Maven wrapper; backend-two and backend-three require Maven installed.

Confirm that backend-one is configured for port 8081 before starting the complete stack; the gateway routes catalog requests to that port.

## Current scope

This repository contains backend source. Add a verified end-to-end demo and database setup details when the full stack is ready to run.

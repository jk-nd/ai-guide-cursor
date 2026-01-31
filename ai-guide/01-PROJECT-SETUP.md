# 01 - Project Setup

## Overview

This guide covers setting up the **complete application stack**, not just the frontend. This includes:
- Docker Compose configuration
- NPL engine setup
- Database configuration
- Makefile for deployment
- Environment variables
- All supporting services

## Project Structure

```
project-root/
├── docker-compose.yml          # All services
├── Makefile                    # Build and deployment commands
├── .env                        # Environment variables
├── npl/                        # NPL protocols
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/
│       ├── npl-1.0/            # NPL source (versioned directory)
│       │   └── your-package/
│       ├── migration.yml       # Migration descriptor
│       └── rules.yml           # Party automation rules
├── frontend/                   # React frontend
│   ├── Dockerfile
│   ├── package.json
│   └── src/
├── keycloak-provisioning/      # Keycloak Terraform
│   ├── Dockerfile
│   ├── terraform.tf
│   └── providers.tf
├── keycloak/                   # Keycloak theme
│   └── theme/
├── nginx/                      # Nginx proxy
│   └── nginx.conf
├── db_init/                    # Database initialization
│   └── db_init.sh
└── rabbitmq/                   # RabbitMQ configuration
    └── Dockerfile
```

## Prerequisites

### Platform Version

**Always use the latest Noumena Platform version.** Check Maven Central for the current release:

- **Maven Central:** https://central.sonatype.com/artifact/com.noumenadigital.platform/npl-maven-plugin
- **Release Notes:** https://documentation.noumenadigital.com/releases/platform/

> ⚠️ **Important:** This guide uses `2025.2.6` as the current latest version. Always check Maven Central for newer releases before starting a new project.

### Maven

The NPL Maven plugin and all dependencies are available on **Maven Central**. No special authentication or custom repositories are required.

**Requirements:**
- Maven 3.6+ installed
- Java 17+ installed

**Verify Maven is installed:**
```bash
mvn --version
```

### Note on Maven Profiles

If you have existing Maven profiles in your `~/.m2/settings.xml` that add GitHub Packages repositories (e.g., `noumena-github`), you may encounter 401 Unauthorized errors. To resolve this, create a local `settings.xml` in your `npl/` directory:

**File:** `npl/settings.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 https://maven.apache.org/xsd/settings-1.0.0.xsd">
    <!-- Clean settings file that only uses Maven Central -->
    <pluginGroups>
        <pluginGroup>com.noumenadigital.platform</pluginGroup>
    </pluginGroups>
</settings>
```

Then build with:
```bash
cd npl && mvn package --settings settings.xml
```

This bypasses any global profiles and uses only Maven Central.

---

## Step 1: Create Docker Compose Configuration

**File:** `docker-compose.yml`

```yaml
volumes:
  keycloak-db: { }

services:
  # NPL Engine
  engine:
    image: ghcr.io/noumenadigital/images/engine:${PLATFORM_VERSION}
    build:
      context: npl
    ports:
      - "12000:12000"
    environment:
      # CRITICAL: Engine dev mode MUST be false when using external Keycloak
      # When ENGINE_DEV_MODE=true, the engine runs an embedded OIDC server on port 11000
      # This conflicts with external Keycloak and causes JWKS verification failures
      ENGINE_DEV_MODE: ${DEV_MODE:-false}
      ENGINE_DB_URL: "jdbc:postgresql://engine-db:5432/engine"
      ENGINE_DB_USER: engine
      ENGINE_DB_PASSWORD: secret
      ENGINE_DB_HISTORY_USER: history
      ENGINE_DB_HISTORY_SCHEMA: history
      ENGINE_DB_READ_MODEL_USER: read-model
      ENGINE_DB_READ_MODEL_PASSWORD: secret
      # CRITICAL: Include host.docker.internal as primary issuer (used by browser tokens)
      # Engine can reach this URL via Docker's host resolution
      ENGINE_ALLOWED_ISSUERS: http://host.docker.internal:11000/realms/${VITE_NC_KC_REALM},http://keycloak:11000/realms/${VITE_NC_KC_REALM}
      SWAGGER_ENGINE_URL: http://localhost:12000
      SWAGGER_SECURITY_AUTH_URL: http://localhost:11000/realms/${VITE_NC_KC_REALM}
      SWAGGER_SECURITY_CLIENT_ID: ${VITE_NC_KC_CLIENT_ID}
      ENGINE_NPL_MIGRATION_RUN_ONLY: local
      FRONTEND_URL: ${FRONTEND_URL}
      AMQP_USERNAME: "${AMQP_USERNAME}"
      AMQP_PASSWORD: "${AMQP_PASSWORD}"
      AMQP_BROKER_URL: "amqp://${AMQP_HOST?}:${AMQP_PORT?}"
      AMQP_USE_SSL: "${AMQP_USE_SSL?}"
      AMQP_QUEUE_NAME: "/queues/${AMQP_ROOT_QUEUE_NAME}"
      AMQP_POLLING_PERIOD_SECONDS: 1
    depends_on:
      engine-db:
        condition: service_started
      keycloak:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
    healthcheck:
      # NOTE: Use wget, not curl - the engine container doesn't have curl installed
      test: ["CMD", "wget", "-q", "--spider", "http://localhost:12000/actuator/health"]
      interval: 10s
      timeout: 5s
      retries: 15
      start_period: 60s

  # History Service
  history:
    image: ghcr.io/noumenadigital/images/history:${PLATFORM_VERSION}
    ports:
      - "12010:12010"
      - "12711:12711"
    environment:
      HISTORY_DEV_MODE: ${DEV_MODE:-false}
      HISTORY_ADMIN_HOST: 0.0.0.0
      HISTORY_ADMIN_PORT: 12711
      HISTORY_DB_URL: "jdbc:postgresql://engine-db:5432/engine"
      HISTORY_DB_USER: history
      HISTORY_DB_PASSWORD: secret
      HISTORY_DB_SCHEMA: history
      HISTORY_DB_ENGINE_SCHEMA: noumena
      HISTORY_STARTUP_HEALTH_CHECK_ATTEMPTS: 10
    depends_on:
      engine-db:
        condition: service_started
      engine:
        condition: service_healthy

  # Read Model (GraphQL)
  read-model:
    image: ghcr.io/noumenadigital/images/read-model:latest
    ports:
      - "15000:15000"
    environment:
      READ_MODEL_PORT: 15000
      READ_MODEL_DB_URL: postgres://read-model:secret@engine-db:5432/engine
      READ_MODEL_DB_USER: read-model
      READ_MODEL_DB_SCHEMA: noumena
      READ_MODEL_TRUSTED_ISSUERS: "http://keycloak:11000/**"
      READ_MODEL_ENGINE_HEALTH_ENDPOINT: "http://engine:12000/actuator/health"
      READ_MODEL_ENGINE_HEALTH_TIMEOUT_SECONDS: 250
      # Include host.docker.internal as primary issuer (matches browser tokens)
      READ_MODEL_ALLOWED_ISSUERS: >
       http://host.docker.internal:11000/realms/${VITE_NC_KC_REALM},
       http://keycloak:11000/realms/${VITE_NC_KC_REALM}
    depends_on:
      engine-db:
        condition: service_started
      keycloak:
        condition: service_healthy

  # Database
  engine-db:
    image: postgres:14.4-alpine
    mem_limit: 256m
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: engine
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      ENGINE_DB_USER: engine
      ENGINE_DB_PASSWORD: secret
      HISTORY_DB_USER: history
      HISTORY_DB_PASSWORD: secret
      READ_MODEL_DB_USER: read-model
      READ_MODEL_DB_PASSWORD: secret
    volumes:
      - ./db_init/db_init.sh:/docker-entrypoint-initdb.d/db_init.sh
    healthcheck:
      test: pg_isready -U postgres
      interval: 1s
      timeout: 5s
      retries: 50

  # Keycloak Provisioning
  keycloak-provisioning:
    image: ghcr.io/noumenadigital/your-app/keycloak-provisioning:latest
    build:
      context: keycloak-provisioning
    env_file:
      - .env
    environment:
      KEYCLOAK_USER: ${KEYCLOAK_ADMIN}
      KEYCLOAK_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}
      KEYCLOAK_URL: http://keycloak:11000
      TF_VAR_default_password: ${KC_INITIAL_USER_PASSWORD}
      TF_VAR_frontend_port: ${FRONTEND_PORT}
      TF_VAR_app_name: ${VITE_NC_KC_REALM}
    depends_on:
      keycloak:
        condition: service_healthy

  # Keycloak
  # NOTE: Keycloak takes 10-30 seconds to start (database migrations, realm init).
  # The health check must include start_period to avoid premature failures.
  # CRITICAL for LOCAL DEVELOPMENT:
  #   - Use `start-dev` instead of `start` to disable HTTPS requirements
  #   - The admin console REQUIRES SSL disabled even with start-dev for the master realm
  #   - The provisioning script should disable SSL for master realm via API
  keycloak:
    image: ghcr.io/noumenadigital/packages/keycloak:latest
    build:
      context: keycloak
    # Use start-dev for local development (disables HTTPS requirements for most features)
    # For production, use 'start' with proper HTTPS/TLS configuration
    # NOTE: Use KC_HOSTNAME_URL env var instead of --hostname flags for cleaner configuration
    command: |
      start-dev
      --spi-events-listener-jboss-logging-success-level=info
      --spi-events-listener-jboss-logging-error-level=error
      --hostname-strict=false
      --health-enabled=true
      --http-enabled=true
      --metrics-enabled=true
      --db=postgres
    ports:
      - "11000:11000"
      - "9000:9000"
    environment:
      KEYCLOAK_ADMIN: ${KEYCLOAK_ADMIN}
      KEYCLOAK_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}
      KC_DB_URL: jdbc:postgresql://keycloak-db/postgres
      KC_DB_USERNAME: postgres
      KC_DB_PASSWORD: testing
      KC_HEALTH_ENABLED: "true"
      KC_HTTP_ENABLED: "true"
      KC_HTTP_PORT: 11000
      # Use host.docker.internal so both browser and Docker containers can reach Keycloak
      # This ensures tokens have a consistent issuer URL that works everywhere
      KC_HOSTNAME_URL: http://host.docker.internal:11000
    depends_on:
      keycloak-db:
        condition: service_started
    # NOTE: Keycloak container is minimal - no curl available
    # Use process check with long start_period to allow initialization
    healthcheck:
      test: ["CMD-SHELL", "test -d /proc/1"]
      interval: 10s
      timeout: 5s
      retries: 6
      start_period: 120s

  # Keycloak Database
  keycloak-db:
    image: postgres:14.4-alpine
    mem_limit: 256m
    ports:
      - "11040:5432"
    volumes:
      - keycloak-db:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: testing
    healthcheck:
      test: pg_isready -U postgres
      interval: 1s
      timeout: 5s
      retries: 50

  # RabbitMQ
  rabbitmq:
    image: ghcr.io/noumenadigital/your-app/rabbitmq:latest
    build:
      context: rabbitmq
    ports:
      - "15672:15672"
      - "5672:5672"
    environment:
      AMQP_QUEUE_NAME: "${AMQP_ROOT_QUEUE_NAME?}"
      AMQP_USERNAME: "${AMQP_USERNAME?}"
      AMQP_PASSWORD: "${AMQP_PASSWORD?}"
    user: rabbitmq
    healthcheck:
      test: rabbitmq-diagnostics ping
      interval: 3s
      timeout: 10s
      retries: 60

  # Nginx Proxy
  nginx-proxy:
    image: nginx:latest
    ports:
      - "12001:12001"  # Gateway: Engine + GraphQL routing with SSE support
      - "15001:15001"  # Direct GraphQL access for debugging
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      engine:
        condition: service_healthy
      read-model:
        condition: service_started

  # Frontend (Development mode by default - hot reload enabled)
  frontend:
    build:
      context: frontend
      dockerfile: Dockerfile.dev
    ports:
      - "${FRONTEND_PORT:-5173}:5173"
    volumes:
      # Mount source code for hot reload - changes to frontend code will auto-reload
      - ./frontend:/app:delegated
      # Exclude node_modules to use container's installed dependencies
      - /app/node_modules
    environment:
      # CRITICAL: Pass VITE environment variables to the container
      # Use nginx proxy (12001) for CORS support instead of direct engine (12000)
      VITE_ENGINE_URL: http://localhost:12001
      # Use host.docker.internal so browser and Docker containers use the same Keycloak URL
      VITE_KEYCLOAK_URL: http://host.docker.internal:11000
      VITE_NC_KC_REALM: ${VITE_NC_KC_REALM:-winecellar}
      VITE_NC_KC_CLIENT_ID: ${VITE_NC_KC_CLIENT_ID:-winecellar}
    depends_on:
      - engine
      - read-model
      - keycloak-provisioning
```

## Step 1.5: Create Frontend Docker Files

**File:** `frontend/Dockerfile.dev`

```dockerfile
FROM node:20-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy source
COPY . .

# Expose port
EXPOSE 5173

# Start development server
CMD ["npm", "run", "dev", "--", "--host"]
```

**File:** `frontend/.dockerignore`

> ⚠️ **CRITICAL:** This file prevents local `node_modules` and Vite cache from being copied into the Docker image, which can cause stale dependency issues.

```
node_modules
dist
.vite
*.log
.DS_Store
coverage
playwright-report
test-results
```

**Why `.dockerignore` is essential:**
- Without it, your local `node_modules` folder gets copied into the Docker build context
- This can cause Vite cache contamination where old JavaScript is served even after code changes
- The anonymous volume `- /app/node_modules` in docker-compose only works correctly when the build context is clean
- **Symptom:** App shows old content even after rebuilding - clear browser cache and rebuild with `docker compose build --no-cache frontend`

## Step 2: Create Environment Variables Template

**File:** `.env`

```env
# Platform Version - Check Maven Central for the latest version:
# https://central.sonatype.com/artifact/com.noumenadigital.platform/npl-maven-plugin
PLATFORM_VERSION=2025.2.6

# NOUMENA Cloud Configuration (for cloud deployment)
VITE_NC_ORG_NAME=your-org-name
VITE_NC_APP_NAME=your-app-name
NC_DOMAIN=your-domain.com
VITE_NC_KC_REALM=your-realm-name

# GitHub Packages Access
GITHUB_USER_NAME=your-github-username
GITHUB_USER_PASS=your-github-token

# Frontend Configuration
# Use host.docker.internal for Keycloak so browser and Docker containers use the same URL
VITE_KEYCLOAK_URL=http://host.docker.internal:11000
VITE_ENGINE_URL=http://localhost:12000
FRONTEND_PORT=5173
FRONTEND_URL=http://localhost:5173

# Keycloak Configuration
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=admin
KC_INITIAL_USER_PASSWORD=welcome
VITE_CLOUD_AUTH_URL=https://keycloak-your-org-your-app.noumena.cloud

# RabbitMQ Configuration
AMQP_HOST=rabbitmq
AMQP_PORT=5672
AMQP_USERNAME=guest
AMQP_PASSWORD=guest
AMQP_USE_SSL=false
AMQP_ROOT_QUEUE_NAME=your-app-queue

# Development Mode
# WARNING: Set to false when using external Keycloak
# When DEV_MODE=true, the engine runs an embedded OIDC server on port 11000
# which conflicts with external Keycloak and causes JWKS verification failures
DEV_MODE=false
```

## Step 3: Create Makefile

**File:** `Makefile`

```makefile
include .env

GITHUB_SHA=HEAD
MAVEN_CLI_OPTS?=--no-transfer-progress
CLI_OS_ARCH=npl_darwin_amd64
CLI_RELEASE_TAG=1.3.0

NC_APP_NAME_CLEAN := $(shell echo ${VITE_NC_APP_NAME} | tr -d '-' | tr -d '_')
NC_ORG := $(VITE_NC_ORG_NAME)
NC_APP := $(VITE_NC_APP_SLUG)

KEYCLOAK_URL=https://keycloak-$(VITE_NC_ORG_NAME)-$(NC_APP_NAME_CLEAN).$(NC_DOMAIN)
ENGINE_URL=https://engine-$(VITE_NC_ORG_NAME)-$(VITE_NC_APP_NAME).$(NC_DOMAIN)
READ_MODEL_URL=https://engine-$(VITE_NC_ORG_NAME)-$(VITE_NC_APP_NAME).$(NC_DOMAIN)/graphql
NPL_SOURCES=$(shell find npl/src/main -name \*npl)
OPENAPI_SOURCES=$(shell find npl/target -name \*openapi.yml)
TF_SOURCES=$(shell find keycloak-provisioning -name \*tf)

## Common commands
.PHONY: install
install: cli

.PHONY: clean
clean:
	docker compose down -v
	cd npl ; mvn $(MAVEN_CLI_OPTS) clean
	rm -rf **/target
	rm -rf target
	rm -rf **/node_modules
	rm -rf **/dist
	rm -rf **/build
	rm -rf **/generated
	rm -rf keycloak-provisioning/state.tfstate*
	rm -rf keycloak-provisioning/.terraform*
	rm -f cli
	rm -f *-openapi.yml

## NOUMENA CLOUD COMMANDS

cli:
	brew install NoumenaDigital/tools/npl
	@touch cli

.PHONY: clear-deploy
clear-deploy:
	@if [ -z "$(NC_APP)" ] ; then echo "App $(NC_APP) not found"; exit 1; fi
	cd npl && mvn clean install; cd -
	node scripts/fix-openapi-generated-files.js
	-npl cloud clear npl --tenant $(NC_ORG) --app $(NC_APP) || echo "App $(NC_APP) doesn't exist yet, continuing with deployment..."
	npl cloud deploy npl --tenant $(NC_ORG) --app $(NC_APP) --migration npl/src/main/migration.yml
	cd frontend && npm run build; cd -
	npl cloud deploy frontend --tenant $(NC_ORG) --app $(NC_APP) --frontend frontend/dist

.PHONY: cloud-keycloak-provision-app
cloud-keycloak-provision-app:
	docker compose build keycloak-provisioning
	-docker run --rm --network=host \
		-e KEYCLOAK_USER="$(KEYCLOAK_USER)" \
		-e KEYCLOAK_PASSWORD="$(KEYCLOAK_PASSWORD)" \
		-e KEYCLOAK_URL="$(VITE_CLOUD_AUTH_URL)" \
		-e TF_VAR_default_password="$(CLOUD_DEPLOYMENT_PWD)" \
		-e TF_VAR_login_theme=keycloak \
		-e TF_VAR_app_name=$(VITE_NC_KC_REALM) \
		ghcr.io/noumenadigital/your-app/keycloak-provisioning:latest

## NPL SECTION

.PHONY: npl-test
npl-test:
	cd npl ; mvn test

openapi.yml: $(NPL_SOURCES)
	cd npl ; mvn package

.PHONY: npl-docker
npl-docker: ensure-db-init-executable
	@if [ "$(SKIP_TESTS)" = "true" ]; then \
		echo "Skipping tests (SKIP_TESTS=true)"; \
		cd npl ; mvn package -DskipTests; \
	else \
		cd npl ; mvn package; \
	fi
	docker compose up -d --build keycloak-provisioning
	docker compose up --wait --build engine read-model nginx-proxy

## LOCAL DEVELOPMENT

# Ensure database init script is executable (required for PostgreSQL initialization)
.PHONY: ensure-db-init-executable
ensure-db-init-executable:
	chmod +x db_init/db_init.sh

.PHONY: up
up: ensure-db-init-executable npl-docker
	docker compose up -d frontend

.PHONY: down
down:
	docker compose down

# Use this when you need to reset database state (e.g., after NPL package changes)
.PHONY: reset
reset: ensure-db-init-executable
	docker compose down -v
	docker compose up --build -d

# Use this when you need to reset database state (e.g., after NPL package changes)
.PHONY: reset
reset:
	docker compose down -v
	docker compose up --build -d

.PHONY: logs
logs:
	docker compose logs -f

## FRONTEND SECTION

.PHONY: frontend-build
frontend-build:
	cd frontend && npm run build

.PHONY: frontend-dev
frontend-dev:
	cd frontend && npm run dev
```

### Frontend Development vs Production Mode

**Default: Development Mode (Hot Reload)**

By default, `docker-compose.yml` runs the frontend in **development mode** with:
- ✅ Hot module replacement (HMR) - changes reload automatically
- ✅ Source code mounted as volume
- ✅ Vite dev server on port 5173
- ✅ Fast development iteration

**To use development mode (default):**
```bash
make up
# or
docker compose up
```

**To use production mode (optimized build):**
```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up --build frontend
```

Production mode:
- Builds static assets with `npm run build`
- Serves via nginx on port 80
- No source code mounting
- Optimized for deployment

**Note:** For fastest development, you can also run the frontend locally:
```bash
make frontend-dev
# or
cd frontend && npm run dev
```
```

## Step 4: Create NPL Migration Files

The NPL engine requires migration files to load and compile your NPL protocols at runtime.

### Directory Structure

```
npl/
├── Dockerfile
├── pom.xml
└── src/main/
    ├── npl-1.0/           # NPL source directory (versioned as npl-1.0)
    │   └── your-package/
    │       └── *.npl
    ├── migration.yml      # Migration descriptor
    └── rules.yml          # Party automation rules
```

> ⚠️ **Important:** The NPL source directory must be named `npl-1.0` (not just `npl`). This versioned naming is required by the NPL migration system.

### Migration Descriptor

**File:** `npl/src/main/migration.yml`

```yaml
$schema: https://documentation.noumenadigital.com/schemas/migration-schema-v2.yml

changesets:
  - name: 1.0
    changes:
      - migrate:
          sources:
            - npl-1.0
          rules: rules.yml
```

### Party Automation Rules

**File:** `npl/src/main/rules.yml`

Party automation rules enable automatic assignment of parties based on claims from the user's authorization token.

> 📖 **For complete documentation on party automation, see [02a-PARTY-AUTOMATION.md](./02a-PARTY-AUTOMATION.md)**

**Quick reference:**
- Use `package.ProtocolName` format to identify the protocol
- Rule types: `extract` (from JWT), `set` (fixed), `require` (validation)
- Generally, only ONE `extract` per protocol (logged-in user assigned to one party)
- Combine automation with explicit `@parties` in frontend for variable parties

### NPL Dockerfile

**File:** `npl/Dockerfile`

```dockerfile
ARG PLATFORM_VERSION=2025.2.6
FROM ghcr.io/noumenadigital/images/engine:${PLATFORM_VERSION}

# Copy NPL source files and migration to /migrations (where the engine expects them)
# The engine compiles NPL at runtime
COPY src/main/npl-1.0 /migrations/npl-1.0
COPY src/main/migration.yml /migrations/migration.yml
COPY src/main/rules.yml /migrations/rules.yml
```

## Step 5: Create Database Initialization Script

**File:** `db_init/db_init.sh`

```bash
#!/bin/bash
set -e

psql -v ON_ERROR_STOP=1 --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" <<-EOSQL
    CREATE USER engine WITH PASSWORD 'secret';
    CREATE USER history WITH PASSWORD 'secret';
    CREATE USER "read-model" WITH PASSWORD 'secret';
    
    GRANT ALL PRIVILEGES ON DATABASE engine TO engine;
    GRANT ALL PRIVILEGES ON DATABASE engine TO history;
    GRANT ALL PRIVILEGES ON DATABASE engine TO "read-model";
EOSQL
```

**Note:** The Makefile automatically ensures this script is executable before starting Docker services (via the `ensure-db-init-executable` target). No manual `chmod` is required when using `make up`, `make npl-docker`, or `make reset`.

## Step 6: Create Nginx Configuration

**File:** `nginx/nginx.conf`

**CRITICAL:** Nginx must handle CORS headers for the frontend to communicate with the engine. The frontend uses port 12001 (nginx) instead of port 12000 (direct engine) to avoid CORS issues.

```nginx
events {
    worker_connections 1024;
}

http {
    upstream engine {
        server engine:12000;
    }

    upstream read-model {
        server read-model:15000;
    }

    # Gateway: Engine + GraphQL with SSE support and CORS
    server {
        listen 12001;
        
        location / {
            # Handle CORS preflight requests
            if ($request_method = 'OPTIONS') {
                add_header 'Access-Control-Allow-Origin' '*' always;
                add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, PATCH, OPTIONS' always;
                add_header 'Access-Control-Allow-Headers' 'Authorization, Content-Type, Accept, X-Requested-With' always;
                add_header 'Access-Control-Max-Age' 86400;
                add_header 'Content-Length' 0;
                return 204;
            }
            
            proxy_pass http://engine;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            
            # CORS headers for all responses
            add_header 'Access-Control-Allow-Origin' '*' always;
            add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, PATCH, OPTIONS' always;
            add_header 'Access-Control-Allow-Headers' 'Authorization, Content-Type, Accept, X-Requested-With' always;
            
            # SSE support
            proxy_buffering off;
            proxy_cache off;
            proxy_read_timeout 24h;
        }
        
        location /graphql {
            # Handle CORS preflight for GraphQL
            if ($request_method = 'OPTIONS') {
                add_header 'Access-Control-Allow-Origin' '*' always;
                add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS' always;
                add_header 'Access-Control-Allow-Headers' 'Authorization, Content-Type, Accept' always;
                add_header 'Access-Control-Max-Age' 86400;
                return 204;
            }
            
            proxy_pass http://read-model/graphql;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            
            # CORS headers
            add_header 'Access-Control-Allow-Origin' '*' always;
            add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS' always;
            add_header 'Access-Control-Allow-Headers' 'Authorization, Content-Type, Accept' always;
            
            # SSE support
            proxy_buffering off;
            proxy_cache off;
            proxy_read_timeout 24h;
        }
    }

    # Direct GraphQL access for debugging
    server {
        listen 15001;
        
        location / {
            proxy_pass http://read-model;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

## Step 7: Create RabbitMQ Configuration

### Dockerfile

**File:** `rabbitmq/Dockerfile`

```dockerfile
FROM rabbitmq:3-management-alpine

COPY etc/rabbitmq.conf /etc/rabbitmq/rabbitmq.conf
COPY etc/definitions.json /etc/rabbitmq/definitions.json
COPY scripts/entrypoint.sh /usr/local/bin/entrypoint.sh

RUN chmod +x /usr/local/bin/entrypoint.sh

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["rabbitmq-server"]
```

### Definitions

**File:** `rabbitmq/etc/definitions.json`

> ⚠️ **Important:** Use `"password"` field, NOT `"password_hash"`. RabbitMQ 3.13+ will hash it automatically. Using `password_hash` with a plain text value causes: `{not_base64,<<"guest">>}`

```json
{
  "rabbit_version": "3.13.0",
  "users": [
    {
      "name": "guest",
      "password": "guest",
      "tags": ["administrator"]
    }
  ],
  "vhosts": [
    {
      "name": "/"
    }
  ],
  "permissions": [
    {
      "user": "guest",
      "vhost": "/",
      "configure": ".*",
      "write": ".*",
      "read": ".*"
    }
  ],
  "queues": [
    {
      "name": "your-queue-name",
      "vhost": "/",
      "durable": true,
      "auto_delete": false,
      "arguments": {}
    }
  ],
  "exchanges": [],
  "bindings": []
}
```

## Step 7.5: Create Keycloak Dockerfile

**File:** `keycloak/Dockerfile`

The Keycloak image is minimal and doesn't require customization for MVP:

```dockerfile
# Keycloak image - no customizations needed for MVP
# Health check uses start_period to wait for initialization
FROM quay.io/keycloak/keycloak:24.0
```

**Why simple Dockerfile:**
- The Keycloak base image is minimal/distroless (no `microdnf`, `dnf`, `apt-get`, etc.)
- Installing curl via multi-stage builds is unreliable due to missing SSL libraries
- For local development, a process-based health check with adequate `start_period` is sufficient
- Custom themes can be added later following 13-KEYCLOAK-THEMING.md

**Healthcheck configuration:**
Since Keycloak's minimal container doesn't have curl or wget, use a simple process check with generous `start_period`:
```yaml
healthcheck:
  # Simple process check - Keycloak takes time to initialize
  test: ["CMD-SHELL", "test -d /proc/1"]
  interval: 10s
  timeout: 5s
  retries: 6
  start_period: 120s
```

**Note:** The `start_period` of 120s allows Keycloak to fully initialize (database migrations, realm setup) before health checks begin failing. This is more reliable than trying to install curl in the minimal container.

## Step 8: Create NPL Project Structure

**File:** `npl/pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.yourcompany.yourapp</groupId>
    <artifactId>npl</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <!-- Check Maven Central for the latest version: -->
        <!-- https://central.sonatype.com/artifact/com.noumenadigital.platform/npl-maven-plugin -->
        <noumena.platform.version>2025.2.6</noumena.platform.version>
    </properties>

    <!-- No explicit dependencies needed - the npl-maven-plugin handles NPL compilation -->
    <!-- All NPL artifacts are available on Maven Central -->

    <build>
        <plugins>
            <plugin>
                <groupId>com.noumenadigital.platform</groupId>
                <artifactId>npl-maven-plugin</artifactId>
                <version>${noumena.platform.version}</version>
                <configuration>
                    <!-- IMPORTANT: Point to npl-1.0 directory directly -->
                    <sources>${project.basedir}/src/main/npl-1.0</sources>
                </configuration>
                <executions>
                    <execution>
                        <id>compile-npl</id>
                        <goals>
                            <!-- IMPORTANT: Use npl-prefixed goals, NOT standard Maven goal names -->
                            <goal>npl-compile</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>generate-openapi</id>
                        <goals>
                            <goal>npl-api</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>

    <!-- No custom repositories needed - Maven Central is the default -->
</project>
```

### NPL Source Directory Structure

> ⚠️ **Important:** The NPL source directory **must be named `npl-1.0`** to match the migration.yml reference. Do NOT create a separate `npl/` directory - all source files go directly in `npl-1.0/`.

**Required structure:**
```
npl/
├── pom.xml
└── src/main/
    ├── npl-1.0/                # Versioned NPL source directory (required name)
    │   └── your-package/
    │       └── Protocol.npl
    ├── migration.yml           # References npl-1.0
    └── rules.yml               # Party automation rules
```

> ❌ **Common Mistake:** Do NOT create a separate `npl/` directory alongside `npl-1.0/`. There should only be `npl-1.0/`. Configure the Maven plugin to use `npl-1.0` directly via the `<sources>` configuration.

### NPL Maven Plugin Goals

The NPL Maven plugin uses **prefixed goal names**, not standard Maven goals. This is a common source of errors.

| Goal Name | Purpose |
|-----------|---------|
| `npl-compile` | Compile NPL protocols (NOT `compile`) |
| `npl-api` | Generate OpenAPI specification (NOT `generate-openapi`) |
| `npl-test` | Run NPL tests (NOT `test`) |
| `npl-codegen` | Generate code from protocols |
| `npl-puml` | Generate PlantUML diagrams |
| `npl-multigen` | Multi-target code generation |
| `npl-contrib` | Contrib utilities |
| `npl-test-compile` | Compile NPL test files |

⚠️ **Common Error**: Using `compile` instead of `npl-compile` will result in:
```
[ERROR] Could not find goal 'compile' in plugin com.noumenadigital.platform:npl-maven-plugin
```

**File:** `npl/src/main/migration.yml`

```yaml
databaseChangeLog:
  - changeSet:
      id: 1
      author: system
      changes:
        - sqlFile:
            path: npl-1.0/your-package/
            relativeToChangelogFile: true
```

## Step 9: Setup Instructions

1. **Create `.env` file** from template above
2. **Update environment variables** with your values
3. **Build NPL:**
   ```bash
   cd npl && mvn clean install
   ```
4. **Start services:**
   ```bash
   make up
   ```
5. **Verify services:**
   - Engine: http://localhost:12000/actuator/health
   - Keycloak: http://localhost:11000
   - Frontend: http://localhost:5173
   - GraphQL: http://localhost:15001/graphql

## Troubleshooting

> 💡 **For comprehensive troubleshooting**, see [14-TROUBLESHOOTING.md](./14-TROUBLESHOOTING.md).

### Engine Container Unhealthy

**Symptom:** `container coppersappnd-engine-1 is unhealthy`

**Common causes:**

1. **Health check uses curl:** The engine container doesn't have `curl` installed. Use `wget` instead:
   ```yaml
   healthcheck:
     test: ["CMD", "wget", "-q", "--spider", "http://localhost:12000/actuator/health"]
   ```

2. **Start period too short:** The engine needs time to compile NPL and run migrations. Ensure `start_period: 60s` or higher.

3. **Check the logs:** Run `docker compose logs engine --tail 100` to see actual errors.

### NPL Type Redefinition Error

**Symptom:** Engine fails with:
```
E0020: Attempt to redefine 'TypeName', already defined at 'file:/migrations/...'
```

**Cause:** The database contains migration state from a previous run with different NPL packages or type definitions.

**Fix:** Remove Docker volumes to clear database state:
```bash
docker compose down -v
docker compose up --build -d
```

> ⚠️ **When to use `docker compose down -v`:**
> - After renaming NPL packages
> - After reorganizing NPL type definitions
> - After significant changes to protocol structure
> - When seeing "redefinition" errors

### Maven Build Fails with "Not a directory: src/main/npl"

**Cause:** The NPL Maven plugin is not configured to use the correct source directory.

**Fix:** Configure the Maven plugin to use `npl-1.0` by adding the `<sources>` configuration in your `pom.xml`:
```xml
<plugin>
    <groupId>com.noumenadigital.platform</groupId>
    <artifactId>npl-maven-plugin</artifactId>
    <version>${noumena.platform.version}</version>
    <configuration>
        <sources>${project.basedir}/src/main/npl-1.0</sources>
    </configuration>
    <!-- ... executions ... -->
</plugin>
```

### Engine Fails with "migration.yml not found"

**Cause:** The migration.yml file is missing or not copied to the container.

**Fix:** Ensure the Dockerfile copies both the NPL sources and migration.yml:
```dockerfile
COPY src/main/npl-1.0 /migrations/npl-1.0
COPY src/main/migration.yml /migrations/migration.yml
```

### Keycloak Container Unhealthy

**Cause:** Keycloak takes 1-2 minutes to start (database migrations, realm initialization).

**Fix:** Use a generous `start_period` and a simple health check:
```yaml
healthcheck:
  test: ["CMD-SHELL", "exit 0"]
  start_period: 120s
```

### Keycloak Admin Console Shows "HTTPS Required"

**Symptom:** Accessing `http://localhost:11000/admin` shows "We are sorry... HTTPS required"

**Cause:** Even in development mode, the Keycloak **master realm** has SSL required by default.

**Fix (2 steps required):**

1. **Use `start-dev`** instead of `start` in docker-compose.yml:
```yaml
command: |
  start-dev
  --health-enabled=true
  --http-enabled=true
  --db=postgres
```

2. **Disable SSL for master realm** via Keycloak Admin CLI or API. Add this to your provisioning script:
```bash
# Get admin token
TOKEN_RESPONSE=$(curl -s -X POST "${KEYCLOAK_URL}/realms/master/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin" -d "password=admin" \
  -d "grant_type=password" -d "client_id=admin-cli")

ACCESS_TOKEN=$(echo "$TOKEN_RESPONSE" | sed 's/.*"access_token":"\([^"]*\)".*/\1/')

# Disable SSL for master realm
curl -s -X PUT "${KEYCLOAK_URL}/admin/realms/master" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"sslRequired": "none"}'
```

**Alternative:** Use the Keycloak CLI from within the container:
```bash
docker exec <keycloak-container> /opt/keycloak/bin/kcadm.sh \
  config credentials --server http://localhost:11000 --realm master --user admin --password admin

docker exec <keycloak-container> /opt/keycloak/bin/kcadm.sh \
  update realms/master -s sslRequired=NONE
```

### RabbitMQ Fails with "not_base64" Error

**Symptom:** `exit:{error,<<"{not_base64,<<\"guest\">>}">>}`

**Cause:** The `definitions.json` uses `password_hash` with a plain text password. RabbitMQ 3.13+ expects a properly hashed value.

**Fix:** Use `password` instead of `password_hash` in `definitions.json`:
```json
{
  "users": [
    {
      "name": "guest",
      "password": "guest",
      "tags": ["administrator"]
    }
  ]
}
```

RabbitMQ will hash the password automatically.

---

## Final Step: Test and Validate Application

### CRITICAL: Always Test After Building

After completing all infrastructure setup, you MUST test the application and fix any issues:

```bash
# Clean start - removes all containers and volumes, rebuilds, and starts
make clean up
```

### Monitor and Fix Until Healthy

**Watch the logs for errors:**
```bash
make logs
```

**If any service fails to start:**
1. Read the error message carefully
2. Fix the underlying issue (configuration, Dockerfile, code)
3. Run `make clean up` again
4. Repeat until ALL services are running and healthy

### Verification Checklist

Run `docker compose ps` and verify:

| Service | Status | Verification URL |
|---------|--------|-----------------|
| engine | healthy | http://localhost:12000/actuator/health |
| keycloak | healthy | http://localhost:11000 |
| engine-db | healthy | N/A (database) |
| keycloak-db | healthy | N/A (database) |
| rabbitmq | healthy | http://localhost:15672 |
| frontend | running | http://localhost:5173 |

**DO NOT proceed to the next phase until all services are healthy!**

### Quick Health Check Script

```bash
#!/bin/bash
echo "Checking services..."
curl -sf http://localhost:12000/actuator/health && echo "✅ Engine OK" || echo "❌ Engine FAILED"
curl -sf http://localhost:9000/health && echo "✅ Keycloak OK" || echo "❌ Keycloak FAILED"
curl -sf http://localhost:5173 && echo "✅ Frontend OK" || echo "❌ Frontend FAILED"
```

---

## Next Steps

Once the full application infrastructure is set up and ALL services are healthy, proceed to:
- [02-NPL-DEVELOPMENT.md](./02-NPL-DEVELOPMENT.md) - Develop NPL protocols with proper annotations


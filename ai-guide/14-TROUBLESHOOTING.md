# 14 - Troubleshooting Guide

This guide documents common issues encountered during NPL application development and their solutions.

## Table of Contents

1. [NPL Compilation Issues](#1-npl-compilation-issues)
2. [Docker and Database Issues](#2-docker-and-database-issues)
3. [API Path Configuration](#3-api-path-configuration)
4. [Keycloak Issues](#4-keycloak-issues)
5. [Frontend Integration Issues](#5-frontend-integration-issues)
6. [NPL API Response Format](#6-npl-api-response-format)

---

## 1. NPL Compilation Issues

### 1.1 Reserved Keywords as Variable Names

**Error:**
```
E0001: Syntax error: mismatched input 'resume' expecting IDENTIFIER
```

**Cause:** NPL has reserved keywords that cannot be used as variable names, parameter names, or identifiers.

**Common Reserved Keywords to Avoid:**
- `resume` - Use `resumeDate` → `medicationResumeDate`
- `state` - Use `stateValue` or `protocolState`
- `symbol` - Use `symbolValue` or specific name
- `return`, `final`, `initial`, `match`, `permission`, `protocol`

**Solution:** Rename the variable to avoid the reserved keyword. For example:
```npl
// ❌ WRONG - 'resume' is a reserved keyword
private var resumeDate: Optional<DateTime> = optionalOf<DateTime>();

// ✅ CORRECT - Use a different name
private var medicationResumeDate: Optional<DateTime> = optionalOf<DateTime>();
```

**Full List of Reserved Keywords:**
`after`, `and`, `become`, `before`, `between`, `const`, `enum`, `else`, `final`, `for`, `function`, `guard`, `in`, `init`, `initial`, `if`, `is`, `match`, `native`, `notification`, `notify`, `identifier`, `obligation`, `optional`, `otherwise`, `package`, `permission`, `private`, `protocol`, `require`, `resume`, `return`, `returns`, `state`, `struct`, `symbol`, `this`, `union`, `use`, `var`, `vararg`, `with`, `copy`

---

## 2. Docker and Database Issues

### 2.1 NPL Type Redefinition Errors

**Error:**
```
Caused by: com.noumenadigital.npl.lang.RedefinitionErrorException: 
E0020: Attempt to redefine 'TypeName', already defined at 'file:/migrations/npl-1.0/package/File.npl:3'
```

**Cause:** The database contains migration state from a previous application run with different NPL packages or type definitions. This commonly happens when:
- You rename NPL packages (e.g., `cooperlife` → `cooper`)
- You rename or reorganize NPL type definitions
- You change the structure of existing protocols

**Solution:** Remove Docker volumes to clear the database state:

```bash
# Stop all containers and remove volumes
docker compose down -v

# Start fresh
docker compose up --build -d
```

**Prevention:** When making significant changes to NPL package structure:
1. Always stop containers first: `docker compose down`
2. Remove volumes: `docker compose down -v`
3. Rebuild and start: `docker compose up --build -d`

### 2.2 Engine Container Keeps Restarting

**Symptoms:** The engine container shows status "Restarting" repeatedly.

**Diagnosis:** Check engine logs:
```bash
docker compose logs engine 2>&1 | tail -100
```

**Common Causes:**
1. **NPL compilation errors** - Check for syntax errors in NPL files
2. **Database connection issues** - Ensure engine-db is healthy first
3. **Migration conflicts** - See section 2.1 above

---

## 3. API Path Configuration

### 3.1 Incorrect API Endpoint Paths

**Error:** API calls return 404 Not Found

**Cause:** The NPL Engine uses a specific path format that differs from what you might expect:

```
WRONG:  /protocol/package.ProtocolName
WRONG:  /api/v1/package/ProtocolName
CORRECT: /npl/package/ProtocolName/
```

**Key Points:**
- Path prefix is `/npl/` not `/protocol/` or `/api/`
- Package and protocol are separated by `/` not `.`
- Trailing slash `/` is often required
- Case-sensitive: use exact protocol names

**Example Mappings:**

| NPL Protocol | Correct API Path |
|-------------|------------------|
| `package cooper; protocol DogProfile` | `/npl/cooper/DogProfile/` |
| `package cooper; protocol Command` | `/npl/cooper/Command/` |
| `package myapp.users; protocol User` | `/npl/myapp.users/User/` |

### 3.2 Finding the Correct API Paths

The OpenAPI specification is the source of truth for API paths:

```bash
# Find where OpenAPI spec is generated
find npl/target -name "*openapi*.yml" 2>/dev/null

# View the paths section
grep "^  /npl" npl/target/generated-sources/openapi/*-openapi.yml | head -30
```

### 3.3 Frontend API Client Configuration

When writing the frontend API client, ensure paths match exactly:

```typescript
// ❌ WRONG
const response = await axios.get('/protocol/cooper.DogProfile');

// ✅ CORRECT  
const response = await axios.get('/npl/cooper/DogProfile/');
```

---

## 4. Keycloak Issues

### 4.1 Terraform Provisioning Fails

**Error:** Keycloak Terraform provisioning fails with connection errors

**Cause:** SSL is enabled by default on the master realm, which blocks Terraform.

**Solution:** The `local.sh` script must disable SSL before running Terraform:

```bash
# Wait for Keycloak to be ready
until curl -s http://keycloak:8080/health/ready 2>/dev/null | grep -q "UP"; do
  sleep 5
done

# CRITICAL: Disable SSL for master realm
curl -s -X PUT "http://keycloak:8080/admin/realms/master" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"sslRequired": "none"}'

# Now Terraform can run
terraform apply -auto-approve
```

### 4.2 Authentication Redirect Issues

**Symptoms:** Login works but redirect back to app fails

**Checklist:**
1. Verify `VITE_KEYCLOAK_URL` points to correct Keycloak host
2. Check realm name matches in Keycloak config
3. Verify client ID matches between frontend and Keycloak
4. Check redirect URIs are configured in Keycloak client settings

### 4.3 Engine Rejects JWT Tokens (401 Unauthorized)

**Error:** API calls return 401 Unauthorized even with valid tokens

**Cause:** The NPL Engine's `ENGINE_ALLOWED_ISSUERS` only includes the internal Docker network URL (`http://keycloak:11000/realms/...`), but the frontend (running in browser) uses `localhost` to access Keycloak, so tokens are issued with `http://localhost:11000/realms/...` as the issuer.

**Solution:** Include **both** URLs in `ENGINE_ALLOWED_ISSUERS`:

```yaml
# docker-compose.yml
engine:
  environment:
    ENGINE_ALLOWED_ISSUERS: http://keycloak:11000/realms/${VITE_NC_KC_REALM},http://localhost:11000/realms/${VITE_NC_KC_REALM}
```

**Why Both URLs Are Needed:**
- `http://keycloak:11000/...` - Internal Docker network (for service-to-service communication)
- `http://localhost:11000/...` - Browser access (for frontend authentication)

**Verification:**
```bash
# Check engine logs for issuer validation errors
docker compose logs engine | grep -i issuer

# Test API call with token
TOKEN=$(curl -s -X POST "http://localhost:11000/realms/cooper/protocol/openid-connect/token" \
  -d "client_id=cooper-app" \
  -d "username=owner@cooper.app" \
  -d "password=welcome" \
  -d "grant_type=password" | jq -r '.access_token')

curl -s http://localhost:12000/npl/cooper/DogProfile/ \
  -H "Authorization: Bearer $TOKEN"
```

### 4.4 Engine Cannot Fetch JWKS (Failed to retrieve JWKS)

**Error:**
```
Failed to retrieve JWKS for http://localhost:11000/realms/cooper-life-manager
java.io.FileNotFoundException: http://localhost:11000/realms/cooper-life-manager/.well-known/openid-configuration
```

**Cause:** The engine container is trying to fetch JWKS from `localhost:11000`, but from inside the Docker container, `localhost` refers to the container itself, not the host machine. The engine cannot reach Keycloak using `localhost`.

**Solution:** Configure hostname settings using both command-line flags and `KC_HOSTNAME` environment variable:

```yaml
# docker-compose.yml
keycloak:
  command: |
    start-dev
    --spi-events-listener-jboss-logging-success-level=info
    --spi-events-listener-jboss-logging-error-level=error
    --hostname-strict=false
    --health-enabled=true
    --http-enabled=true
    --metrics-enabled=true
    --db=postgres
    --hostname-admin=http://keycloak:11000
    --hostname=http://keycloak:11000
  environment:
    KC_HOSTNAME: keycloak
    # ... other environment variables ...
```

**Why This Works:**
- `KC_HOSTNAME: keycloak` sets the base hostname for internal Docker network resolution
- `--hostname=http://keycloak:11000` sets the public hostname for frontend access
- `--hostname-admin=http://keycloak:11000` sets the admin hostname for backend access
- `--hostname-strict=false` allows redirect URIs from different hosts (like `localhost`)
- The engine can reach `keycloak:11000` from inside the Docker network
- JWKS endpoints are now accessible at `http://keycloak:11000/realms/.../.well-known/openid-configuration`

**Note:** Both `KC_HOSTNAME` and `--hostname` flags work together - they complement each other rather than conflict.

> ⚠️ **Recommended:** For Docker Desktop on Mac/Windows, see **Section 4.7** for the `host.docker.internal` approach which is more reliable and avoids JWKS fetching issues.

**Important:** After configuring hostname, you must also configure redirect URIs properly (see section 4.5).

### 4.4.1 Keycloak Container Unhealthy (Healthcheck Fails)

**Error:** `container my-app-keycloak-1 is unhealthy`

**Common Causes:**

1. **Curl not installed:** The Keycloak container doesn't have `curl` installed. The Keycloak base image is minimal/distroless.

2. **Multi-stage curl build fails:** Copying curl from UBI9 doesn't work because required libraries (libssl.so.3, etc.) are missing or incompatible with Keycloak's base image.

3. **Health check timeout:** Keycloak takes 60-90 seconds to fully initialize (database migrations, realm setup).

**Solution:** Use a simple process-based health check with adequate `start_period`:

**`keycloak/Dockerfile`:**
```dockerfile
# Simple Dockerfile - no curl needed
FROM quay.io/keycloak/keycloak:24.0

# Optional: Copy custom theme
# COPY theme/myapp /opt/keycloak/themes/myapp
```

**`docker-compose.yml` health check:**
```yaml
healthcheck:
  # Simple process check - relies on start_period for initialization time
  test: ["CMD-SHELL", "test -d /proc/1"]
  interval: 10s
  timeout: 5s
  retries: 6
  start_period: 120s
  start_period: 60s
```

**Important Notes:**
- **Port:** Health endpoint is on port **11000** (HTTP port), NOT port 9000
- **Hostname:** Use `localhost` (not `keycloak` service name) since health check runs inside the container
- **Endpoint:** Use `/health/ready` for readiness check (Keycloak 24.0+ standard)
- **Format:** Use array format `["CMD", "curl", "-f", "..."]` for better Docker compatibility
- **Flags:** `-f` flag makes curl fail on HTTP errors (returns non-zero exit code)
- **Timing:** `start_period: 60s` gives Keycloak time to start (database migrations, realm init)
- **Libraries:** Must copy ALL curl dependencies explicitly. In UBI9, all libraries are in `/lib64/` (not `/usr/lib64/`)
- **Library list:** The following 13 libraries must be copied: `libcurl.so.4`, `libssl.so.3`, `libcrypto.so.3`, `libnghttp2.so.14`, `libgssapi_krb5.so.2`, `libkrb5.so.3`, `libk5crypto.so.3`, `libcom_err.so.2`, `libkrb5support.so.0`, `libkeyutils.so.1`, `libpcre2-8.so.0`, `libselinux.so.1`, `libz.so.1`
- **Copy flag:** Use `-L` flag with `cp` to follow symlinks and copy the actual library files

**Troubleshooting Missing Libraries:**

If you see errors like:
```
curl: error while loading shared libraries: libcurl.so.4: cannot open shared object file
```

1. **Verify library location in builder:** Check where libraries are located in the UBI9 image:
```bash
docker run --rm registry.access.redhat.com/ubi9/ubi-minimal:latest sh -c "microdnf install -y curl-minimal > /dev/null 2>&1 && ldd /usr/bin/curl | awk '/=>/ {print \$3}'"
```

2. **Check which libraries are missing in Keycloak container:**
```bash
docker exec coppersappnd-keycloak-1 ldd /usr/bin/curl 2>&1 | grep "not found"
```

3. **Add missing libraries to Dockerfile:** All curl libraries in UBI9 are in `/lib64/`, so copy them explicitly:
```dockerfile
cp -L /lib64/libcurl.so.4* /output/lib64/ 2>/dev/null || true;
# ... add other missing libraries
```

4. **Rebuild the image:**
```bash
docker compose build keycloak
docker compose up -d keycloak
```

**Note:** The working solution explicitly copies all 13 required libraries from `/lib64/` rather than trying to use `ldd` with complex shell commands, which is more reliable in Docker build contexts.

**Verification:**
```bash
# Rebuild Keycloak image
docker compose build keycloak

# Restart Keycloak
docker compose restart keycloak

# Check health status
docker compose ps keycloak

# Test curl manually (from inside container)
docker compose exec keycloak curl -f http://localhost:11000/health/ready

# Check for missing libraries
docker compose exec keycloak ldd /usr/bin/curl | grep "not found"
```

### 4.4.2 Double-Protocol URL Error (http://http//keycloak)

**Error:** After login, Keycloak redirects to malformed URL: `http://http//keycloak:11000/...`

**Cause:** This can occur if Keycloak configuration is incorrect, but the working example shows that `KC_HOSTNAME` and `--hostname` flags can work together. If you encounter this error, verify:

1. **Both are set correctly:**
   ```yaml
   environment:
     KC_HOSTNAME: keycloak  # Just the hostname, no protocol
   command: |
     --hostname=http://keycloak:11000  # Full URL with protocol
   ```

2. **Check Keycloak logs** for hostname resolution issues:
   ```bash
   docker compose logs keycloak | grep -i hostname
   ```

3. **Verify redirect URIs** in Terraform provisioning match your frontend URL

**Note:** The working example uses both `KC_HOSTNAME: keycloak` and `--hostname=http://keycloak:11000` together successfully. If you still encounter issues, check Keycloak version compatibility or consult Keycloak documentation for your specific version.

### 4.5 Invalid Redirect URI Error

**Error:** Keycloak shows "Invalid parameter: redirect_uri" error page

**Cause:** When hostname is configured (via `--hostname` flags or `KC_HOSTNAME`), Keycloak becomes stricter about redirect URIs. The frontend (running on `localhost:5173`) sends redirect URIs that don't match Keycloak's expected patterns.

**Solution 1: Configure Keycloak to Allow Flexible Redirect URIs**

Add `--hostname-strict=false` to the Keycloak command and set hostname flags:

```yaml
# docker-compose.yml
keycloak:
  command: |
    start-dev
    --spi-events-listener-jboss-logging-success-level=info
    --spi-events-listener-jboss-logging-error-level=error
    --hostname-strict=false
    --health-enabled=true
    --http-enabled=true
    --metrics-enabled=true
    --db=postgres
    --hostname-admin=http://keycloak:11000
    --hostname=http://keycloak:11000
  environment:
    KC_HOSTNAME: keycloak
    # ... other environment variables ...
```

**Key Flags:**
- `--hostname-strict=false` - Allow redirect URIs from different hosts (like `localhost`)
- `--hostname=http://keycloak:11000` - Public hostname for frontend access
- `--hostname-admin=http://keycloak:11000` - Admin hostname for backend access
- `KC_HOSTNAME: keycloak` - Base hostname for internal Docker network resolution

**Note:** Both `KC_HOSTNAME` and `--hostname` flags work together in the working example.

> ⚠️ **Recommended:** For Docker Desktop on Mac/Windows, see **Section 4.7** for the `host.docker.internal` approach which is more reliable.

**Solution 2: Update Terraform to Include Frontend Redirect URIs**

Update `keycloak-provisioning/terraform.tf` to include specific redirect URIs:

```hcl
resource "keycloak_openid_client" "client" {
  # ... other settings ...
  
  # Allow redirect URIs from localhost (for local development)
  valid_redirect_uris = [
    "http://localhost:${var.frontend_port}/*",
    "http://localhost:${var.frontend_port}",
    "*"  # Fallback for development - remove in production
  ]
  
  web_origins = [
    "http://localhost:${var.frontend_port}",
    "*"  # Fallback for development - remove in production
  ]
}
```

**Why Both Solutions Are Needed:**
- `--hostname-strict=false` flag allows Keycloak to accept redirect URIs from different hosts
- Terraform configuration explicitly lists allowed redirect URI patterns
- Together, they ensure the frontend can authenticate successfully

**Verification:**
1. Restart Keycloak: `docker compose restart keycloak`
2. Re-run provisioning: `docker compose up -d keycloak-provisioning`
3. Try logging in from the frontend
4. Check Keycloak logs: `docker compose logs keycloak | grep -i redirect`

---

### 4.6 Failed to Retrieve JWKS Error

**Error:** 
```
Failed to retrieve JWKS for http://localhost:11000/realms/winecellar
java.io.FileNotFoundException: http://localhost:11000/realms/winecellar/.well-known/openid-configuration
```

**Cause:** This is a Docker networking issue. The backend engine receives tokens with issuer `http://localhost:11000/realms/winecellar` (because the browser accessed Keycloak at localhost). When the engine tries to verify the token by fetching JWKS from the issuer URL, it fails because `localhost` inside the Docker container refers to the container itself, not the host machine.

**Solution: Disable Engine Dev Mode**

The Noumena engine has an embedded OIDC server that runs in dev mode on port 11000, which can conflict with Keycloak. Ensure dev mode is disabled:

```yaml
# docker-compose.yml
services:
  engine:
    environment:
      ENGINE_DEV_MODE: false  # IMPORTANT: Disable to avoid port conflicts
      # ...
```

**Why Dev Mode Causes Issues:**
- When `ENGINE_DEV_MODE=true`, the engine runs an embedded OIDC server on port 11000
- This conflicts with external Keycloak which also uses port 11000
- The engine may try to verify tokens against the wrong OIDC server

**After Disabling:**
```bash
docker compose restart engine
```

**Note:** The `extra_hosts: ["localhost:host-gateway"]` approach may not work reliably on Docker Desktop for Mac. If you still have issues after disabling dev mode, see section 4.7 for the `host.docker.internal` solution.

---

### 4.7 Using host.docker.internal for Keycloak (Recommended for Docker Desktop)

**Problem:** The engine container cannot reach `localhost:11000` to fetch JWKS because from inside Docker, `localhost` refers to the container itself.

**Solution:** Use `host.docker.internal` instead of `localhost` for all Keycloak URLs. Docker Desktop (Mac/Windows) resolves `host.docker.internal` to the host machine from inside containers.

```yaml
# docker-compose.yml
services:
  keycloak:
    environment:
      # Use host.docker.internal so both browser and containers use the same URL
      KC_HOSTNAME_URL: http://host.docker.internal:11000

  engine:
    environment:
      # Match the Keycloak issuer URL
      ENGINE_ALLOWED_ISSUERS: http://host.docker.internal:11000/realms/${VITE_NC_KC_REALM},http://keycloak:11000/realms/${VITE_NC_KC_REALM}

  read-model:
    environment:
      READ_MODEL_ALLOWED_ISSUERS: >
       http://host.docker.internal:11000/realms/${VITE_NC_KC_REALM},
       http://keycloak:11000/realms/${VITE_NC_KC_REALM}

  frontend:
    environment:
      VITE_KEYCLOAK_URL: http://host.docker.internal:11000
```

**Why This Works:**
- On the host machine, `host.docker.internal` resolves to `127.0.0.1` (localhost)
- Inside Docker containers, `host.docker.internal` resolves to the host machine's IP
- Both browser and containers can reach Keycloak at the same URL
- Tokens issued by Keycloak have a consistent issuer URL that works everywhere

**Important:** Also add `host.docker.internal` URLs to Keycloak client redirect URIs:

```hcl
# keycloak-provisioning/terraform.tf
resource "keycloak_openid_client" "client" {
  valid_redirect_uris = [
    "http://localhost:${var.frontend_port}/*",
    "http://host.docker.internal:${var.frontend_port}/*",
    "*"
  ]
}
```

**After Making Changes:**
```bash
# Reset Keycloak with fresh database to apply hostname changes
docker compose down keycloak keycloak-db keycloak-provisioning -v
docker compose up -d
```

---

### 4.8 Party Automation REQUIRE Rule Failures

**Error:**
```
'REQUIRE' rule criteria not met for 'partyName'
```

**Cause 1: Keycloak roles not exposed as flat claims**

By default, Keycloak puts realm roles in `realm_access.roles` (nested), but party automation expects flat claims like `role: ["owner"]`.

**Solution:** Add a protocol mapper in Terraform to expose realm roles as a flat `role` claim:

```hcl
# keycloak-provisioning/terraform.tf
resource "keycloak_openid_user_realm_role_protocol_mapper" "role_mapper" {
  realm_id  = keycloak_realm.realm.id
  client_id = keycloak_openid_client.client.id
  name      = "role"

  claim_name          = "role"
  multivalued         = true
  add_to_id_token     = true
  add_to_access_token = true
  add_to_userinfo     = true
}
```

Then use the flat `role` claim in rules.yml:

```yaml
# npl/src/main/rules.yml
mypackage.MyProtocol:
  pOwner:
    extract:
      claims:
        - preferred_username
    require:
      claims:
        role:
          - owner
```

**Cause 2: Engine caching old party automation rules**

The engine stores party automation rules in the database during migration. If you change rules.yml, the old rules may still be cached.

**Solution:** Reset the engine database to apply new rules:

```bash
docker compose down engine engine-db -v
docker compose up -d engine-db
docker compose up -d engine
```

**Verification:** Decode a token to verify the `role` claim exists:

```bash
# Replace realm, client_id, username, password with your values
TOKEN=$(curl -s -X POST "http://host.docker.internal:11000/realms/${REALM}/protocol/openid-connect/token" \
  -d "client_id=${CLIENT_ID}&username=${USERNAME}&password=${PASSWORD}&grant_type=password" \
  | grep -o '"access_token":"[^"]*"' | cut -d'"' -f4)

echo $TOKEN | cut -d'.' -f2 | base64 -d 2>/dev/null | grep -o '"role":[^,}]*'
# Should output: "role":["your-role"]
```

---

## 5. Frontend Integration Issues

### 5.1 API Calls Return 401 Unauthorized

**Cause:** Authentication token not being passed with requests

**Checklist:**
1. Verify Keycloak is returning a valid token after login
2. Check that the token is stored correctly (localStorage or memory)
3. Ensure axios interceptor adds Authorization header (see ServiceProvider in 10-CODE-TEMPLATES.md)

**Solution: Use Axios Interceptor in ServiceProvider**

The ServiceProvider must use an axios request interceptor to automatically add the Authorization header to all API requests:

```typescript
// In ServiceProvider.tsx
import axios from 'axios';

axios.interceptors.request.use(
  async (config) => {
    const kc = keycloakRef.current;
    
    if (kc?.authenticated) {
      await kc.updateToken(70); // Refresh if expiring
      config.headers = config.headers || {};
      config.headers.Authorization = `Bearer ${kc.token}`;
    }
    
    return config;
  }
);
```

See [10-CODE-TEMPLATES.md](./10-CODE-TEMPLATES.md) for the complete ServiceProvider implementation.

### 5.2 CORS Errors

**Symptoms:** Browser console shows "CORS error" or "Invalid CORS request" when frontend calls the engine API.

**Cause:** The Noumena engine has strict CORS filtering. Even with `FRONTEND_URL` configured, it may reject cross-origin requests.

**Solution: Use Nginx Proxy with CORS Headers**

Instead of calling the engine directly (port 12000), route all API calls through the nginx proxy (port 12001) which adds proper CORS headers.

**Step 1: Update nginx configuration (`nginx/nginx.conf`):**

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
            # Same CORS handling for GraphQL
            if ($request_method = 'OPTIONS') {
                add_header 'Access-Control-Allow-Origin' '*' always;
                add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS' always;
                add_header 'Access-Control-Allow-Headers' 'Authorization, Content-Type, Accept' always;
                add_header 'Access-Control-Max-Age' 86400;
                return 204;
            }
            
            proxy_pass http://read-model/graphql;
            proxy_set_header Host $host;
            
            add_header 'Access-Control-Allow-Origin' '*' always;
            add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS' always;
            add_header 'Access-Control-Allow-Headers' 'Authorization, Content-Type, Accept' always;
        }
    }
}
```

**Step 2: Configure frontend to use nginx proxy (docker-compose.yml):**

```yaml
# docker-compose.yml
services:
  frontend:
    build:
      context: frontend
      dockerfile: Dockerfile.dev
    ports:
      - "${FRONTEND_PORT:-5173}:5173"
    volumes:
      - ./frontend:/app:delegated
      - /app/node_modules
    environment:
      # CRITICAL: Use nginx proxy (12001) instead of direct engine (12000)
      VITE_ENGINE_URL: http://localhost:12001
      VITE_KEYCLOAK_URL: ${VITE_KEYCLOAK_URL:-http://localhost:11000}
      VITE_NC_KC_REALM: ${VITE_NC_KC_REALM:-winecellar}
      VITE_NC_KC_CLIENT_ID: ${VITE_NC_KC_CLIENT_ID:-winecellar}
```

**Step 3: Restart services:**

```bash
docker compose restart nginx-proxy frontend
```

**Verification:**

Test CORS preflight:
```bash
curl -v -X OPTIONS http://localhost:12001/api/npl/winecellar/Wine \
  -H "Origin: http://localhost:5173" \
  -H "Access-Control-Request-Method: GET"
```

Should return `204 No Content` with CORS headers:
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH, OPTIONS
Access-Control-Allow-Headers: Authorization, Content-Type, Accept, X-Requested-With
```

**Why This Solution Works:**
1. Nginx handles CORS preflight (OPTIONS) requests with proper headers
2. Nginx adds CORS headers to all responses from the engine
3. Frontend calls nginx (12001) which proxies to engine (12000)
4. Engine never sees direct cross-origin requests

### 5.3 React Hook Form Not Updating State

**Symptoms:** Form fields appear filled but validation errors persist

**Cause:** Browser automation or programmatic value setting bypasses React's event handlers.

**Solution for manual testing:** Use the actual browser UI, not automation.

**Solution for programmatic forms:** Use React Hook Form's `setValue` method:

```typescript
const { setValue, handleSubmit } = useForm();

// ✅ CORRECT - Use setValue
setValue('fieldName', 'value', { shouldValidate: true });

// ❌ WRONG - Direct DOM manipulation
document.getElementById('fieldName').value = 'value';
```

### 5.4 Frontend Shows Old/Stale Content After Code Changes

**Symptoms:**
- Browser shows old UI text, wrong credentials, or outdated JavaScript
- Changes to source files don't appear even after rebuilding
- Login redirects to wrong Keycloak realm or URL

**Common Causes:**

1. **Missing `.dockerignore`:** Local `node_modules` or `dist` folders are copied into Docker build, contaminating with old cached files

2. **Anonymous Docker volume persistence:** The volume `- /app/node_modules` in docker-compose persists across container recreations

3. **Browser disk cache:** Chrome/Firefox aggressively cache JavaScript bundles

4. **Vite HMR cache:** Hot Module Replacement keeps old module versions in memory

**Solutions:**

**Step 1: Ensure `frontend/.dockerignore` exists:**
```
node_modules
dist
.vite
*.log
.DS_Store
```

**Step 2: Full Docker cleanup and rebuild:**
```bash
# Stop and remove volumes
docker compose down -v

# Remove anonymous volumes
docker volume prune -f

# Rebuild without cache
docker compose build --no-cache frontend

# Start fresh
docker compose up -d
```

**Step 3: Clear browser cache:**
- Chrome: DevTools → Application → Storage → "Clear site data"
- Or use Incognito/Private window for testing
- Or hard refresh: Cmd+Shift+R (Mac) / Ctrl+Shift+R (Windows)

**Prevention:**
- Always include `frontend/.dockerignore` in new projects
- Use `docker compose build --no-cache` when debugging cache issues
- Test in Incognito window when uncertain about cached content

### 5.5 Local Process Intercepting Docker Port (Rogue Process)

**Symptoms:**
- Browser shows completely different/old content than expected
- Changes to Docker container have no effect
- Container logs show no requests even when browser is loading the page
- Frontend appears to work but shows content from a different project

**Cause:** A local development server (node, npm, vite) is running on the same port as Docker, intercepting requests before they reach the container.

**Diagnosis:**

```bash
# Check what process is listening on the frontend port (e.g., 5173)
lsof -i :5173

# Example output showing a LOCAL node process (not Docker):
# COMMAND   PID  USER   FD   TYPE  DEVICE SIZE/OFF NODE NAME
# node    70079 user   24u  IPv6 1234567      0t0  TCP *:5173 (LISTEN)
```

If the output shows a `node` process with a low PID and no Docker-related details, it's a local process.

**Solution:**

```bash
# Kill the rogue process
kill -9 <PID>

# Example
kill -9 70079

# Restart the Docker container
docker compose restart frontend

# Verify Docker is now handling the port
lsof -i :5173
# Should now show the Docker process
```

**How This Happens:**
- Running `npm run dev` locally in a different terminal
- A previous debugging session left a server running
- IDE extensions starting dev servers automatically
- Scripts in package.json that spawn background servers

**Prevention:**
- Before starting Docker services, check for conflicting processes: `lsof -i :5173`
- Use different ports for local development vs Docker
- Always stop local dev servers before running Docker compose

---

## Quick Reference: Common Commands

### Reset Everything
```bash
# Full reset - removes all data
docker compose down -v
docker compose up --build -d
```

### Check Service Health
```bash
# View all container status
docker compose ps

# Check specific service logs
docker compose logs engine 2>&1 | tail -50
docker compose logs keycloak 2>&1 | tail -50
docker compose logs keycloak-provisioning 2>&1 | tail -30
```

### Rebuild Specific Service
```bash
# Rebuild and restart frontend only
docker compose up -d --build frontend

# Rebuild and restart engine only  
docker compose up -d --build engine
```

### Verify API Endpoints
```bash
# Test API endpoint (without auth - should return 401)
curl -s http://localhost:12000/npl/cooper/DogProfile/

# Test with auth token
TOKEN=$(curl -s -X POST "http://localhost:11000/realms/cooper/protocol/openid-connect/token" \
  -d "client_id=cooper-app" \
  -d "username=owner@cooper.app" \
  -d "password=welcome" \
  -d "grant_type=password" | jq -r '.access_token')

curl -s http://localhost:12000/npl/cooper/DogProfile/ \
  -H "Authorization: Bearer $TOKEN"
```

---

## 6. NPL API Response Format

### 6.1 API Field Naming Conventions

**Critical:** The NPL API uses `@` prefixed field names for metadata. Do NOT expect plain field names.

| Expected (Wrong) | Actual (Correct) | Type |
|-----------------|------------------|------|
| `id` | `@id` | `string` (UUID) |
| `state` / `currentState` | `@state` | `string` |
| `parties` | `@parties` | `object` |
| `actions` | `@actions` | `object` (not array!) |

**Example API Response:**
```json
{
  "@id": "9669c926-6bce-433b-bc1a-dc9887f7a2e3",
  "@state": "active",
  "@parties": {
    "owner": { "claims": { "email": ["user@example.com"] } },
    "viewer": { "claims": { "realm_roles": ["viewer_role"] } }
  },
  "@actions": {
    "approve": "http://localhost:12000/npl/mypackage/MyProtocol/uuid/approve",
    "cancel": "http://localhost:12000/npl/mypackage/MyProtocol/uuid/cancel"
  },
  "title": "Example Title",
  "amount": 99.99
}
```

**Frontend Interface Definition:**
```typescript
// ❌ WRONG
interface MyProtocol {
  id: string;
  currentState: string;
}

// ✅ CORRECT
interface MyProtocol {
  '@id': string;
  '@state': string;
  '@parties': Record<string, { claims: Record<string, string[]> }>;
  '@actions': Record<string, string>;  // Object, NOT array!
  title: string;
  amount: number;
}
```

**Accessing Fields in TypeScript:**
```typescript
// ❌ WRONG
const instanceId = instance.id;
const state = instance.currentState;
if (actions.includes('approve')) { ... }

// ✅ CORRECT  
const instanceId = instance['@id'];
const state = instance['@state'];
if ('approve' in actions) { ... }
// Or: if (actions['approve']) { ... }
```

### 6.2 Trailing Slashes Required

The NPL API requires trailing slashes on all resource endpoints:

```typescript
// ❌ WRONG - 404 Not Found
await axios.get(`/npl/package/Protocol/${id}`);

// ✅ CORRECT
await axios.get(`/npl/package/Protocol/${id}/`);
```

**All endpoints need trailing slashes:**
- List: `/npl/package/Protocol/`
- Get by ID: `/npl/package/Protocol/{id}/`
- Create: `/npl/package/Protocol/`
- Actions: `/npl/package/Protocol/{id}/actionName` (no trailing slash for actions)

### 6.3 Form Inputs Return Strings (Type Coercion)

**Problem:** HTML form inputs with `type="number"` still return string values. The NPL API requires actual Number types.

**Error:**
```
Runtime error: 'R35: price must be of type 'Number' but is of type 'STRING' (not a valid number: <"12.45">)'
```

**Solution:** Parse numeric form values before sending to API:

```typescript
const onSubmit = async (data: FormData) => {
  await axiosInstance.post('/npl/mypackage/MyProtocol/', {
    name: data.name,
    // ❌ WRONG - sends string "12.45"
    // amount: data.amount,
    
    // ✅ CORRECT - sends number 12.45
    amount: parseFloat(String(data.amount)),
    count: parseInt(String(data.count), 10),
    '@parties': {},
  });
};
```

**For nested items with numeric fields:**
```typescript
const validItems = data.items.map((item) => ({
  itemId: item.itemId,
  itemName: item.itemName,
  quantity: parseInt(String(item.quantity), 10),
  price: parseFloat(String(item.price)),
}));
```

### 6.4 Seed Script Keycloak URL

**Problem:** Seed scripts running on the host cannot use `host.docker.internal` for Keycloak.

**Cause:** `host.docker.internal` only resolves from inside Docker containers, not from the host machine.

```bash
# ❌ WRONG - when running from host machine
KEYCLOAK_URL="${KEYCLOAK_URL:-http://host.docker.internal:11000}"

# ✅ CORRECT - when running from host machine
KEYCLOAK_URL="${KEYCLOAK_URL:-http://localhost:11000}"
```

**Note:** If your seed script runs inside a Docker container, use `host.docker.internal`. If it runs on the host, use `localhost`.

---

## Debugging Workflow

When something goes wrong, follow this order:

1. **Check Docker container status**
   ```bash
   docker compose ps
   ```

2. **Check logs of failing service**
   ```bash
   docker compose logs <service-name> 2>&1 | tail -100
   ```

3. **For NPL/Engine issues:**
   - Check NPL compilation: `cd npl && mvn package`
   - Look for reserved keyword errors
   - Look for type redefinition errors

4. **For Database issues:**
   - Reset with `docker compose down -v`

5. **For Frontend issues:**
   - Check browser console for errors
   - Check network tab for failed requests
   - Verify API paths match OpenAPI spec

6. **For Auth issues:**
   - Check Keycloak provisioning logs
   - Verify realm and client configuration
   - Test token retrieval manually


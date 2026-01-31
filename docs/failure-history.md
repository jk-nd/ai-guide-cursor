# Failure History

This is a **living document** of failures encountered and their resolutions. Agents read this to learn from past issues and apply known fixes automatically.

## How This Works

1. When a failure occurs, the `healer` agent searches this file for similar patterns
2. If a match is found, the resolution is applied automatically
3. If no match is found and a fix is discovered, it's **appended** to this file
4. Over time, the system learns and becomes more resilient

## Search Tips for Agents

- **Prefer entries in "Recorded Failures"** below. Only use **"Superseded and complete-solution entries"** (at end of file) if no match in the main list.
- **Narrow by phase first** using the Index by phase below. Phase name mapping: **Docker** ≈ **Infrastructure**; **Keycloak** often with Infrastructure; **API** = API Journey Tests; **Frontend** = Frontend Build; **Playwright** = Playwright E2E; **NPL** = NPL phase.
- Search for key phrases from error messages; look for similar symptoms in the Context section.
- Look for `## Resolution` (or **Resolution:**) in matching entries for the fix steps.
- Many entries do not have a single error code; combine phase + key phrase for best results.

## Index by phase

Use this to narrow by phase before grepping. Canonical phase names (aligned with supervisor gates): **Infrastructure**, **NPL**, **API Journey Tests**, **Frontend Build**, **Playwright E2E**.

- **Infrastructure / Docker / Keycloak**: Keycloak Health Check Fails with curl · Engine Fails with "Failed to retrieve JWKS" · Malformed Issuer URL in Tokens · Database Init Script Not Running · Keycloak Hostname Port Duplication · Engine Cannot Reach localhost from Docker Container (macOS) · Keycloak Cookie Error or SSO Redirect Issues
- **NPL**: NPL Compilation: "String" Type Not Found · NPL Compilation: Optional Type Syntax · NPL Compilation: Missing Semicolon After Else Block · Party Automation Conflict with Request Parties · NPL Party Automation - Users Can't See Resources · Party Automation REQUIRE Fails on Protocol Creation · Party Automation "@parties not provided" Error Despite Sending Empty Parties
- **API Journey Tests**: API Returns 401 Despite Valid Token · NPL API GET Requests Require Trailing Slash · NPL API Response Uses @id Not id
- **Frontend Build**: Frontend Build: Cannot Find Module './generated/api' · Reserved Route Names Matched by Dynamic Segments · Frontend Fetches API Without Authentication for Unauthenticated Users · Frontend Forms Must Use Empty @parties with Party Automation · Vite Dev Server Ignores Docker Environment Variables
- **Playwright E2E**: Playwright Strict Mode Violation on Password Field · Playwright E2E Tests Must Match Docker Stack Configuration
- **Testing (API + E2E)**: Tests Must Be Derived From Business Requirements and NPL Protocols

## Index by error pattern

- **Keycloak / JWKS / cookies / issuer**: Keycloak Health Check Fails with curl · Engine Fails with "Failed to retrieve JWKS" · Malformed Issuer URL in Tokens · Keycloak Hostname Port Duplication · Keycloak Cookie Error or SSO Redirect Issues (see also Superseded section at end)
- **NPL syntax / compilation**: NPL Compilation: "String" Type Not Found · NPL Compilation: Optional Type Syntax · NPL Compilation: Missing Semicolon After Else Block
- **Party automation / @parties**: Party Automation Conflict with Request Parties · NPL Party Automation - Users Can't See Resources · Party Automation REQUIRE Fails on Protocol Creation · Party Automation "@parties not provided" Error · Frontend Forms Must Use Empty @parties with Party Automation
- **Frontend / Vite / build**: Frontend Build: Cannot Find Module './generated/api' · Reserved Route Names Matched by Dynamic Segments · Frontend Fetches API Without Authentication · Vite Dev Server Ignores Docker Environment Variables
- **Playwright / E2E**: Playwright Strict Mode Violation on Password Field · Playwright E2E Tests Must Match Docker Stack Configuration
- **API / 401 / trailing slash / @id**: API Returns 401 Despite Valid Token · NPL API GET Requests Require Trailing Slash · NPL API Response Uses @id Not id
- **Docker / localhost / macOS**: Engine Cannot Reach localhost from Docker Container (macOS) · Database Init Script Not Running

## ⚠️ GENERALIZATION REQUIREMENT

**All entries MUST be generalized for ANY NPL application.**

When adding new entries:
- Replace app-specific names with `{placeholders}` or `[GenericName]`
- Use `${ENV_VAR}` instead of hardcoded values
- Use "User A", "User B" instead of specific usernames
- Use `{entity}`, `{Protocol}`, `{package}` for NPL-specific terms
- Ensure the pattern applies to ALL NPL apps, not just the current one

See Cursor rules **healer** and **failure-resolution** (`.cursor/rules/`) for the self-healing procedure and recording format.

---

# Recorded Failures

<!--
APPEND NEW FAILURES BELOW THIS LINE
Each failure should follow the template format
Entries MUST be generalized - no app-specific names!
-->

---

## Keycloak Health Check Fails with curl

**Date**: 2024-01-01
**Phase**: Docker

**Error Pattern**:
```
keycloak is unhealthy
curl: command not found
```

**Context**: Docker health check for Keycloak container fails because curl is not installed in the Keycloak image.

**Root Cause**: Keycloak images don't include curl by default. The standard health endpoint is on port 9000, but it may not be exposed.

**Resolution**:
1. Use bash TCP check instead of curl in docker-compose.yml:
```yaml
healthcheck:
  test: ["CMD-SHELL", "exec 3<>/dev/tcp/localhost/${KEYCLOAK_PORT} && echo -e 'GET /health HTTP/1.1\\r\\nHost: localhost\\r\\n\\r\\n' >&3 && cat <&3 | grep -q 'UP'"]
  interval: 10s
  timeout: 5s
  retries: 20
```
2. Or build a custom Keycloak image with curl installed

**Verification**: `docker compose ps` shows keycloak as healthy

**Prevention**: Always use bash TCP health checks for Keycloak, not curl

---

## Engine Fails with "Failed to retrieve JWKS"

**Date**: 2024-01-01
**Phase**: Docker

**Error Pattern**:
```
Failed to retrieve JWKS from http://keycloak:${KEYCLOAK_PORT}
java.net.UnknownHostException: keycloak
```

**Context**: Engine container cannot reach Keycloak to validate tokens.

**Root Cause**: Docker internal networking issue or host.docker.internal not resolving.

**Resolution**:
1. Add to /etc/hosts on host machine:
```
127.0.0.1 host.docker.internal
```
2. Ensure ENGINE_ALLOWED_ISSUERS includes all variants:
```
ENGINE_ALLOWED_ISSUERS=http://keycloak:${KEYCLOAK_PORT},http://host.docker.internal:${KEYCLOAK_PORT},http://localhost:${KEYCLOAK_PORT}
```
3. Restart engine: `docker compose restart engine`

**Verification**: `curl -H "Authorization: Bearer $TOKEN" http://localhost:${ENGINE_PORT}/api/endpoint` returns 200

**Prevention**: Always include all three issuer variants in ENGINE_ALLOWED_ISSUERS

---

## Malformed Issuer URL in Tokens

**Date**: 2024-01-01
**Phase**: Keycloak

**Error Pattern**:
```
issuer: "http://http://keycloak:${KEYCLOAK_PORT}/realms/app"
Token validation failed: issuer mismatch
```

**Context**: Tokens have doubled protocol (http://http://) in issuer URL.

**Root Cause**: Using `--hostname=http://keycloak:${KEYCLOAK_PORT}` flag in Keycloak command. The hostname flag shouldn't include protocol.

**Resolution**:
1. Remove --hostname flag from Keycloak command
2. Use --hostname-strict=false instead:
```yaml
command: >
  start-dev
  --hostname-strict=false
  --http-port=${KEYCLOAK_PORT}
```
3. Restart Keycloak: `docker compose restart keycloak`

**Verification**: Get a token and decode it - issuer should be `http://localhost:${KEYCLOAK_PORT}/realms/app` or similar (no double http://)

**Prevention**: Never use --hostname flag with protocol prefix

---

## Playwright Strict Mode Violation on Password Field

**Date**: 2024-01-01
**Phase**: Playwright

**Error Pattern**:
```
Error: strict mode violation: getByLabel(/password/i) resolved to 2 elements
```

**Context**: Playwright test fails when trying to fill password field on Keycloak login.

**Root Cause**: Keycloak's PatternFly UI has a "Show password" button with aria-label="Show password". Using getByLabel(/password/i) matches both the input AND the button.

**Resolution**:
1. Use Keycloak-specific selectors instead of getByLabel:
```typescript
// Wrong
await page.getByLabel(/password/i).fill(password);

// Correct
await page.locator('#password').fill(password);
await page.locator('#kc-login').click();
```

**Verification**: Playwright test passes without strict mode errors

**Prevention**: Always use #username, #password, #kc-login for Keycloak login forms

---

## NPL Compilation: "String" Type Not Found

**Date**: 2024-01-01
**Phase**: NPL

**Error Pattern**:
```
error: Unknown type 'String'
```

**Context**: NPL file uses `String` type which doesn't exist.

**Root Cause**: NPL uses `Text` not `String` for string types.

**Resolution**:
1. Replace `String` with `Text` in NPL files:
```npl
// Wrong
var name: String;

// Correct
var name: Text;
```

**Verification**: `cd npl && mvn package` succeeds

**Prevention**: Use Text for strings, Number for numbers, DateTime for timestamps

---

## NPL Compilation: Optional Type Syntax

**Date**: 2024-01-01
**Phase**: NPL

**Error Pattern**:
```
error: Unexpected token '?'
```

**Context**: Using `Type?` syntax for optional types.

**Root Cause**: NPL doesn't use ? suffix for optionals like TypeScript/Kotlin.

**Resolution**:
1. Use `Optional<Type>` wrapper:
```npl
// Wrong
var note: Text?;

// Correct
var note: Optional<Text>;
```

**Verification**: `cd npl && mvn package` succeeds

**Prevention**: Always use Optional<T> wrapper for optional types

---

## NPL Compilation: Missing Semicolon After Else Block

**Date**: 2024-01-01
**Phase**: NPL

**Error Pattern**:
```
error: Expected ';' after statement
```

**Context**: If-else statement fails to compile.

**Root Cause**: NPL requires semicolon after the closing brace of else blocks.

**Resolution**:
1. Add semicolon after else block:
```npl
// Wrong
if (condition) {
    doSomething();
} else {
    doOther();
}

// Correct
if (condition) {
    doSomething();
} else {
    doOther();
};
```

**Verification**: `cd npl && mvn package` succeeds

**Prevention**: Always put semicolon after if-else blocks in NPL

---

## Database Init Script Not Running

**Date**: 2024-01-01
**Phase**: Docker

**Error Pattern**:
```
database "engine" does not exist
/docker-entrypoint-initdb.d/db_init.sh: Permission denied
```

**Context**: PostgreSQL container doesn't run init scripts.

**Root Cause**: Init scripts must be executable.

**Resolution**:
1. Make script executable:
```bash
chmod +x db_init/db_init.sh
```
2. Recreate volumes:
```bash
docker compose down -v
docker compose up -d
```

**Verification**: `docker compose exec engine-db psql -U postgres -c '\l'` shows all expected databases

**Prevention**: Add `chmod +x db_init/*.sh` to Makefile as pre-step

---

## Frontend Build: Cannot Find Module './generated/api'

**Date**: 2024-01-01
**Phase**: Frontend

**Error Pattern**:
```
Cannot find module './generated/api' or its corresponding type declarations
Module not found: Error: Can't resolve './generated/api'
```

**Context**: Frontend build fails because generated API client doesn't exist.

**Root Cause**: API client wasn't generated from OpenAPI spec.

**Resolution**:
1. Ensure NPL is compiled and OpenAPI exists:
```bash
cd npl && mvn package
ls npl/target/generated-sources/openapi/
```
2. Generate the API client:
```bash
cd frontend && npm run generate-api
```
3. Verify generated files exist:
```bash
ls frontend/src/generated/
```

**Verification**: `cd frontend && npm run build` succeeds

**Prevention**: Always run generate-api after NPL changes before building frontend

---

## API Returns 401 Despite Valid Token

**Date**: 2024-01-01
**Phase**: API

**Error Pattern**:
```
HTTP 401 Unauthorized
"error": "invalid_token"
```

**Context**: Token is valid (can decode it) but API rejects it.

**Root Cause**: Issuer in token doesn't match ENGINE_ALLOWED_ISSUERS.

**Resolution**:
1. Decode token and check issuer:
```bash
echo $TOKEN | cut -d. -f2 | base64 -d 2>/dev/null | jq .iss
```
2. Add that issuer to ENGINE_ALLOWED_ISSUERS in docker-compose.yml
3. Restart engine:
```bash
docker compose restart engine
```

**Verification**: API call with token returns 200

**Prevention**: ENGINE_ALLOWED_ISSUERS should include: keycloak:port, host.docker.internal:port, localhost:port

---

---

## NPL API GET Requests Require Trailing Slash

**Date**: 2026-01-29
**Phase**: API

**Error Pattern**:
```
Failed to parse path: /npl/package/Protocol/uuid-here
InvalidPathException: Failed to parse path
```

**Context**: GET request to fetch a specific protocol instance fails with path parsing error.

**Root Cause**: The NPL REST API requires a trailing slash for GET requests to individual protocol instances.

**Resolution**:
1. Add trailing slash to GET requests:
```bash
# Wrong
curl -X GET "http://localhost:${ENGINE_PROXY_PORT}/npl/package/Protocol/${ID}"

# Correct
curl -X GET "http://localhost:${ENGINE_PROXY_PORT}/npl/package/Protocol/${ID}/"
```

**Verification**: GET request with trailing slash returns protocol instance JSON

**Prevention**: Always use trailing slash when GETting individual protocol instances

---

## Keycloak Hostname Port Duplication

**Date**: 2026-01-29
**Phase**: Keycloak

**Error Pattern**:
```
issuer: "http://localhost:${KEYCLOAK_PORT}:${KEYCLOAK_PORT}/realms/app"
issuer: "http://keycloak:${KEYCLOAK_PORT}:${KEYCLOAK_PORT}/realms/app"
```

**Context**: Token issuer has duplicated port number (${KEYCLOAK_PORT}:${KEYCLOAK_PORT}).

**Root Cause**: Setting both KC_HTTP_PORT=${KEYCLOAK_PORT} and KC_HOSTNAME_PORT=${KEYCLOAK_PORT} in Keycloak config. When KC_HOSTNAME includes just hostname without port, you need KC_HOSTNAME_PORT. But if KC_HTTP_PORT is also set, port gets doubled.

**Resolution**:
1. For Docker internal use, set hostname to container name:
```yaml
environment:
  KC_HTTP_PORT: ${KEYCLOAK_PORT}
  KC_HOSTNAME: keycloak
  KC_HOSTNAME_PORT: ${KEYCLOAK_PORT}
```
2. Add `extra_hosts: ["localhost:host-gateway"]` to engine container for external token verification
3. Use curl `--resolve keycloak:${KEYCLOAK_PORT}:127.0.0.1` in test scripts to resolve keycloak hostname

**Verification**: Token issuer shows correct format: `http://keycloak:${KEYCLOAK_PORT}/realms/app`

**Prevention**: Test token issuers early in development with `curl .well-known/openid-configuration | jq .issuer`

---

## Party Automation Conflict with Request Parties

**Date**: 2026-01-29
**Phase**: NPL

**Error Pattern**:
```
R24: Argument error, expected 2 parties, but got 3
PartyArityRuntimeErrorException
```

**Context**: Creating protocol via REST API fails even though correct parties are provided.

**Root Cause**: When rules.yml has party automation configured for a protocol, providing `@parties` in the request body creates duplicates. The automation adds parties AND the request adds parties = too many.

**Resolution**:
1. Check rules.yml for party automation on the protocol
2. If automation is configured, use empty parties in request:
```json
{
    "@parties": {},
    "argument1": "value1"
}
```
3. Let party automation handle assignment based on JWT claims

**Verification**: Protocol creation succeeds with empty @parties

**Prevention**: When using party automation, ALWAYS pass `"@parties": {}` in REST API requests

---

## NPL API Response Uses @id Not id

**Date**: 2026-01-29
**Phase**: API

**Error Pattern**:
```
assert_contains: Expected to contain "id"
Response contains "@id" instead
```

**Context**: Test assertions fail because they expect `"id":` but NPL API returns `"@id":`.

**Root Cause**: NPL REST API uses JSON-LD style with @ prefixes for metadata fields: @id, @state, @parties, @actions.

**Resolution**:
1. Update test assertions to use @id:
```bash
# Wrong
assert_contains "$RESPONSE" '"id":' "Created successfully"

# Correct
assert_contains "$RESPONSE" '"@id":' "Created successfully"
```
2. Update ID extraction:
```bash
# Wrong
echo "$response" | grep -o '"id":"[^"]*"' | cut -d'"' -f4

# Correct
echo "$response" | grep -o '"@id":"[^"]*"' | cut -d'"' -f4
```

**Verification**: Test passes with @id assertion

**Prevention**: Always use @id, @state, @parties, @actions when working with NPL REST API responses

---

## Playwright E2E Tests Must Match Docker Stack Configuration

**Date**: 2026-01-29
**Phase**: Playwright / Testing

**Error Pattern**:
```
TimeoutError: page.waitForURL: Timeout exceeded.
waiting for navigation to "http://localhost:${WRONG_PORT}/**" until "load"
```

**Context**: Playwright tests timeout waiting for URL redirect because configured port/URL doesn't match where the app actually runs.

**Root Cause**: Configuration mismatch between:
1. Playwright config port vs actual Docker frontend port (check `FRONTEND_PORT` in `.env`)
2. Auth helper URLs vs actual Keycloak URLs
3. Local dev server (${FRONTEND_PORT}) vs Docker container port

**Resolution**:
1. Update `playwright.config.ts` to use Docker stack port from `.env`:
```typescript
use: {
  baseURL: `http://localhost:${process.env.FRONTEND_PORT || '13000'}`,
  ...
},
// Remove webServer block - run against Docker stack
```

2. Update `e2e/helpers/auth.ts` to match:
```typescript
const APP_PORT = process.env.FRONTEND_PORT || '13000';
await page.waitForURL(`http://localhost:${APP_PORT}/**`, ...);
```

3. Run tests against Docker stack:
```bash
docker-compose up -d
npm run test:e2e
```

**Verification**: `npm run test:e2e` passes without timeout errors

**Prevention**:
1. **E2E tests MUST run against Docker stack** (same environment as production)
2. **Use environment variables** for ports, don't hardcode
3. **Playwright config should NOT use webServer** when testing against Docker
4. **Gate 5 prerequisite**: `docker-compose ps` shows all services healthy before tests run

---

## Reserved Route Names Matched by Dynamic Segments

**Date**: 2026-01-29
**Phase**: Frontend

**Error Pattern**:
```
URL: /{entity}/join shows "Failed to load {entity}"
URL: /{entity}/new shows "Failed to load {entity}"
Dynamic route :id matches reserved words like "join", "new", "create"
API returns 404 or error for ID "join"
```

**Context**: User navigates to `/{entity}/join` expecting a dedicated page, but the `/:id` route matches "join" as an ID, causing the detail page to try loading an entity with ID "join".

**Root Cause**: React Router matches dynamic segments (`:id`) before checking if the path is a reserved word. Routes like `/{entity}/:id` will match `/{entity}/join` where id="join".

**Resolution**:
1. Add explicit routes for reserved words BEFORE the dynamic route:
```tsx
// App.tsx routes - ORDER MATTERS!
<Route path="{entity}" element={<ListPage />} />
<Route path="{entity}/join" element={<Navigate to="/{entity}" replace />} />  {/* BEFORE :id */}
<Route path="{entity}/new" element={<CreatePage />} />  {/* BEFORE :id */}
<Route path="{entity}/:id" element={<DetailPage />} />
```

2. Or validate the ID in the detail page:
```tsx
const { id } = useParams();
const reservedWords = ['join', 'new', 'create', 'edit', 'delete', 'settings'];
if (reservedWords.includes(id || '')) {
  return <Navigate to="/{entity}" replace />;
}
```

**Verification**: Navigate to `/{entity}/join` and verify it redirects appropriately

**Prevention**:
1. **Always add explicit routes for reserved words BEFORE dynamic :id routes**
2. **Common reserved words to handle**: join, new, create, edit, delete, settings, list, all
3. **Add to component-builder checklist**: When creating detail pages, check for route conflicts
4. **Consider UUID validation**: If IDs are always UUIDs, validate format before fetching

---

## Engine Cannot Reach localhost from Docker Container (macOS)

**Date**: 2026-01-29
**Phase**: Docker / Infrastructure

**Error Pattern**:
```
Failed to retrieve JWKS for http://localhost:${PORT}/realms/...
java.net.ConnectException: Connection refused
API returns 503 with token verification errors
Container cannot reach host service at localhost
```

**Context**: Container (Engine, or any service) cannot reach another service at `localhost:PORT` to verify JWT tokens or make API calls, even with `extra_hosts: ["localhost:host-gateway"]` configured.

**Root Cause**: On macOS with Docker Desktop, the `/etc/hosts` inside containers has BOTH:
- `127.0.0.1 localhost` (default, takes precedence)
- `192.168.65.254 localhost` (from extra_hosts)

The default entry wins, so localhost still resolves to 127.0.0.1 (the container itself, not the host).

**Resolution**:
1. Use `host.docker.internal` instead of `localhost` for cross-container communication:
```yaml
# docker-compose.yml - Service config
SERVICE_URL: http://host.docker.internal:${PORT}
```

2. For Keycloak specifically:
```yaml
KC_HOSTNAME_URL: http://host.docker.internal:${KEYCLOAK_PORT}
KC_HOSTNAME_ADMIN_URL: http://host.docker.internal:${KEYCLOAK_PORT}
```

3. Update ENGINE_ALLOWED_ISSUERS to include all hostname variants:
```yaml
ENGINE_ALLOWED_ISSUERS: http://keycloak:${PORT}/realms/${REALM},http://localhost:${PORT}/realms/${REALM},http://host.docker.internal:${PORT}/realms/${REALM}
```

4. Update frontend environment:
```
VITE_KEYCLOAK_URL=http://host.docker.internal:${KEYCLOAK_PORT}
```

**Verification**:
```bash
# Get token and test API with authenticated call
TOKEN=$(curl -s -X POST "http://host.docker.internal:${KEYCLOAK_PORT}/realms/${REALM}/protocol/openid-connect/token" \
  -d "grant_type=password" -d "client_id=${CLIENT}" -d "username=${USER}" -d "password=${PASS}" | jq -r '.access_token')
curl -sf -H "Authorization: Bearer $TOKEN" "http://localhost:${ENGINE_PORT}/npl/${PACKAGE}/${PROTOCOL}/"
# Should return {"items":[],...} not 503 error
```

**Prevention**:
1. **On macOS: Always use `host.docker.internal`** for services that need to be reached from containers
2. **Gate 1 MUST include authenticated API test** - health checks alone won't catch this
3. **Include all hostname variants** in allowed issuers: keycloak, localhost, host.docker.internal
4. **Test from inside container**: `docker exec ${CONTAINER} wget -q -O- http://localhost:${PORT}` to verify connectivity

**Platform Note**: This issue is specific to macOS Docker Desktop. On Linux with native Docker, `extra_hosts: ["localhost:host-gateway"]` works correctly.

---

## Tests Must Be Derived From Business Requirements and NPL Protocols

**Date**: 2026-01-29
**Phase**: Testing Strategy (API + E2E)

**Error Pattern**:
```
E2E tests pass but application doesn't work for actual user scenarios
API tests exist but don't cover all protocol actions
User journeys from BusinessLogic.md are not tested
```

**Context**: Tests were written as "smoke tests" checking UI renders, rather than derived from actual business requirements. Real user scenarios fail while tests pass.

**Root Cause**: Tests were created independently of business requirements instead of being systematically derived from:
1. **BusinessLogic.md** - User journeys, roles, scenarios
2. **NPL Protocols** - All actions, state transitions, permissions
3. **Rules.yml** - Party automation, role mappings

**Resolution**: Tests MUST be generated from requirements, not invented separately.

**1. API Journey Tests** (`scripts/test-api-journeys.sh`):
- Parse BusinessLogic.md for all user scenarios
- For each scenario, test the complete API flow
- Cover ALL protocol actions defined in NPL (not just some)
- Test each role defined in rules.yml

**2. E2E Tests** (`frontend/e2e/`):
- One test file per user journey from BusinessLogic.md
- Test must complete the FULL journey (not just navigation)
- Verify data persists after actions (API actually worked)
- Assert NO error states visible

**Test Derivation Process**:
```
BusinessLogic.md → Extract user journeys → Generate test cases
NPL Protocols → Extract all actions → Generate API tests for each
Rules.yml → Extract roles → Test each role can perform allowed actions
```

**Verification**:
- Every user journey in BusinessLogic.md has a corresponding test
- Every protocol action in NPL has API test coverage
- Every role in rules.yml is tested

**Prevention** (Workflow Requirements):

1. **test-coordinator agent MUST**:
   - Read BusinessLogic.md and extract ALL user journeys
   - Read NPL protocols and extract ALL actions
   - Generate tests that cover 100% of journeys and actions
   - NOT invent arbitrary test cases

2. **Gate 3 (API Tests) MUST verify**:
   - All protocol actions are tested
   - All user journeys are covered
   - All roles are tested

3. **Gate 5 (E2E Tests) MUST verify**:
   - All user journeys from BusinessLogic.md have E2E tests
   - Tests complete full workflows (not just navigation)
   - Tests verify data persistence (API success)

**Anti-pattern**: Writing tests based on "what seems important" rather than systematically deriving from requirements.

---

## Keycloak Cookie Error or SSO Redirect Issues

**Date**: 2026-01-29
**Phase**: Frontend / Docker

**Error Pattern**:
```
"We are sorry... Cookie not found. Please make sure cookies are enabled in your browser."
URL shows: /#error=login_required&state=...&iss=...
Page keeps refreshing or shows errors repeatedly
Console: login_required error from Keycloak
Keycloak login page shows cookie error
```

**Context**: When clicking login, Keycloak shows "Cookie not found" error. This happens with Docker-based Keycloak setups where hostname configuration causes cross-origin issues.

**Root Cause**: Two interrelated issues:

1. **Silent SSO Check**: Using `onLoad: 'check-sso'` with `silentCheckSsoRedirectUri` causes iframe-based cookie issues
2. **Hostname Mismatch**: Keycloak hostname must be consistent between browser access and Docker container access

**Resolution** (BOTH steps required):

**Step 1 - Fix Keycloak JS initialization:**
```typescript
// WRONG - causes cookie/redirect issues
const authenticated = await kc.init({
  onLoad: 'check-sso',
  silentCheckSsoRedirectUri: window.location.origin + '/silent-check-sso.html',
  pkceMethod: 'S256',
});

// CORRECT - simple initialization
const authenticated = await kc.init({
  checkLoginIframe: false,
  pkceMethod: 'S256',
});
```

Also clear error hash at start of init:
```typescript
if (window.location.hash.includes('error=')) {
  window.history.replaceState(null, '', window.location.pathname);
}
```

**Step 2 - Consistent Keycloak hostname for Docker:**

On macOS with Docker Desktop, use `host.docker.internal` as Keycloak hostname:

```yaml
# docker-compose.yml - Keycloak command
command: |
  start-dev
  --hostname=host.docker.internal
  --hostname-port=${KEYCLOAK_PORT}
```

```bash
# .env - Frontend config
VITE_KEYCLOAK_URL=http://host.docker.internal:${KEYCLOAK_PORT}
```

This ensures:
- Browser can reach Keycloak at `host.docker.internal:${KEYCLOAK_PORT}`
- Engine (inside Docker) can also reach Keycloak at `host.docker.internal:${KEYCLOAK_PORT}`
- Token issuer matches what Engine validates

**Why `localhost` doesn't work:**
- Browser can reach `localhost:${KEYCLOAK_PORT}` ✓
- Engine inside Docker CANNOT reach `localhost:${KEYCLOAK_PORT}` ✗ (localhost = the container itself)
- Token issuer mismatch causes JWKS fetch failures

**Verification**:
```bash
# 1. Check Keycloak issuer is host.docker.internal
curl -sf http://localhost:${KEYCLOAK_PORT}/realms/${REALM}/.well-known/openid-configuration | jq '.issuer'
# Should return: "http://host.docker.internal:${KEYCLOAK_PORT}/realms/${REALM}"

# 2. Get token and test API
TOKEN=$(curl -sf -X POST "http://host.docker.internal:${KEYCLOAK_PORT}/realms/${REALM}/protocol/openid-connect/token" \
  -d "grant_type=password" -d "client_id=${CLIENT_ID}" -d "username={user}" -d "password={pass}" | jq -r '.access_token')
curl -sf -H "Authorization: Bearer $TOKEN" "http://localhost:${ENGINE_PORT}/npl/{package}/{Protocol}/"
# Should return valid JSON, not error
```

**Prevention**:
1. **Always use `host.docker.internal`** for Keycloak hostname on macOS
2. **Never use `check-sso`** with `silentCheckSsoRedirectUri`
3. **Frontend .env MUST match** Keycloak's configured hostname
4. **Test auth flow end-to-end** before declaring infrastructure ready

---

## NPL Party Automation - Users Can't See Resources They Haven't Created

**Date**: 2026-01-29
**Phase**: NPL/Party Automation

**Error Pattern**:
```
User cannot see/query NPL protocols they didn't create
Empty list returned when querying protocols
```

**Context**: User A creates a protocol, User B cannot see it even though both are "members" of the system. The protocol query returns empty results for User B.

**Root Cause**: NPL party automation with `extract` takes the claim value from the CREATOR's token. When User B queries, their claim value doesn't match the stored party claim (which was extracted from User A's token).

For example:
- User A (role: admin) creates protocol with `extract: role` → pMember gets `role: ["admin"]`
- User B (role: user) queries with `role: ["user"]` → doesn't match, can't see protocol

**Resolution**:
1. Use a claim that is IDENTICAL for all users who should have access
2. The `scope` claim works well - all users from the same client have identical scope values ("email profile")
3. Update rules.yml:
```yaml
# Use scope claim - identical for all users of the same app
protocolName:
  pPartyForEveryone:
    extract:
      claims:
        - scope
```

4. Alternatively, use `set` with a fixed value that matches a claim all users have

**Verification**: 
```bash
# Create as user A, query as user B - should return the protocol
TOKEN_A=... && curl -X POST "/npl/.../Protocol/" -H "Authorization: Bearer $TOKEN_A" ...
TOKEN_B=... && curl "/npl/.../Protocol/" -H "Authorization: Bearer $TOKEN_B" | jq '.items | length'
```

**Prevention**:
- For "anyone can view" scenarios, use claims that are identical across all users (like `scope`)
- Don't use `extract: role` if different users have different roles and all should see the same data
- Test with multiple users after setting up party automation

---

## Frontend Fetches API Without Authentication for Unauthenticated Users

**Date**: 2026-01-29
**Phase**: Frontend

**Error Pattern**:
```
Failed to load predictions
Unknown exception: 'No Authorization header found on request'
API returns 401/403 when user is not logged in
```

**Context**: Homepage tries to fetch data from API immediately on load, even when user is not authenticated. Since the API requires Bearer token, the request fails with "No Authorization header found".

**Root Cause**: React Query hooks fetch data on component mount regardless of authentication state. The usePredictions() hook runs immediately, but no token is available for unauthenticated users.

**Resolution**:
1. Add `enabled` parameter to React Query hooks:
```typescript
// hooks/usePredictions.ts
export function usePredictions(enabled: boolean = true) {
  return useQuery({
    queryKey: ['predictions'],
    queryFn: () => api.listPredictions(),
    enabled,  // Only fetch when enabled is true
  })
}
```

2. Only enable fetching when authenticated:
```tsx
// pages/PredictionsPage.tsx
export function PredictionsPage() {
  const { isAuthenticated, login } = useAuth()

  // Only fetch when authenticated
  const { data, isLoading, error } = usePredictions(isAuthenticated)

  // Show welcome screen for unauthenticated users
  if (!isAuthenticated) {
    return (
      <div className="text-center py-12">
        <h1>Welcome to [App Name]</h1>
        <button onClick={login}>Login to Get Started</button>
      </div>
    )
  }

  // ... rest of authenticated view
}
```

**Verification**: Visit app without logging in - should see welcome screen, no API errors

**Prevention**:
1. **All data-fetching pages MUST check authentication first**
2. **React Query hooks should accept `enabled` parameter**
3. **Show meaningful unauthenticated UI** instead of error states
4. **E2E tests MUST include unauthenticated user flow**

**Mandatory Pattern** for pages that require auth:
```tsx
const { isAuthenticated } = useAuth()
const { data } = useQuery({ queryKey: [...], queryFn: ..., enabled: isAuthenticated })

if (!isAuthenticated) {
  return <LoginPrompt />
}
```

---

## Party Automation REQUIRE Fails on Protocol Creation

**Date**: 2026-01-30
**Phase**: NPL / Party Automation

**Error Pattern**:
```
'REQUIRE' rule criteria not met for '{party}'
Unknown exception: ''REQUIRE' rule criteria not met for '{pPartyName}'
```

**Context**: User tries to create a protocol but gets party automation error even though they have the right role for the main action.

**Root Cause**: When a protocol has multiple parties (e.g., `pPartyA, pPartyB, pPartyC`), party automation tries to bind ALL parties at creation time using the current user's token. If any party has a `require` clause that the creating user doesn't satisfy, creation fails.

For example, if `{pOtherParty}` requires `role: {other-role}` but the creating user has `role: {initiator-role}`, the creation fails even though the initiator doesn't need that role to create.

**Resolution**:
1. Only add `require` clauses to parties that MUST be bound at creation time
2. Other parties should just `extract` claims without `require`
3. Authorization for actions should be handled by NPL permissions, not party automation require

**Before (broken)**:
```yaml
{package}.{Protocol}:
  {pInitiator}:
    extract:
      claims:
        - email
        - role
  {pOtherParty}:
    extract:
      claims:
        - email
        - role
    require:
      claims:
        role:
          - {other-role}  # Fails if initiator doesn't have this role!
```

**After (fixed)**:
```yaml
{package}.{Protocol}:
  {pInitiator}:
    extract:
      claims:
        - email
        - role
    require:
      claims:
        role:
          - {initiator-role}  # Only initiator's role required
  {pOtherParty}:
    extract:
      claims:
        - email
        - role
    # No require - actions protected by NPL permission[{pOtherParty}]
```

**Verification**: User with initiator role can create protocol without errors for other parties

**Prevention**:
1. **Only require roles for the party that initiates creation**
2. **Other parties should extract without require** - their actions are protected by NPL `permission[{pParty}]` declarations
3. **Test creation with users who only have the initiator role**

---

## Party Automation "@parties not provided" Error Despite Sending Empty Parties

**Date**: 2026-01-30
**Phase**: NPL / Party Automation

**Error Pattern**:
```
Property '@parties' not provided
Bad Request: @parties not provided in request body
```

**Context**: User sends request with `"@parties": {}` but still gets "not provided" error. All other fields are present.

**Root Cause**: Multiple possible causes:
1. The rules.yml has complex `require` clauses that fail before party extraction
2. The `role` claim extraction might fail because Keycloak stores roles as JSON arrays, not strings
3. Migration.yml not correctly referencing the rules.yml
4. Engine hasn't picked up the latest rules.yml after container restart

**Resolution**:
1. Simplify rules.yml to only extract `email` claim (which is always a simple string):
```yaml
{package}.{Protocol}:
  {pParty}:
    extract:
      claims:
        - email
```

2. Remove any `require` clauses - let NPL `permission[]` blocks handle authorization
3. Ensure migration.yml references rules.yml correctly:
```yaml
changesets:
  - name: 1.0
    changes:
      - migrate:
          sources:
            - npl-1.0
          rules: rules.yml
```

4. Rebuild and restart the engine:
```bash
docker compose down
docker compose up --build -d
```

5. Wait for engine to be healthy before testing

**Verification**:
```bash
# Get token
TOKEN=$(curl -sf -X POST "http://host.docker.internal:${KEYCLOAK_PORT}/realms/${REALM}/protocol/openid-connect/token" \
  -d "grant_type=password" -d "client_id=${CLIENT_ID}" \
  -d "username={user}" -d "password={password}" | jq -r '.access_token')

# Create protocol with empty parties
curl -X POST "http://localhost:${ENGINE_PORT}/npl/{package}/{Protocol}/" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"@parties": {}, "field1": "value1", ...}'

# Should return JSON with "@id" field, not error
```

**Prevention**:
1. **Keep party automation simple** - extract one reliable claim like `email`
2. **Don't use complex `require` clauses** - they can fail unexpectedly
3. **Always rebuild engine container** after rules.yml changes
4. **Test party automation early** - don't wait until all protocols are done

---

## Frontend Forms Must Use Empty @parties with Party Automation

**Date**: 2026-01-31
**Phase**: Frontend / NPL

**Error Pattern**:
```
400 Bad Request
PartyArityRuntimeErrorException: R24: Argument error, expected 1 parties, but got 2
Runtime error: 'R24: Argument error, expected 1 parties, but got 2'
```

**Context**: Frontend form submits data to create a protocol (e.g., Bike, Customer, Reservation), but the API returns 400 Bad Request with party arity error. The error says "expected N parties, but got N+1".

**Root Cause**: Frontend forms were explicitly setting `@parties` with user claims:
```typescript
// WRONG - This conflicts with party automation
await api.createBike({
  name: data.name,
  '@parties': {
    employee: {
      claims: {
        email: [userInfo?.email || 'employee@bikeshop.local'],
      },
    },
  },
});
```

When `rules.yml` has party automation configured, the engine ALSO adds parties from JWT claims. This results in duplicate parties (one from request + one from automation).

**Resolution**:

Update all frontend creation forms to pass empty `@parties`:

```typescript
// CORRECT - Let party automation handle it from JWT
await api.createBike({
  name: data.name,
  bikeType: data.bikeType,
  // ... other fields
  '@parties': {},  // Empty! Party automation uses JWT claims
});
```

**Files typically affected**:
- `frontend/src/components/creation-forms/Add*.tsx`
- `frontend/src/components/creation-forms/Create*.tsx`
- Any component calling `api.create*()` methods

**Quick fix command**:
```bash
# Find all files with explicit @parties
grep -r "'@parties':" frontend/src/components/creation-forms/
# Each should only show: '@parties': {}
```

**Verification**:
1. Submit form to create entity
2. Should succeed without 400 error
3. Check engine logs: `docker compose logs engine --tail=10`
4. Should NOT show PartyArityRuntimeErrorException

**Prevention / Agent Instructions**:
1. **component-builder MUST use `'@parties': {}`** in all creation forms
2. **NEVER extract user claims** from `useAuth()` to populate @parties
3. **Party automation in rules.yml** handles party assignment - frontend just passes empty object
4. **Code review check**: Search for `@parties.*claims` - should return no matches in frontend code

**Related**: See "Party Automation Conflict with Request Parties" for the general API pattern.

---

## Vite Dev Server Ignores Docker Environment Variables

**Date**: 2026-01-31
**Phase**: Frontend / Docker

**Error Pattern**:
```
503 Service Unavailable from API
Failed to retrieve JWKS for http://localhost:${PORT}/realms/...
Frontend uses wrong Keycloak URL despite Docker environment being correct
docker compose exec frontend env | grep VITE shows correct values
But browser still uses localhost instead of keycloak hostname
```

**Context**: Frontend container has correct `VITE_KEYCLOAK_URL` in Docker environment, but the running application still uses `localhost:11000` instead of `keycloak:11000`. Clearing browser cache, incognito mode, and container restarts don't help.

**Root Cause**: **Vite does NOT read environment variables from Docker's `environment:` section or process.env at runtime.** Vite only reads `VITE_*` variables from:
1. `.env` files in the project directory
2. `.env.local`, `.env.development`, `.env.production` files

Docker's `environment:` block sets `process.env` variables, but Vite's `import.meta.env` is populated differently - from `.env` files parsed at dev server startup.

**Resolution**:

Create a `frontend/.env` file with all required Vite variables:

```env
# frontend/.env - REQUIRED for Vite to pick up environment variables
# Docker's environment: section in docker-compose.yml is NOT sufficient!

VITE_KEYCLOAK_URL=http://keycloak:11000
VITE_ENGINE_URL=http://localhost:12001
VITE_NC_KC_REALM=bike-rental
VITE_NC_KC_CLIENT_ID=bike-rental
```

Then restart the frontend container:
```bash
docker compose restart frontend
```

**Verification**:
```bash
# 1. Verify .env file exists
cat frontend/.env | grep VITE_KEYCLOAK_URL
# Should show: VITE_KEYCLOAK_URL=http://keycloak:11000

# 2. Clear browser cache and login
# Should redirect to keycloak:11000, not localhost:11000

# 3. Check engine logs for correct issuer
docker compose logs engine --tail=20 | grep JWKS
# Should NOT show "Failed to retrieve JWKS for http://localhost:11000"
```

**Why Docker Environment Doesn't Work**:
```yaml
# docker-compose.yml - This does NOT work for Vite!
frontend:
  environment:
    VITE_KEYCLOAK_URL: http://keycloak:11000  # Ignored by Vite!
```

Vite's architecture:
- `process.env.VITE_*` → Available in vite.config.ts (server-side)
- `import.meta.env.VITE_*` → Available in client code, populated from .env files only

**Prevention / Agent Instructions**:
1. **ALWAYS create `frontend/.env`** for Vite projects - never rely on Docker environment
2. **frontend-scaffolder MUST create .env file** with all VITE_* variables
3. **docker-compose environment for frontend is informational only** - actual values come from .env
4. **When debugging "wrong URL" issues**, check frontend/.env first, not Docker environment
5. **Add .env to .gitignore** but provide `.env.example` with placeholder values

**Common Mistake**:
```bash
# This shows the Docker environment, NOT what Vite uses:
docker compose exec frontend env | grep VITE
# This can be misleading - the values are correct but Vite ignores them!

# To verify what Vite actually uses, check the .env file:
cat frontend/.env
```

---

# Superseded and complete-solution entries (use main entries first)

**Healer**: Prefer entries in **Recorded Failures** above. Only search this section if no match in the main list. Entries here are either superseded by a better solution or are "complete solution" variants (e.g. platform-specific); the main list may have a more general or up-to-date resolution.

---

## SUPERSEDED: Keycloak Cookie "cookie_not_found" Error - localhost Approach

**Status**: SUPERSEDED by "COMPLETE SOLUTION: Keycloak Auth + Engine JWKS on macOS Docker" (in this section) below.

**Date**: 2026-01-31
**Phase**: Docker / Keycloak / Frontend

**Note**: This entry documents an approach that works for cookies but **fails for Engine JWKS fetch** on macOS Docker Desktop. The `extra_hosts: ["localhost:host-gateway"]` approach does NOT work reliably because Docker adds the entry AFTER the default `127.0.0.1 localhost` entry in /etc/hosts.

**The localhost approach fails because**:
- Browser login works (cookies on localhost domain)
- BUT Engine can't fetch JWKS from localhost:11000 (resolves to container itself)
- `extra_hosts` doesn't override the default localhost entry

**Use the "COMPLETE SOLUTION" entry below in this section instead**, which uses the `keycloak` hostname with /etc/hosts on the host machine.

---

## COMPLETE SOLUTION: Keycloak Auth + Engine JWKS on macOS Docker

**Date**: 2026-01-31
**Phase**: Docker / Keycloak / Frontend / Infrastructure

**Error Pattern**:
```
type="LOGIN_ERROR", error="cookie_not_found"
503 Service Unavailable from API
Failed to retrieve JWKS for http://localhost:${PORT}/realms/...
java.net.ConnectException: Connection refused
```

**Context**: Two related issues that commonly occur together:
1. Browser login fails with "cookie_not_found" error
2. Even after fixing cookies, API returns 503 because engine can't fetch JWKS

**Root Cause**: The fundamental tension between browser requirements and Docker networking:
- **Browser needs**: Same hostname for cookies to work (frontend and Keycloak on same origin)
- **Engine needs**: A way to reach Keycloak's JWKS endpoint from inside Docker
- **localhost problem**: From inside Docker, localhost refers to the container itself, not the host

**THE SOLUTION: Use custom hostname mapped in /etc/hosts**

This approach uses a hostname like `keycloak` that:
1. Resolves to `127.0.0.1` on the macOS host via /etc/hosts (so browser can reach it)
2. Resolves to the Keycloak container via Docker DNS (so engine can reach it)

**Step 1 - Add /etc/hosts entry on macOS:**
```bash
# Add to /etc/hosts on the HOST machine (not in Docker)
echo "127.0.0.1 keycloak" | sudo tee -a /etc/hosts
```

**Step 2 - Configure docker-compose.yml:**
```yaml
services:
  engine:
    # Do NOT use network_mode: host (doesn't work on macOS Docker Desktop)
    ports:
      - "12000:12000"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      ENGINE_DB_URL: "jdbc:postgresql://engine-db:5432/engine"
      # Include all possible issuer URLs
      ENGINE_ALLOWED_ISSUERS: http://keycloak:${KEYCLOAK_PORT}/realms/${REALM},http://localhost:${KEYCLOAK_PORT}/realms/${REALM}

  keycloak:
    command: |
      start-dev
      --hostname-strict=false
      --health-enabled=true
      --http-enabled=true
    environment:
      KC_HTTP_PORT: ${KEYCLOAK_PORT}
      # NO KC_HOSTNAME - Keycloak uses request hostname dynamically
      # Browser accesses keycloak:11000 → issuer = http://keycloak:11000/realms/...
```

**Step 3 - Create frontend/.env file (CRITICAL for Vite):**

**IMPORTANT**: Vite does NOT read environment variables from Docker's `environment:` section. It reads from `.env` files in the project directory. You MUST create `frontend/.env`:

```env
# frontend/.env - This file is REQUIRED for Vite to pick up env vars
VITE_KEYCLOAK_URL=http://keycloak:${KEYCLOAK_PORT}
VITE_ENGINE_URL=http://localhost:${ENGINE_PROXY_PORT}
VITE_NC_KC_REALM=${REALM}
VITE_NC_KC_CLIENT_ID=${CLIENT_ID}
```

Note: The docker-compose `environment:` section for frontend is NOT sufficient - Vite ignores those.

**Why This Works**:
1. Browser on macOS → `keycloak:11000` → resolves via /etc/hosts → `127.0.0.1:11000` → reaches Keycloak container (exposed port)
2. Engine in Docker → `keycloak:11000` → resolves via Docker DNS → Keycloak container
3. Token issuer is `http://keycloak:11000/realms/...` which both browser and engine understand
4. Keycloak sets cookies on `keycloak` domain, browser sends them back to same domain

**Avoiding network_mode: host**:
Don't use `network_mode: host` on macOS Docker Desktop - it makes the container share the Linux VM's network, not the macOS host's network. The engine would bind to ports on the VM, unreachable from macOS.

**Verification**:
```bash
# 1. Verify /etc/hosts has the entry
grep keycloak /etc/hosts
# Should show: 127.0.0.1 keycloak

# 2. Get token using keycloak hostname
TOKEN=$(curl -sf -X POST "http://keycloak:${KEYCLOAK_PORT}/realms/${REALM}/protocol/openid-connect/token" \
  -d "grant_type=password" -d "client_id=${CLIENT_ID}" \
  -d "username={user}" -d "password={pass}" | jq -r '.access_token')

# 3. Test authenticated API call
curl -sf -H "Authorization: Bearer $TOKEN" "http://localhost:${ENGINE_PORT}/actuator/health"
# Should return {"status":"UP",...}

# 4. Test browser login at http://localhost:${FRONTEND_PORT}
# Should redirect to keycloak:11000, login should work without cookie errors
```

**Platform Notes**:
- This solution is specific to **macOS with Docker Desktop**
- On Linux with native Docker, `extra_hosts: ["localhost:host-gateway"]` works correctly
- On Windows with Docker Desktop, similar /etc/hosts approach should work

**Prevention / Agent Instructions**:
1. **Infrastructure setup MUST add /etc/hosts entry** for keycloak hostname
2. **Never use localhost for VITE_KEYCLOAK_URL** - engine won't be able to fetch JWKS
3. **Never use network_mode: host** on macOS - it doesn't work as expected
4. **Gate 1 MUST test authenticated API calls** - health checks alone don't catch JWKS issues
5. **Test browser login explicitly** - API token requests bypass the cookie flow

---

<!-- APPEND NEW FAILURES ABOVE THIS LINE (in Recorded Failures section) -->

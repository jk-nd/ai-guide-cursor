# Cursor agents – NPL build and failure resolution

This project uses **one agent** steered by rules: when the user says X, follow rule Y. There is no Task/spawning; you switch "mode" by following the right rule.

## Commands (user intent → rule)

| User says / wants | Follow rule | Notes |
|-------------------|------------|--------|
| **Full build** ("build the app", "/build-app", "build a complete NPL app") | **supervisor** | Orchestrate phases 0–5; create .gates/ if missing; run verification yourself; on failure follow healer + failure-resolution |
| **Run tests** ("run tests", "/run-tests", "run all tests") | **test-coordinator** | API journey tests (Gate 3) + E2E (Gate 5). Use ${ENGINE_PORT}, ${KEYCLOAK_PORT} from project, not hardcoded ports |
| **NPL check** ("npl check", "validate NPL", "/npl-check") | **npl-syntax** + **npl-permissions** | Run `npl check` or `cd npl && mvn package`; fix errors using npl-syntax rule |
| **New protocol** ("new NPL protocol", "/new-protocol") | **npl-syntax** + **npl-permissions** + **npl-coder** | Create protocol; use npl-syntax and npl-permissions; run npl check after |
| **Plan requirements** ("plan requirements", "/plan-requirements") | **requirements-planner** | Structure into docs/BusinessLogic.md; get user approval |
| **New project** ("new NPL project", "/new-project") | **supervisor** (or **requirements-planner** then workflow) | Same as full build: follow supervisor rule for phase order |
| **Generate API client** ("generate API", "/generate-api") | **frontend-setup** / **frontend-scaffolder** | Verify OpenAPI spec exists; run frontend generate-api; verify generated files |

## When something fails

- **Any build/test/gate failure** → Follow **healer** rule, which uses the **failure-resolution** rule (search `docs/failure-history.md`, apply resolution or diagnose, record new fix with generalization).
- **Phase names** for search/record: Planning, Infrastructure, NPL, API Journey Tests, Frontend Build, Playwright E2E (aligns with supervisor gates and failure-history).

## When editing NPL

- **Editing .npl files** → Rules **npl-syntax** and **npl-permissions** apply (globs). Follow them for syntax and permission blocks.
- **Writing new NPL** → Follow **npl-coder** rule (and npl-syntax, npl-permissions).

## Rule index

| Rule | When to apply |
|------|----------------|
| supervisor | Full build; you orchestrate and verify gates |
| healer | Any failure; you diagnose, search failure-history, apply/record |
| failure-resolution | Procedure for search/apply/record; healer uses this |
| requirements-planner | Plan requirements → BusinessLogic.md |
| validator | Run checkpoints (NPL, API, frontend, E2E) |
| npl-coder | Write NPL code (globs: **/*.npl) |
| npl-architect | Design protocol from requirements |
| npl-syntax | NPL syntax (globs: **/*.npl) |
| npl-permissions | NPL permissions/obligations (globs: **/*.npl) |
| npl-testing | NPL unit tests (globs: **/*.npl) |
| test-coordinator | API journey + E2E tests |
| frontend-scaffolder | Set up frontend project |
| component-builder | Build React components for protocols |
| frontend-setup | Frontend init and Keycloak integration |
| frontend-components | Component patterns |
| keycloak-setup | Keycloak roles and config |
| project-setup | Docker, Makefile, .env |
| party-automation | rules.yml party mapping |
| research-agent | Research patterns and best practices |
| troubleshooting | Common issues and fixes |
| browser-testing | Frontend testing via browser automation (after Gate 4, debugging UI) |

## Phase order (canonical)

0. Planning → requirements-planner → docs/BusinessLogic.md approved  
1. Infrastructure → .gates/1-infrastructure.passed  
2. NPL → .gates/2-npl.passed  
3. API Journey Tests → .gates/3-api-tests.passed  
4. Frontend Build → .gates/4-frontend.passed  
5. Playwright E2E → .gates/5-e2e.passed  
6. Documentation  

Use **placeholders** (e.g. `${KEYCLOAK_PORT}`, `${ENGINE_PORT}`, `${REALM}`) in any examples or verification steps so any NPL app can use this guide; actual values come from the project's .env or README.

## Browser Testing

When allowed, use the **browser-testing** rule to automatically test frontend changes via the `cursor-browser-extension` MCP server. Apply after Gate 4, when fixing frontend bugs, or when debugging UI issues.

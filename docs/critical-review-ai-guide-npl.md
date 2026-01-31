# Critical review: Claude Code agent setup (ai-guide-npl)

This document records findings from a review of the ai-guide-npl `.claude/` setup. Use it when porting to Cursor or when fixing the source repo so the same issues don’t carry over.

---

## 1. Generalization: setup breaks its own rules

**Issue:** Failure-history and healer both say: no app-specific names, no hardcoded ports, use `${VAR}` and placeholders so any NPL app can use the guide.

But the same repo has:

- **Supervisor (Gate 1):** `curl -sf http://localhost:11000/realms/fantasy-bundesliga` and `localhost:12001` → app name and fixed ports.
- **Validator:** `localhost:11000` in health check.
- **Workflow new-project.md:** `http://localhost:11000` for Keycloak.

So the orchestrator and workflow teach the agent to use a concrete app and ports, while healer is told never to record things that way. Any new project that follows supervisor/validator as written will reproduce non-general patterns.

**Recommendation:** Make Gate 1 (and all agent examples) use `${KEYCLOAK_PORT}`, `${ENGINE_PORT}`, `${REALM}` (or equivalent) and generic realm names, and point to env or `rules.yml` for the actual values.

---

## 2. Phase naming: failure-history vs supervisor

**Issue:** Failure-history phases look like: Docker, Keycloak, Playwright, NPL, Frontend, API, plus combinations like “Docker / Infrastructure” or “Testing Strategy (API + E2E)”. Supervisor uses: Planning (0), Infrastructure (1), NPL (2), API Journey Tests (3), Frontend Build (4), Playwright E2E (5).

So:

- “Docker” ≈ “Infrastructure”, but the healer is never told that mapping.
- “API” in failure-history could mean Gate 3 (API journey tests) or “API returns 401” style issues.
- Healer is told to capture “Phase: Which gate/phase failed (NPL, API, Frontend, Playwright)” — a mix of supervisor-style and failure-history-style names.

**Effect:** When healer searches failure-history by “phase”, it may miss entries (e.g. “Docker” vs “Infrastructure”) or get the wrong bucket.

**Recommendation:** Either (a) standardize phase names in failure-history to match supervisor gates (e.g. “Infrastructure”, “API Journey Tests”, “Playwright E2E”), or (b) add a short “Phase mapping” in healer (and optionally in failure-history) so “Gate 1” ↔ “Infrastructure” ↔ “Docker” is explicit.

---

## 3. settings.local.json: security and noise

**Issue:**

- Raw JWTs appear in `permissions.allow` (e.g. `Bash(TOKEN="eyJ...")`). Those tokens are app-specific, expire, and are sensitive. If this is for “allowed command shape”, the pattern should be something like `Bash(TOKEN=*)` or similar, not literal secrets.
- There are fragmentary shell snippets in the allow list: `Bash(do if ...)`, `Bash(then echo ...)`, `Bash(fi:*)`, `Bash(done)`. They look like mistaken copy-paste and don’t form a single valid command. They add noise and make the permission model harder to reason about.

**Recommendation:** Remove literal JWTs and fix or remove the shell-fragment entries; keep only intentional, coherent permission patterns.

---

## 4. test-coordinator: missing frontmatter and phase numbering

**Issue:**

- `test-coordinator.md` has no YAML frontmatter (no name, description, tools, model), unlike other agents. So it’s unclear how the runtime would know its identity and tool set when it’s spawned via Task (e.g. from `/run-tests` or from the supervisor).
- `run-tests.md` says “Phase 4 of the workflow”, but in build-app/supervisor, Phase 4 is Frontend Build; testing is Gate 3 (API) and Gate 5 (E2E). So “Phase 4” is misleading and can cause confusion when correlating with gates or failure-history.

**Recommendation:** Add frontmatter to test-coordinator (aligned with other agents), and fix run-tests wording (e.g. “Testing & validation (Gates 3 and 5)” or “after Frontend build”) so it matches the real phase order.

---

## 5. Healer vs failure-resolution skill: duplication and drift

**Issue:** `healer.md` contains a long “Record New Learning” section with generalization rules, recording template, and “before recording” checklist. `failure-resolution/SKILL.md` teaches the same self-healing loop and how to record in failure-history. So the same rules and process live in two places. If someone updates one (e.g. new generalization rule or template), the other can drift. Healer also does not say “use the failure-resolution skill” or “read SKILL.md”; it only says “read ai-guide/failure-history.md”. So the skill is optional/parallel, not the single source of truth.

**Recommendation:** Either (a) have healer explicitly “use the failure-resolution skill” and trim healer.md to a short role + “follow failure-resolution for search/apply/record”, or (b) keep one place (e.g. skill) as the canonical procedure and healer only references it by name, to avoid duplication and drift.

---

## 6. failure-history.md: findability and lifecycle

**Addressed in this repo:** Index by phase and Index by error pattern added at top; Search tips updated (prefer main list, phase mapping); SUPERSEDED/COMPLETE SOLUTION moved to separate section at end; failure-resolution rule updated to use index and prefer Recorded Failures.

**Issue:**

- **Size:** ~1382 lines, 27+ failure entries. Healer is told to “grep for key phrases” and “look for ## Resolution”. With many similar entries (Keycloak, JWKS, cookies, party automation), grep can return too much or miss the right one if the phrasing differs.
- **Lifecycle:** There are SUPERSEDED and COMPLETE SOLUTION entries (e.g. Keycloak cookie). They’re still in the main body, so healer might hit an outdated resolution first. No clear “preferred” or “deprecated” structure.
- **Structure:** “Search tips” say “match on error codes” and “check the Phase”, but many entries don’t have a single error code, and phase tags are inconsistent (see §2). There’s no index (e.g. by phase or error pattern) to narrow the search.

**Recommendation:** (a) Add a short index at the top (e.g. “## Index by phase” or “## Index by error pattern”) so healer (or a future retrieval step) can narrow by phase first; (b) move SUPERSEDED/COMPLETE SOLUTION into a separate section or file and tell healer to prefer non-superseded entries; (c) consider a small set of canonical “error tags” or codes so phase + tag search is consistent.

---

## 7. Commands: inconsistent spawn wording and hardcoding

**Issue:**

- `build-app.md` is very explicit: “IMMEDIATELY spawn the supervisor agent with the Task tool” and gives the exact Task call.
- `run-tests.md` only says “Spawn test-coordinator agent” and “Spawn appropriate agent to fix” (on issues). It doesn’t say “with the Task tool” or give a Task example, so it’s ambiguous whether the same convention is intended.
- `run-tests.md` also uses hardcoded `localhost:12000` and `localhost:8080` for health checks, again contradicting the “no hardcoded ports” principle from failure-history and healer.

**Recommendation:** Use the same spawn convention as build-app for any command that spawns an agent (e.g. “Spawn test-coordinator with the Task tool” and a minimal example). Replace fixed ports with `${ENGINE_PORT}`, `${KEYCLOAK_PORT}` or equivalent and document where those come from (e.g. .env or project README).

---

## 8. Hooks and gate files

**Issue:** Hooks block Write to `npl/src/**`, `frontend/src/components/**`, and `frontend/e2e/**` until `.gates/1-…`, `.gates/3-…`, `.gates/4-…` exist. The supervisor is supposed to create `.gates/` and the gate files, but there’s no explicit “create `.gates/` at start” step in the command/supervisor flow. If the user runs something that triggers a write before any gate exists, the hook fails; that’s correct behavior, but the error message says “Run: make up” only. Some setups might use `docker compose up` or a different command.

**Recommendation:** (a) In supervisor (or build-app), add an explicit step: “Ensure `.gates/` exists (create if missing).” (b) Optionally make the hook message more generic, e.g. “Gate 1 (Infrastructure) must pass first. Run the infrastructure verification (e.g. make up or project-specific command).”

---

## 9. Skills underused by agents

**Issue:** Only npl-coder and the new-protocol / npl-check commands explicitly reference skills (npl-syntax, npl-permissions). Healer doesn’t reference the failure-resolution skill (see §5). frontend-scaffolder, component-builder, test-coordinator don’t reference frontend-setup, frontend-components, npl-testing, etc. All guidance is in the agent body. So “skills as on-demand guidance” is only partly used; many agents could delegate to a skill for detailed steps (e.g. test-coordinator → npl-testing, frontend agents → frontend-components). That would shorten agent files and make updates easier.

**Recommendation:** Have agents reference the relevant skill by name for detailed procedures; keep agent files as role + “follow skill X for steps”.

---

## 10. Redundancy: workflow vs command

**Issue:** `workflows/new-project.md` describes the full loop (planning → NPL → API tests → frontend → E2E → documentation) in detail. `commands/build-app.md` describes the same flow and says “spawn supervisor; supervisor runs phases 0–5.” So there are two sources of truth for “what phases exist and in what order.” If one is updated (e.g. add a gate, rename a phase), the other can get out of sync. Supervisor and build-app don’t point to the workflow file as the canonical reference.

**Recommendation:** Either (a) make the workflow the single canonical description and have build-app/supervisor say “follow .claude/workflows/new-project.md” for phase order and names, or (b) keep only one place (e.g. supervisor + build-app) and trim the workflow to a high-level diagram plus pointers into the command/agent docs.

---

## Summary table

| Area              | Issue                                                                 | Severity    |
|-------------------|-----------------------------------------------------------------------|-------------|
| Generalization    | Supervisor/validator/workflow use app names and hardcoded ports       | **High**    |
| Phase names       | failure-history vs supervisor phase naming inconsistent               | Medium      |
| settings.local.json | Raw JWTs and shell fragments in allow list                          | **High** (security/noise) |
| test-coordinator  | No frontmatter; run-tests “Phase 4” wrong                             | Medium      |
| Healer vs skill   | Duplication and no explicit “use failure-resolution”                   | Medium      |
| failure-history   | Large, no index, superseded entries in main flow                      | Medium      |
| Commands          | run-tests spawn wording and hardcoded ports                           | Low–Medium  |
| Hooks             | No explicit “create .gates/”; message assumes make up                 | Low         |
| Skills            | Most agents don’t reference skills                                    | Low–Medium  |
| Workflow vs command | Two sources of truth for phase order                               | Low         |

**Overall:** The design (supervisor, gates, healer, failure-history) is strong, but **generalization, phase alignment with failure-history, and settings.local.json** are the most important to fix first; then healer/skill and test-coordinator/run-tests for consistency and maintainability.

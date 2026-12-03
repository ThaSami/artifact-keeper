# Artifact Keeper architecture and extension points relevant to (A) an MCP server surface and (B) LLM-powered features

Scope and method. Codebase research only, no design. Source: the local checkout at `/home/user/artifact-keeper`, code state at commit `2b2fa6fd` (2026-12-03, the last upstream code commit on branch `claude/upbeat-darwin-nkcdwo`; the later commits on that branch add only files under `research_notes/`; workspace version `1.12.4` per `Cargo.toml:6`). All paths below are relative to the repository root; `path:line` is the citation. Nothing was built or run (no `cargo`); counts come from `wc`/`grep`/`find`. "Verified" facts are under **Cited Findings**; anything I reasoned out but did not see stated in code or docs is under **Inferences**.

Headline (verified by search, see the per-question sections): the repository contains **no** MCP *server* implementation for Artifact Keeper itself, **no** LLM/GenAI provider integration, **no** MCP or LLM SDK crate, and **no** plan document for either. The only MCP protocol code is a *client* in the out-of-process `ak-mcp-introspector` worker. The only OAuth-style grant AK issues to third-party clients is the RFC 8628 device grant (off by default).

---

## 1. Request flow and router assembly

### Takeaway
Every HTTP route is assembled in one function, `create_router` (`backend/src/api/routes.rs:39`), then wrapped with CORS, security-header, tracing and two `/mcp/`-specific layers in `main.rs`. A new top-level endpoint has two established mounting spots (a nest inside `/api/v1`, or a sibling of `/v2` in the top-level router), and one SSE precedent to model on (`GET /api/v1/events/stream`). The `/mcp/...` prefix, `/api/v1/mcp...`, and (optionally) host-level `/v0` and `/v0.1` are already taken by the MCP *registry format*.

### Cited Findings

Router assembly
- All routes are built in `create_router(state)`; the OpenAPI doc is built once at the top — `backend/src/api/routes.rs:39-41`.
- Format (package-manager) routers are nested by path prefix in one `format_routes` block (`/general`, `/npm`, `/maven`, `/pypi`, ... `/huggingface`, `/mcp`, `/jetbrains`, `/agentplugins`, ... `/incus`, `/lxc`) — `backend/src/api/routes.rs:79-145`. The MCP registry format is mounted at `handlers::mcp::MOUNT_PREFIX` = `"/mcp"` — `backend/src/api/routes.rs:125`, `backend/src/api/handlers/mcp.rs:37`.
- Layers applied to every format route (innermost to outermost as written): instance upload-quota admission, transfer meter, per-principal in-flight upload cap, and `repo_visibility_middleware` (optional auth + private-repo gating) — `backend/src/api/routes.rs:146-167`; then the configurable upload body limit (`MAX_UPLOAD_SIZE`, default 10 GB, `0` disables) — `backend/src/api/routes.rs:66-68`, `:169-176`.
- WASM-plugin protocol routes are mounted at `/ext` only when `plugins_enabled` — `backend/src/api/routes.rs:70-74`, `:145`.
- Top-level unauthenticated routes: `/health`, `/healthz`, `/ready`, `/readyz`, `/livez`, and `/.well-known/terraform.json` — `backend/src/api/routes.rs:186-199`. Swagger UI + `/api/v1/openapi.json` are mounted only when `ENABLE_SWAGGER=true` — `backend/src/api/routes.rs:178-204`.
- The top-level router then nests `/api/v1` (`api_v1_routes`), merges the device-approval page (`/device`), mounts `/v2/` and `/v2` (OCI), merges `handlers::mcp_edges::public_router()` (the MCP registry's credential exchange `/mcp/{repo}/v0/auth/*`), and merges `format_routes` — `backend/src/api/routes.rs:245-289`.
- `/api/v1` is built by `api_v1_routes` (`backend/src/api/routes.rs:873-1909`). Each feature is a `.nest("/<name>", handlers::<x>::router().layer(<auth middleware>))`; the three auth middlewares used are `auth_middleware` (required), `optional_auth_middleware`, and `admin_middleware` — e.g. `/system` optional (`:1124-1130`), `/events` required (`:1662-1669`), `/admin/*` admin with a 1 MB body cap (`:1594-1647`), `/search` rate-limited + optional (`:1554-1562`).
- The whole `/api/v1` nest ends with a JSON 404 fallback, the CSRF layer for cookie-authenticated mutations, and the general API rate limiter — `backend/src/api/routes.rs:1896-1908`.
- Already-taken MCP-named paths under `/api/v1`: `/api/v1/mcp` (pending-summary, `routes.rs:1772-1780`), `/api/v1/mcp/introspection` (worker job API, `routes.rs:1781-1790`), `/api/v1/admin/mcp/namespace-proofs` (`routes.rs:1624-1628`), plus repo-scoped merges `handlers::mcp_remote::repo_router()` / `mcp_health::repo_router()` under `/api/v1/repositories` (`routes.rs:1315-1318`).
- Optional host-level MCP registry: when `MCP_DEFAULT_REPO` is set, host-root `/v0.1/...` and `/v0/...` are rewritten to `/mcp/{repo}/...` before routing — `backend/src/main.rs:1560-1566`, `backend/src/api/handlers/mcp_edges.rs:325-354`.
- The MCP registry routes live under `/mcp/:repo_key/{v0.1|v0}/...` (`/servers`, `/publish`, `/ping`, `/health`, `/version`, ...) — `backend/src/api/handlers/mcp.rs:38-39`, `:56-98`; `docs/mcp-registry.md:24-40`. The doc states the registry "is not the MCP protocol itself" — `docs/mcp-registry.md:10-15`.

Middleware stack (as coded; later `.layer()` = outer)
- Inside `create_router`, after route assembly: `DefaultBodyLimit::disable()` (`routes.rs:291-295`), quota envelope (`:297-303`), guest-access guard (`:305-334`), setup guard (`:336-337`), demo guard if `DEMO_MODE` (`:339-343`), NUL guard (`:345-353`), DB read retry for bodiless GET/HEAD (`:355-376`), correlation ID (`:378-385`), client-IP context (`:387-401`), DB admission gate (`:403-428`), then the outermost backstop: optional upload-progress deadline, conditional request timeout, global concurrency load-shed (`:430-447`, `:687-709`).
- `main.rs` wraps the result with, in order of application: metrics, CORS, `mcp_surface_guard`, `mcp_cors_preflight`, security headers, HTTP trace layer — `backend/src/main.rs:1437-1558`.
- CORS: same-origin in production unless `CORS_ORIGINS` is set (explicit allowlist, allowed headers `Content-Type`, `Authorization`, `Accept` plus VS Code marketplace headers); development mode allows listed origins and private-network origins with credentials — `backend/src/main.rs:1442-1527`.
- `mcp_surface_guard` re-renders any middleware refusal on a path starting with `/mcp/` as `application/problem+json` with `no-store`; `mcp_cors_preflight` answers `OPTIONS` preflights for `/mcp/` GET routes with `Access-Control-Allow-Origin: *` — `backend/src/api/handlers/mcp.rs:100-136`, `:196-240`; mounted globally at `backend/src/main.rs:1528-1539`.
- Global request timeout: `GLOBAL_REQUEST_TIMEOUT_SECS` default 120, `GLOBAL_MAX_CONCURRENCY` default 512, `0` disables either — `backend/src/config.rs:2431-2432`, `:2874-2875`. The timeout is a hand-rolled middleware that wraps `next.run(req)` in `tokio::time::timeout` and skips "byte transfer" routes — `backend/src/api/routes.rs:649-676`. The byte-transfer exemption list is path-based (OCI blobs/manifests, `/api/v1/uploads`, `/incus/`, `/lxc/`, `/lfs/`, Conan files, repo artifact/download paths, Conda uploads) — `backend/src/api/routes.rs:518-639`.
- The concurrency backstop takes a semaphore permit with `try_acquire_owned()` and sheds with 503 when none is free; health probes bypass — `backend/src/api/routes.rs:474-506`.
- Rate limiting: per-surface `RateLimiter`s keyed per IP / per principal; defaults `RATE_LIMIT_API_PER_MIN=10000`, `RATE_LIMIT_AUTH_PER_MIN=120`, `RATE_LIMIT_SEARCH_PER_MIN=300`, window 60 s — `backend/src/config.rs:2440-2442`, `:2451`, `:2889-2891`, `:2915`; limiter construction `backend/src/api/routes.rs:925-959`; master switch `RATE_LIMIT_ENABLED` — `routes.rs:1008-1015`. (The inline comment at `routes.rs:1904` still says "100 req/min"; the config default is 10000.)
- CSRF contract: a cookie-authenticated state-changing request must carry `X-Requested-With` (or `Sec-Fetch-Site: same-origin`); Bearer/API-token callers are exempt — `backend/src/api/middleware/auth.rs:772-811`, applied to all of `/api/v1` at `routes.rs:1897-1903`.
- Guest-access guard allowlist (reachable without credentials even when guest access is off) is an exact-match list: health paths, `/api/v1/system/config`, `/api/v1/banners`, `/api/v1/webhooks/jwks`, `/v2/token`, `/.well-known/terraform.json`, `/device*`, plus prefixes `/api/v1/auth/` and `/api/v1/setup/` — `backend/src/api/middleware/guest_access.rs:114-163`.
- HTTP serving uses a custom hyper accept loop (HTTP/1 with upgrades and HTTP/2 prior knowledge) with an HTTP/1 header-read timeout — `backend/src/api/serve.rs:1-21`.

Existing streaming / long-lived handlers
- Exactly two server-side SSE handlers exist: `backend/src/api/handlers/events.rs:48` and `backend/src/api/handlers/migration.rs:1592`. The only other `text/event-stream` code is the worker binary's MCP *client* transport (`backend/src/bin/mcp_introspector/http.rs:202`, `:235`). No `WebSocketUpgrade` use was found in `backend/src` (grep for `text/event-stream|response::sse|Sse<|WebSocketUpgrade|KeepAlive`).
- `GET /api/v1/migrations/{id}/stream` is the second SSE precedent: it checks job ownership first, then polls the `migration_jobs` row once per second and emits `connected`, `progress`, `complete` and `error` events with a 15 s keep-alive — `backend/src/api/handlers/migration.rs:1572-1667`. Its nest is behind `admin_middleware` — `backend/src/api/routes.rs:1860-1866`.
- The `/api/v1/events/stream` handler is annotated with `#[utoipa::path]` but deliberately left out of the OpenAPI spec ("no generated-SDK support for text/event-stream; the web UI consumes it via EventSource"); it is the single entry in the `NOT_DOCUMENTED` exemption list of `test_every_annotated_handler_is_in_the_openapi_spec` — `backend/src/api/openapi.rs:1236-1247`.
- `GET /api/v1/events/stream` returns `Sse<impl Stream>` built with `async_stream::stream!`, emits `connected`, `entity.changed`, and `lagged` events, and sets a 15 s keep-alive ping — `backend/src/api/handlers/events.rs:19-78`. It sits behind `auth_middleware` — `backend/src/api/routes.rs:1662-1669`.
- Per-subscriber authorization is re-evaluated in the stream: admins see everything; others see only events of repositories they may read (30 s decision cache), with `actor` stripped; unresolved events are dropped (fail closed) — `backend/src/api/handlers/events.rs:80-176`.
- `async-stream = "0.3"` is already a dependency — `backend/Cargo.toml:155`.

Documentation for "where to add things": new format handler → `formats/` + `api/handlers/` + nest in `format_routes`; new endpoint → `#[utoipa::path]` + `ToSchema` + register in module `XxxApiDoc` + wire in `routes.rs`; new service → `services/` + construct in `main.rs::run_server` + store on `AppState` — `ARCHITECTURE.md:122-135`. `AppState` fields (config, db, storage, plugin_registry, scanner_service, search_service, permission_service, event_bus, ...) — `backend/src/api/mod.rs:188-275`.

### Inferences
- The conditional timeout wraps only `next.run(req).await`, which resolves when the handler returns a `Response` (headers); a streamed SSE body is polled afterwards. So the 120 s global timeout appears to bound time-to-first-response, not SSE stream lifetime, which is consistent with `/api/v1/events/stream` not being on the byte-transfer exemption list. Likewise the concurrency permit (`_permit`) appears to be released when `next.run` returns. Not verified by running the server.
- A JSON-RPC-over-POST endpoint under `/api/v1/...` would automatically inherit: CSRF check for cookie sessions, the `api` rate-limit bucket, the guest-access guard, setup/demo guards, DB admission gate, the 120 s response deadline, and whichever auth middleware its nest uses. A sibling of `/v2` at top level would inherit only the global layers and must bring its own auth and rate limiting (as `/v2` does).
- Any new path beginning `/mcp/` would be caught by the `/:repo_key/...` registry router, `repo_visibility_middleware`, and the two global `/mcp/` response-rewriting middlewares; a path of exactly `/mcp` (no trailing slash/segment) is not matched by the `starts_with("/mcp/")` guards but shares the mount prefix. With `MCP_DEFAULT_REPO` set, `/v0` and `/v0.1` are also occupied.
- Reuse notes (one line each): `events.rs` = model for an SSE response with per-event authorization; `migration.rs::stream_migration_progress` = model for an SSE progress stream over a durable job row; `/api/v1` nest pattern = model for an authenticated JSON endpoint; `guest_access::is_allowlisted` = the single place any new unauthenticated discovery path would have to be added; `is_byte_transfer_path` = the single place a long-running non-streaming route would need exemption.

### Gaps
- Behaviour of SSE behind the documented reverse proxies (Caddy/nginx buffering, idle timeouts) was not examined (`docs/operations/oci-reverse-proxy-timeouts.md` not read).
- I did not confirm at runtime that the global timeout does not cut established SSE streams (static reading only).

---

## 2. Authentication and authorization

### Takeaway
AK has a rich first-party credential model (JWT sessions, scoped API tokens with optional repository restriction, repo tokens, service accounts, CI OIDC exchange, RFC 8628 device grant, SSO as a *client* of OIDC/SAML/LDAP, TOTP, download tickets) and a layered authorization model (token scope ceiling AND repository visibility AND grants). It has **no OAuth 2.x authorization-server surface for third-party clients**: no authorization-code issuance, no dynamic client registration, no `.well-known/oauth-authorization-server` or `oauth-protected-resource` metadata. Scopes are a flat string allowlist defined in one const.

### Cited Findings

Credential types and carriers
- Summary statement: "Supported credential carriers are JWT (login flow, OIDC, SAML), LDAP bind, API keys (`Authorization: Bearer`, `Authorization: ApiKey`, `X-API-Key`, and `X-NuGet-ApiKey` on the NuGet push route only), single-use download tickets, and service-account tokens." — `ARCHITECTURE.md:76-80`.
- Auth-surface asymmetry: `/api/v1/*` accepts API tokens/JWTs only as `Authorization: Bearer`; HTTP Basic there is only a real username:password login. Format endpoints additionally accept Basic with the API token as password — `ARCHITECTURE.md:64-74`, `backend/src/api/openapi.rs:16-30`, `:88-133`.
- Header parsing: `Bearer`, `Token` (Bearer-equivalent), `ApiKey`, `Basic`, and scheme-less single-word (cargo) — `backend/src/api/middleware/auth.rs:568-601`; session cookie name `ak_access_token` — `auth.rs:65`.
- Resolved principal type `AuthExtension { user_id, username, email, is_admin, is_api_token, is_service_account, scopes: Option<Vec<String>>, allowed_repo_ids: AccessScope, iat_ms }`; `Default` is deny-by-default — `backend/src/api/middleware/auth.rs:67-101`.
- JWT: access token 30 min, refresh 7 days by default (`JWT_ACCESS_TOKEN_EXPIRY_MINUTES`, `JWT_REFRESH_TOKEN_EXPIRY_DAYS`) — `backend/src/config.rs:2346-2348`, `:2594-2596`. Claims carry `sub`, `username`, `email`, `is_admin`, `allowed_repo_ids`, `iat`, `iat_ms`, `exp`, `token_type`, `jti`, `family_id` — `backend/src/services/auth_service.rs:212-252`; scopes on JWTs exchanged from an API token — `auth.rs:369-372`. Auth routes: `/api/v1/auth/login`, `/refresh`, `/logout`, `/me`, `/ticket`, `/tokens` — `backend/src/api/handlers/auth.rs:92-169`.
- API tokens: self-service mint at `POST /api/v1/auth/tokens`; token info includes `scopes`, `expires_at`, `last_used_ip`, `last_used_user_agent` — `backend/src/services/token_service.rs:47-83`.
- Repository-scoped tokens: created/revoked by repository admins, restricted to one repository via the `api_token_repositories` join table — `backend/src/api/handlers/repo_tokens.rs:1-6`.
- Service accounts: admin-only management; "machine identities that own API tokens independently of any human user" — `backend/src/api/handlers/service_accounts.rs:1-4`; `users.is_service_account` — `backend/src/models/user.rs:33`; `AuthProvider` enum = `Local | Ldap | Saml | Oidc | Ci` — `backend/src/models/user.rs:11-18`.
- CI OIDC: a CI job exchanges its platform OIDC ID token at `POST /api/v1/auth/ci/token` for a short-lived AK access token for a per-mapping service account; providers and identity mappings are configured via the admin API (`/api/v1/admin/ci-oidc`) — `docs/ci-oidc.md:1-60`, `backend/src/api/handlers/ci_auth.rs:68`, `backend/src/api/routes.rs:1188`, `:1623`. A CI account may not mint its own API tokens — `backend/src/services/token_service.rs:198-237`.
- Device Authorization Grant (RFC 8628): off by default (`DEVICE_AUTH_ENABLED`), endpoints `POST /api/v1/auth/device/code`, `POST /api/v1/auth/device/token`, `GET /device`, `POST /api/v1/auth/device/{verify,approve,deny}` — `docs/device-authorization.md:1-50`, `backend/src/config.rs:647-689`, `backend/src/api/routes.rs:1193-1246`, `:257-264`. "`client_id` is any label ...; there is no client registration, and no client secret" — `docs/device-authorization.md:72-77`. "It is **not** an OpenID Connect device flow: AK publishes no OIDC discovery document and issues no `id_token`" — `docs/device-authorization.md:10-13`. Scopes requested are AK token scopes, default `read:artifacts`; `*` and `admin` are never grantable — `backend/src/api/handlers/device.rs:84`, `:644-648`. Issued tokens are an access token (1800 s) plus rotating refresh token — `docs/device-authorization.md:100-114`. Only an interactive session JWT may approve; API tokens, service accounts, Basic, scoped JWTs are refused — `docs/device-authorization.md:124-137`.
- SSO: AK is an OIDC relying party (authorization-code with PKCE S256 toward the IdP), a SAML SP and an LDAP client — routes `/api/v1/auth/sso/providers`, `/oidc/:id/login`, `/oidc/:id/callback`, `/saml/:id/login`, `/saml/:id/acs`, `/exchange`, `/complete`, `/ldap/:id/login` — `backend/src/api/handlers/sso.rs:51-58`, `:110`; PKCE challenge appended to the IdP authorization URL — `sso.rs:400-405`.
- TOTP second factor: `/api/v1/auth/totp/{verify,enroll/setup,enroll/complete,setup,enable,disable}` — `backend/src/api/handlers/totp.rs:226-236`.
- gRPC: JWT Bearer only, admin-only, plus per-method scope check — `backend/src/grpc/auth_interceptor.rs:1-16`, `:43-50`.

OAuth authorization-server capability (searched, not found)
- Grep of `backend/src` and `docs` for `oauth-authorization-server`, `oauth-protected-resource`, `registration_endpoint`, `dynamic client`, `client_id_metadata`, `resource_metadata` returned no matches.
- The only `.well-known` routes AK *serves* are `/.well-known/terraform.json` (`backend/src/api/routes.rs:196-199`) and the per-repo terraform discovery; other `.well-known` strings are outbound (IdP discovery `oidc_service.rs:230`, `ci_oidc_service.rs:2142`) or the MCP namespace-proof challenge path AK *fetches* (`backend/src/services/mcp_namespace_proofs.rs:27`).
- `grant_type` handling in the tree: outbound `authorization_code` to an IdP (`backend/src/services/oidc_service.rs:326`), the OCI `/v2/token` password/refresh form (`backend/src/api/handlers/oci_v2.rs:424-470`), and the device grant constant `urn:ietf:params:oauth:grant-type:device_code` (`backend/src/api/handlers/device.rs:80-81`).
- `code_challenge`/PKCE appear only in SSO-client code (`sso.rs`, `sso_admin.rs`, `auth_config_service.rs`, `oidc_env_bootstrap.rs`, `main.rs`).

Token scopes (definition and enforcement)
- Canonical list `ALLOWED_SCOPES`: `read:artifacts`, `write:artifacts`, `delete:artifacts`, `promote:artifacts`, `read:repositories`, `write:repositories`, `delete:repositories`, `read:users`, `write:users`, `trigger:sync`, `write:findings`, `mcp:introspect`, `admin`, `*` — `backend/src/services/token_service.rs:90-113`.
- `ADMIN_ONLY_SCOPES` (only an admin may mint): `admin`, `*`, `delete:artifacts`, `delete:repositories`, `promote:artifacts`, `trigger:sync`, `write:users`, `write:findings`, `mcp:introspect` — `token_service.rs:160-170`; enforced by `enforce_admin_only_scopes` — `:179-196`.
- Scope matching `scopes_grant_access`: exact match, or `*`/`admin` wildcard, or bare parent (`write` covers `write:artifacts`); never cross-resource — `token_service.rs:249-279`.
- Enforcement points: `AuthExtension::has_scope` (`None` scopes = unrestricted interactive principal; `Some(list)` = ceiling) — `auth.rs:130-151`; `require_scope` — `:210-219`; `enforce_mint_ceiling` (a credential cannot mint a token broader than itself) — `:221-245`; `mint_repo_ceiling` — `:247-287`; effective admin requires both an admin user and a credential whose scopes grant `admin` — `:289-304`; `require_unscoped_admin` — `:314-330`.
- Example of a dedicated machine scope: the introspection worker API accepts only an API token carrying exactly `mcp:introspect` (a broad `*`/`admin` or interactive credential does not qualify) — `backend/src/api/handlers/mcp_capabilities.rs:48`, `:674-682`; another: findings ingestion requires `write:findings` — `backend/src/api/handlers/security.rs:2026`, `:2288`.
- CI structural gates on this area: `scripts/ci/check-token-mint-surface.sh:1-30` pins the exact set of handlers that call `generate_api_token`; `scripts/ci/check-auth-event-audit.sh:1-26` requires audit calls next to token mint/revoke and federated logins; `scripts/ci/check-no-legacy-admin-scope.sh` guards the wildcard-scope idiom (referenced at `token_service.rs:266-268`).

Permission model
- Repository scope of a credential is `AccessScope::{Admin, Restricted(Vec<Uuid>)}`; an empty allowlist grants nothing — `backend/src/models/access_scope.rs:1-51`.
- The visibility predicate is `is_public OR (in_scope AND (is_admin OR grants))`; `can_access_repo` alone is *not* a visibility check and misuse "has now produced four separate cross-tenant leaks"; the sanctioned helpers are `repositories::require_visible`, `require_repo_id_visible`, `member_read_visibility`, `member_grant_visibility`, `RepositoryService::filter_visible_repo_ids` — `backend/src/api/middleware/auth.rs:163-207`.
- Repository visibility has three states (`public`, `internal`, `private`); it only affects read, never write/delete/admin; a repository-scoped token still confines an `internal` repository — `docs/repository-visibility.md:1-40`.
- `PermissionService`: resolves direct user permissions and transitive group memberships in one query, 30 s in-process cache; `check_permission`, `check_repository_action` (ownership role + fine-grained rules + legacy role assignments), `check_mcp_surface_action`, `check_anonymous_repository_action` — `backend/src/services/permission_service.rs:1-7`, `:407-470`, `:601`.
- Groups, permissions and projects are separate `/api/v1` nests (`/groups`, `/permissions`, `/projects`) — `backend/src/api/routes.rs:1470`, `:1493`, `:1505`.

### Inferences
- A remote MCP client that expects the MCP authorization flow (OAuth 2.1 authorization code + PKCE, authorization-server/protected-resource metadata, optionally dynamic client registration) would find none of it today; the nearest existing pieces are the device grant (token issuance with scope down-selection, approval UI at `/device`, refresh-token families) and the scope/mint-ceiling machinery. Static `Authorization: Bearer <API token>` works on `/api/v1` today with no new code.
- The existing scope vocabulary is resource-action shaped (`read:artifacts`, ...) with one precedent for a dedicated machine-surface scope (`mcp:introspect`); any new scope must be added to `ALLOWED_SCOPES` and classified against `ADMIN_ONLY_SCOPES`, and a new token-minting endpoint would trip the `check-token-mint-surface.sh` and `check-auth-event-audit.sh` pins.
- Reuse notes: `AuthExtension` + `require_visible` = the authorization context any agent-facing tool would evaluate under; `device.rs` = precedent for a spec-shaped OAuth endpoint pair with its own rate-limit buckets; `mcp_capabilities::is_introspector` = precedent for "only this exact scope qualifies".

### Gaps
- I did not read `auth_service.rs` end to end (token hashing, API-token prefix format, the API-token→JWT exchange path) or `docs/api-token-expiration-policy.md`.
- Whether the web UI repository (`artifact-keeper-web`, separate repo per `CLAUDE.md` "Frontend removed") has any consent screen beyond `/device` is outside this checkout.

---

## 3. OpenAPI pipeline, SDKs, and the gRPC surface

### Takeaway
The OpenAPI document is generated from code via utoipa and is extensive: 603 `#[utoipa::path]` annotations in 76 files, 72 per-module docs merged, a test asserting at least 500 documented operations each with an `operationId`. It is exported in CI on release and pushed to a separate `artifact-keeper-api` repo that generates five SDKs. The gRPC surface is small (3 services, 17 RPCs, admin-only, security/SBOM only).

### Cited Findings
- Pipeline description: per-module `#[derive(OpenApi)]` structs → `build_openapi()` merge → served at `/api/v1/openapi.json` and `/swagger-ui` only with `ENABLE_SWAGGER=true` → exported to `openapi.json` in CI on release tags → pushed to the `artifact-keeper-api` repo → five SDK generators (TypeScript, Kotlin, Swift, Rust, Python) → consumed by web, iOS, Android — `ARCHITECTURE.md:137-158`.
- Root doc with info block, 33 declared tags, two security schemes (`bearer_auth`, `basic_auth`) — `backend/src/api/openapi.rs:11-76`, `:86-133`.
- `module_docs()` merge list (72 entries by grep of `::openapi()` between lines 135-320; modules include auth, repositories, artifacts, users, groups, packages, search, builds, promotion, plugins, webhooks, email_subscriptions, signing, security, sbom, attestations, environments, admin, admin_config, analytics, lifecycle, peers, permissions, projects, migration, bundles, sso, device, totp, dependency_track, mcp_remote, mcp_health, mcp_namespace_proofs, mcp_capabilities, tree, quality_gates, approval, age_gate, service_accounts, curation, quarantine, upload, system_config, repo_tokens, smtp, ci_auth, pypi, ...) — `backend/src/api/openapi.rs:135-318`. Merge is first-wins on schema names — `openapi.rs:321-333`.
- Counts measured in source: 603 `#[utoipa::path` occurrences across 76 files under `backend/src`; 47 distinct `tag = "..."` values in handler annotations, largest `admin` (71), `repositories` (58), `peers` (39), `security` (37), `sso` (29), `mcp` (22), `sbom` (20), `auth` (20) (grep on 2026-12-03).
- Invariant tests: `test_openapi_spec_is_valid` asserts ≥200 paths, ≥200 schemas, ≥250 operations and the `bearer_auth` scheme — `backend/src/api/openapi.rs:352-455`; `test_all_openapi_paths_have_handlers` requires every operation to have an `operationId`, a matching scanned handler and matching path-parameter counts, asserts ≥500 documented operations, and probes each against the production router — `openapi.rs:837-896`.
- Export: an `#[ignore]`d test `export_openapi_spec` writes `openapi.json` when `EXPORT_OPENAPI_SPEC` is set — `backend/src/api/openapi.rs:1364-1389`; the workflow `.github/workflows/sync-openapi-spec.yml:1-40`, `:105-125`, `:252-276` exports, lints (Redocly, advisory), pushes to `artifact-keeper/artifact-keeper-api` and tags it, which "triggers the generate.yml workflow which publishes SDKs".
- A further test, `test_every_annotated_handler_is_in_the_openapi_spec`, requires every `#[utoipa::path]`-annotated handler to appear in the spec unless it is on an explicit, reasoned exemption list (currently only the SSE `event_stream` handler) — `backend/src/api/openapi.rs:1236-1247`.
- The spec and Swagger UI are unauthenticated and "together publish the whole API surface map", hence opt-in — `backend/src/api/routes.rs:178-184`.
- The MCP *registry* format ships its own separate OpenAPI YAML (`backend/src/formats/mcp_openapi.yaml`, served at `/mcp/:repo_key/{v}/openapi.yaml` — `backend/src/api/handlers/mcp_edges.rs:44`).
- gRPC: Tonic server on port 9090 (`GRPC_PORT`), three services registered: SBOM, CVE history, security policy — `backend/src/main.rs:1576-1685`. Proto: `SbomService` (9 RPCs), `CveHistoryService` (4), `SecurityPolicyService` (4) — `backend/proto/sbom.proto:8-64`. Other `.proto` files are message-only (Hex registry, Buf BSR) — `backend/build.rs:25-54`. Auth: JWT Bearer, admin-only, per-method scope — `backend/src/grpc/auth_interceptor.rs:1-16`. Reflection off unless `GRPC_REFLECTION_ENABLED` — `backend/src/main.rs:1638-1671`.
- Deps: `utoipa 5`, `utoipa-axum 0.2`, `utoipa-swagger-ui 8`, `tonic 0.14` — `Cargo.toml:206-216`.

### Inferences
- Because every documented operation has an `operationId`, typed request/response schemas (`ToSchema`), a tag and a `security` declaration, the merged spec is a machine-readable inventory from which tool definitions *could* be derived mechanically; the first-wins schema merge and the ≥500-operation breadth mean any derivation would need curation (71 `admin`-tagged operations, destructive verbs, byte-transfer routes).
- The spec is available in-process at startup (`build_openapi()` is called in `create_router` even when Swagger is disabled, `routes.rs:41`), so runtime access does not depend on `ENABLE_SWAGGER`.
- gRPC is not a general management surface (SBOM/CVE/licence policy only) and is admin-only, so it is a poor base for broad agent access.
- Reuse note: `module_docs()` = single registry of documented surface; `test_all_openapi_paths_have_handlers` = existing guarantee that spec and router agree.

### Gaps
- The exact number of paths/operations in the built spec was not computed (requires running the export test); only source-annotation counts and test floors are reported.
- Format (package-manager) endpoints are largely absent from the merged spec list (I saw `pypi`, `rpm`, `conda_warm` but not e.g. npm/maven/oci in the extracted module list); I did not verify each omission individually. Note `ARCHITECTURE.md:141` cites `handlers::npm::NpmApiDoc` as an example, which I did not find in the extracted merge list.
- SDK generators live in the external `artifact-keeper-api` repo and were not inspected.

---

## 4. WASM plugin runtime

### Takeaway
Plugins today are **format handlers only** (metadata parse, validate, index generation, and optionally serving a format's HTTP protocol under `/ext`). The WIT world has exports only and no host imports; the WASI context is stdio-only. A plugin cannot make outbound HTTP calls, read the database, subscribe to events, or act as a scanner/hook.

### Cited Findings
- WIT package `artifact-keeper:format@1.0.0`: interface `handler` (`format-key`, `parse-metadata`, `validate`, `generate-index`); world `format-plugin` exports `handler`; interface `request-handler` (`handle-request(http-request, repo-context, artifacts) -> http-response`); world `format-plugin-v2` exports both. No `import` statements — `backend/src/wit/format-plugin.wit` (131 lines; content listed with comments stripped).
- Runtime: Wasmtime with fuel metering + wall-clock timeout + `StoreLimits` (memory, tables, instances) — `backend/src/services/wasm_runtime.rs:95-116`, `:179-195`, `:295-305`, `:327-328`. WASI context is `WasiCtxBuilder::new().inherit_stdio().build()` — `wasm_runtime.rs:107-108`; the linker adds `wasmtime_wasi::p2` — `wasm_runtime.rs:245-250`. "The WASI context is minimal (inherited stdio only); plugins get no ambient filesystem or network access." — `ARCHITECTURE.md:255-260`.
- Manifest capabilities are exactly `parse_metadata`, `generate_index`, `validate_artifact`, `handle_request` — `backend/src/models/plugin_manifest.rs:55-68`, `backend/src/models/plugin.rs:107-117`.
- The DB enum `PluginType` also lists `StorageBackend`, `Authentication`, `Authorization`, `Webhook`, `Custom` — `backend/src/models/plugin.rs:20-27`; the only non-test uses of those variants found by grep are the string parser in `backend/src/api/handlers/plugins.rs:148-152`.
- Routes: `/api/v1/plugins` (list/get/events; admin: install, uninstall, enable/disable, `install/git`, `install/zip`, `install/local`, reload), `/api/v1/formats` (list/get; admin: enable/disable/test) — `backend/src/api/handlers/plugins.rs:35-81`, mounted only when `plugins_enabled` — `backend/src/api/routes.rs:891-923`. Protocol proxy `/ext/:format_key/:repo_key/*path` — `backend/src/api/handlers/wasm_proxy.rs:1-33`.
- Gating: `PLUGINS_ENABLED` defaults on (opt-out); `PLUGINS_REQUIRE_SIGNED` defaults on and fails closed without a trusted Ed25519 key — `backend/src/config.rs:1261-1289`, `:2683-2691`; `ARCHITECTURE.md:241-269`.
- Deps: `wasmtime 48.0.10` with `component-model` and `async`, `wasmtime-wasi 48.0.10` — `Cargo.toml:195-196`. No `wasmtime-wasi-http` dependency (grep of `Cargo.toml`, `backend/Cargo.toml`).
- Other in-tree extension seams that are *not* WASM: a `Scanner` trait for pluggable vulnerability scanners — `backend/src/services/scanner_service.rs:6822-6846`; HTTP ingestion of findings from an out-of-tree scanner gated by `write:findings` — `backend/src/api/handlers/security.rs:2026`, `:2288`, `backend/src/services/token_service.rs:102-106`; scanner-adapter over HTTP (`TRIVY_ADAPTER_URL`) — `backend/src/config.rs:1109-1122`.

### Inferences
- The plugin system offers no path for a plugin to call an LLM: no host HTTP import, no WASI sockets granted, no `wasi:http`. Extending it would mean a new WIT world/host interface (a contract change), not a configuration change.
- The unused `PluginType` variants look like schema placeholders rather than implemented plugin kinds.
- Reuse notes: the fuel/timeout/memory sandbox is the in-process precedent for running untrusted code; the `write:findings` ingest route and the scanner-adapter are the precedents for "an external process computes something and posts results back".

### Gaps
- `wasm_plugin_service.rs` (3,518 lines) and `plugin_registry.rs` were not read in full; I relied on ARCHITECTURE.md and the WIT/runtime files for the capability boundary.
- Whether `wasmtime_wasi::p2::add_to_linker_async` plus a stdio-only `WasiCtx` leaves any socket capability reachable was not tested; the documentation asserts none.

---

## 5. Events, webhooks, notifications

### Takeaway
There is an in-process `tokio::sync::broadcast` event bus (capacity 1024, lossy for slow subscribers) carrying small `DomainEvent`s, with four kinds of consumer: the SSE stream, the webhook producer (durable outbox in Postgres with retries, backoff, signing), the email dispatcher, and the search indexer. Webhooks expose 13 subscribable event names. The bus itself is at-most-once and per-replica; durability starts only once the webhook producer has written a `webhook_deliveries` row.

### Cited Findings
- `DomainEvent { type, entity_id, repository_id?, actor?, timestamp }` — `backend/src/services/event_bus.rs:5-25`. `EventBus` wraps `broadcast::Sender`; a lagging subscriber gets `RecvError::Lagged` — `event_bus.rs:65-72`; `publish` never waits, `publish_paced` throttles bursts so slow subscribers "(webhook producer, email dispatcher, search indexer)" are not overrun — `event_bus.rs:74-98`, `:122-155`. Capacity 1024 — `backend/src/api/mod.rs:352`, `:408`.
- Event type literals found at emit sites (non-exhaustive, literal grep): `age_gate.approved`, `age_gate.queued`, `artifact.deleted`, `group.created|updated|deleted|member_added|member_removed`, `permission.created|updated|deleted`, `quality_gate.created|updated|deleted`, `repository.created`, `repo.deleted`, `service_account.deleted`, `user.created|updated|deleted`. The webhook map adds `artifact.uploaded` (published by `ArtifactService::finalize_upload`), `repository.deleted`, `build.started|completed|failed`, `age_gate.rejected|reopened` — `backend/src/services/webhook_producer.rs:28-64`.
- Webhook subscribable events (`WebhookEvent::ALL`, 13): `artifact_uploaded`, `artifact_deleted`, `repository_created`, `repository_deleted`, `user_created`, `user_deleted`, `build_started`, `build_completed`, `build_failed`, `age_gate_queued|approved|rejected|reopened` — `backend/src/api/handlers/webhooks.rs:328-373`; unknown names are rejected at create — `webhooks.rs:375-388`.
- Webhook pipeline: producer subscribes to the bus and inserts `webhook_deliveries` rows; a delivery worker (spawned from `scheduler_service`) does the HTTP POST — `backend/src/services/webhook_producer.rs:1-18`. The producer is started only when `WEBHOOKS_V2_PRODUCER_ENABLED=true` (default off) — `backend/src/main.rs:1163-1185`.
- Delivery guarantees (as documented in the unreleased changelog fragment and code comments): wake-on-enqueue, one lane per endpoint, per-webhook advisory lock + `FOR UPDATE SKIP LOCKED` + claim token so each delivery is sent by one owner and in order per endpoint; per-endpoint backoff 30/60/120/300 s; per-delivery `max_attempts`; dead-letter then auto-disable of the webhook — `changes/unreleased/5195-webhook-endpoint-lanes-and-backoff.md:1-14`, `backend/src/api/handlers/webhooks.rs:2002-2020`, `:2335-2493`, `backend/src/services/webhook_notifier.rs:1-12`.
- Signing: `X-Webhook-Signature`; modes `hmac`, `asymmetric` (Ed25519 `v2=<kid>:<sig>`, verified against the public `GET /api/v1/webhooks/jwks`), or `both` — `backend/src/api/handlers/webhooks.rs:460-461`, `:1015-1053`, `:2141`.
- Webhook targets are validated with the webhook SSRF context and sent with a dedicated client — `backend/src/api/validation.rs:201-210`, `backend/src/services/http_client.rs:249-287`.
- Email: `email_dispatcher` subscribes to the bus and matches `email_subscriptions` rows (per event type, optional repository), sends via `SmtpService` with a rate limiter — `backend/src/services/email_dispatcher.rs:1-40`, `:68`.
- Search indexer subscribes to the bus when OpenSearch is configured — `backend/src/main.rs:984`, `backend/src/services/search_indexer.rs:18`.
- SSE consumer: see section 1 (`backend/src/api/handlers/events.rs`).
- "no in-app notifications table ... exists in this codebase today" — `backend/src/services/webhook_notifier.rs:6-8`.

### Inferences
- The bus is in-memory and per-process: an event published on replica A is not seen by subscribers on replica B, and a subscriber that lags past 1024 events loses them. Anything that must not miss events follows the webhook pattern (write a durable row in the subscriber, then process from the table).
- Event payloads are thin (type + ids + actor); a consumer needing content must re-query under its own authorization, as `events.rs::Audience` does.
- Reuse notes: bus subscription = trigger for asynchronous reactions (e.g. "artifact uploaded"); webhook outbox = precedent for durable, retried, signed outbound delivery; `email_subscriptions` = precedent for per-user/per-repo notification preferences.

### Gaps
- I did not enumerate every `emit*` call that uses a non-literal event name, so the emitted-event list is incomplete.
- Default `max_attempts` and the per-delivery retry schedule values were not extracted (see `docs/operations/webhook-delivery.md`, not read).
- Cross-replica fan-out of bus events (if any) was not investigated beyond the in-process channel.

---

## 6. Background work and out-of-process workers

### Takeaway
There are three established patterns: (1) interval jobs spawned from `scheduler_service::spawn_all` with documented multi-replica coordination primitives (`cluster_work`); (2) durable Postgres job queues claimed with `FOR UPDATE SKIP LOCKED` and heartbeated leases (scan queue, sync tasks, webhook deliveries, MCP introspection jobs); (3) a separately built, sandbox-oriented worker binary (`ak-mcp-introspector`) that holds no DB/storage credentials and talks to the backend only over an HTTP claim/complete API with a dedicated token scope.

### Cited Findings
- Scheduler: "Runs periodic tasks: daily metric snapshots, lifecycle policy execution, health monitoring, backup schedule execution, and metric gauge updates" — `backend/src/services/scheduler_service.rs:1-4`; jobs are spawned via `run_on_interval(initial_delay, period, missed_tick_behavior, Job)` — `scheduler_service.rs:1635-1675`; wired at `backend/src/main.rs:1355-1366`.
- Coordination vocabulary for multi-replica deployments: `WorkerIdentity`, `Claimed<T>`, `SchedulerLease` (table `scheduler_leases`), and five named patterns `RowClaimedQueue`, `SingletonLease`, `DueRun`, `StateMachineLease`, `IdempotentDbOnly` ("declare one when adding recurring work") — `backend/src/services/cluster_work.rs:1-28`. Cross-replica advisory lock for single-flight — `backend/src/services/cluster_lock.rs:1-14`.
- Durable scan queue: enqueue/claim/finalize, keeps scanning off the request path, jobs carry a storage reference not bytes — `backend/src/services/scan_queue.rs:1-7`; worker with heartbeaten claims, enabled by `SCAN_QUEUE_ENABLED` (opt-in) and `SCAN_WORKER_ENABLED` (opt-out) so API pods can disable draining — `backend/src/services/scan_worker.rs:1-7`, `backend/src/config.rs:2784-2792`, `backend/src/main.rs:1368-1380`.
- MCP introspection job queue: "The backend never talks to an MCP server. It only records which server versions should be introspected (`mcp_introspection_jobs`) and hands those jobs to the separate `ak-mcp-introspector` worker, which claims them over the HTTP API (`/api/v1/mcp/introspection/jobs/*`) ... and posts the result back"; claims use `FOR UPDATE SKIP LOCKED`, a random per-claim token whose hash is stored, and a lease the reaper returns to `pending`; scheduler steps are DB-only and idempotent — `backend/src/services/mcp_introspection.rs:1-28`. Worker API routes `POST /jobs/claim`, `POST /jobs/:id/complete` with a body cap — `backend/src/api/handlers/mcp_capabilities.rs:94-99`.
- Worker binary: declared as a second `[[bin]]` "so the server process never links the probe or the sandbox runner; it talks to the backend over its HTTP API only. Not built into the backend image." — `backend/Cargo.toml:11-16`. Subcommands `run`, `probe`, `convert`, `push`, `render-sandbox`; authenticates with an API token carrying `mcp:introspect` — `backend/src/bin/mcp_introspector/main.rs:1-23`; "holds no database or storage credentials"; one job at a time — `backend/src/bin/mcp_introspector/worker.rs:1-6`.
- The worker contains an MCP **client**: `server/discover` (protocol `2026-07-28`) with legacy `initialize` fallback (`2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05`), then `tools/list`, `resources/list`, `prompts/list`; never `tools/call`, `resources/read`, `prompts/get`; strict id correlation — `backend/src/bin/mcp_introspector/protocol.rs:1-28`. Streamable-HTTP transport with SSRF guard, no redirects, no proxy env, byte caps, `Mcp-Session-Id` integrity rules — `backend/src/bin/mcp_introspector/http.rs:1-18`. stdio transport (newline-delimited JSON-RPC) — `backend/src/bin/mcp_introspector/stdio.rs:1-8`.
- Sandbox: pluggable `SandboxRunner` (`OciRunner` with gVisor `runsc` by default, or Kata; `ExternalRunner`), install only from AK, no real secrets, per-run internal network, 120 s wall clock — `backend/src/bin/mcp_introspector/sandbox.rs:1-30`; threat model and reference deployment — `docs/security/mcp-sandbox.md:1-40`; deployment assets under `deploy/mcp-introspector/` (compose, k8s, systemd, nginx gateway).
- Other background loops started in `run_server`: MCP remote sync and MCP package resolver (`backend/src/main.rs:1341-1353`), vuln-DB age refresher and conda alias refresher (`:1382-1393`), download-event dispatcher with bounded queue (`:1187-1199`), peer sync worker (`:1399-1400`). Shutdown is one shared `CancellationToken` — `ARCHITECTURE.md:87-92`.
- CPU-bound work in request handlers must be offloaded with `spawn_blocking` plus a size cap — `CONTRIBUTING.md:158-176`.
- A request-spawned write must go through `db_read_retry::spawn_write`/`note_write` (GET-replay invariant) — `ARCHITECTURE.md:302-311`.

### Inferences
- Long-running or slow work (which an LLM call typically is, relative to the 120 s request deadline and the DB admission gate) has a clear in-repo precedent for being taken off the request path: enqueue a row, drain with a claimed worker, expose status via API/SSE.
- The introspector is the template for "untrusted or network-reaching work belongs in a separate binary with a narrow token, not in the server process"; it is also the only place JSON-RPC/MCP wire handling exists, and it is client-side and deliberately read-only.
- Reuse notes: `cluster_work` patterns = how any new recurring job must declare its multi-replica behaviour; `scan_queue` = durable queue template; `/api/v1/mcp/introspection/jobs/*` + `mcp:introspect` = worker-API template.

### Gaps
- The scheduler's full job list (8,661 lines) was not enumerated.
- I did not inspect `.github/workflows/mcp-sandbox.yml` or how the worker image is built/published.

---

## 7. Outbound HTTP: clients, proxies, SSRF, TLS/FIPS

### Takeaway
Outbound HTTP is centralised in `services/http_client.rs`, which hands out `reqwest` builders per **trust class** (upstream, webhook, SSO, trusted-internal), each wired with an SSRF-guarding DNS resolver, an SSRF-checking redirect policy, environment-proxy guarding, a default User-Agent and custom-CA support. There is no generic egress hostname allowlist; the controls are private-range blocking with opt-in CIDR allowlists, per-repository egress proxy settings, and a clippy ban on whole-body buffering. TLS is rustls with the `ring` provider installed explicitly; a FIPS/PQC rollout (epic #6728) is in progress and pins current behaviour with a regression harness.

### Cited Findings
- Module contract: "All code that creates a `reqwest::Client` should call `default_client` ... or `base_client_builder` ... This ensures that custom CA certificates (configured via `CUSTOM_CA_CERT_PATH`) are loaded consistently" — `backend/src/services/http_client.rs:1-7`; CA loading — `http_client.rs:505-517`.
- Default User-Agent `artifact-keeper/<version>` on every outbound client — `http_client.rs:21-35`.
- Builders by trust class: `base_client_builder` (upstream, fail-closed) — `:112-136`; `base_client_builder_without_env_proxy` — `:138-143`; `internal_service_client_builder` for operator-configured endpoints (scanner-adapter, Dependency-Track, OpenSCAP): private ranges allowed, metadata/loopback/link-local still blocked, "must ONLY be used for URLs that come from server configuration" — `:218-247`; `webhook_client_builder` — `:249-275`; `sso_client_builder` with 10 s connect / 30 s total timeouts — `:289-339`.
- Response-size caps for JSON from external services: `MAX_OIDC_RESPONSE_BYTES = 512 KiB`, `read_json_capped`, `read_body_capped` — `http_client.rs:354-382`.
- Upstream clients disable gzip/brotli/deflate/zstd auto-decoding and send `Accept-Encoding: identity` (feature unification with the `opensearch` crate would otherwise enable gzip on every client) — `http_client.rs:158-215`.
- Trust-class enum `OutboundUrlContext { Upstream, Webhook, SsoDiscovery, TrustedInternal }` and validators `validate_outbound_url`, `validate_outbound_webhook_url`, `validate_outbound_sso_url`, `validate_outbound_internal_url`, `validate_outbound_ldap_url` — `backend/src/api/validation.rs:130-154`, `:185-266`. Operator relaxations: `UPSTREAM_ALLOW_PRIVATE_IPS`, `WEBHOOK_ALLOW_PRIVATE_IPS`, `SSO_ALLOW_PRIVATE_IPS`, and the shared positive allowlist `AK_SSRF_ALLOW_PRIVATE_CIDRS`; cloud-metadata, loopback, link-local stay blocked — `validation.rs:119-129`, `backend/src/main.rs:404-441`.
- Connect-time DNS guard (`SsrfGuardResolver`, resolve-then-check, per-class resolvers) — `backend/src/services/ssrf_dns.rs:43`, `:215-264`; SSRF refusal phrases — `backend/src/services/ssrf_refusal.rs:25-42`.
- Environment proxy: `HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY`/`NO_PROXY` are honoured, logged once with credentials redacted; each proxied destination is resolved and checked first; `AK_UPSTREAM_ENV_PROXY=ignore` keeps upstream fetches off the proxy — `http_client.rs:37-110`, `backend/src/services/env_proxy_guard.rs:52-67`.
- Per-repository egress proxy (`inherit`/`direct`/`explicit` with `proxy_url`, `no_proxy`), stored in `repository_config`, credentials encrypted at rest and redacted — `backend/src/services/egress_proxy.rs:53-61`, `:88`, `:426-434`, `docs/air-gapped.md:358-376`.
- Upstream-fetch audit: with `AUDIT_UPSTREAM_FETCHES=all`, every request the proxy service sends upstream writes an `UPSTREAM_FETCHED` audit entry; requests made outside the proxy service are not recorded — `docs/air-gapped.md:697-714`; enum `UpstreamFetchAuditMode` — `backend/src/config.rs:987`.
- Streaming invariant: clippy `disallowed-methods` bans `reqwest::Response::bytes`, `axum::extract::multipart::Field::bytes`, `axum::body::to_bytes`; legitimate sites carry `// STREAMING-EXEMPT:` and are enumerated in `backend/tests/streaming_invariant.rs` — `.clippy.toml:14-27`, `ARCHITECTURE.md:281-286`.
- TLS provider: `rustls::crypto::ring::default_provider().install_default()` at startup, "Required by rustls 0.23+ when multiple providers (ring, aws-lc-rs) are compiled in via transitive dependencies (object_store, reqwest, sqlx)" — `backend/src/main.rs:110-117`. Deps: `rustls 0.23` with `ring` — `backend/Cargo.toml:103`; `aws-lc-rs 1.18` — `backend/Cargo.toml:80`; `jsonwebtoken` with `aws_lc_rs` — `Cargo.toml:100`; `reqwest 0.13` with `json`, `stream`, `form` — `Cargo.toml:180`; `native-tls` and `lettre` with `tokio1-native-tls` also present — `backend/Cargo.toml:223`, `Cargo.toml:230`.
- FIPS/PQC rollout: crypto regression harness "#6729, step A1 of the FIPS/PQC rollout, epic #6728"; later steps "B: PBKDF2 verifier, C: runtime provider switch and opt-in post-quantum key exchange, D: the FIPS preview build"; tests pin the installed provider (ring), its exact key-exchange groups and cipher suites, and do loopback handshakes "from the reqwest and Redis clients, as the backend builds them"; a dependency-graph check lives in `scripts/ci/crypto-provider-graph.py` — `backend/src/crypto_regression_tests.rs:1-21`, `:33-72`. Step B shipped as an unreleased fragment — `changes/unreleased/6730-pbkdf2-read-only-verifier.md`. Latest commits: `2b2fa6fd test(crypto): blocking regression harness for the TLS provider and FIPS work (#6751)`, `75018a86 feat(auth): verify PBKDF2 password hashes read-only in every build (#6742)` (`git log`).
- Existing outbound integrations that follow these rules: OIDC/SAML/LDAP IdPs, webhooks, SMTP, remote-repo upstreams, peers, OpenSearch, scanner-adapter/Trivy, Dependency-Track, OpenSCAP, OSV/GitHub advisories, OTLP — `docs/air-gapped.md:575-588`.

### Inferences
- An outbound call to a model provider would be a new destination class. If the endpoint URL is operator configuration (env or admin setting) it resembles the `TrustedInternal`/SSO pattern (private addresses plausible for a self-hosted model server, hard-blocks kept); if any part of the URL were user-influenced it would have to use the fail-closed `Upstream` class. Either way the established expectations are: build the client from `http_client.rs` (custom CA, UA, env-proxy guard, SSRF resolver and redirect policy), set explicit connect/total timeouts (as `sso_client_builder` does), cap response sizes or stream (clippy gate), and not introduce a second TLS stack or crypto provider that would alter the pinned provider graph during the FIPS work.
- A provider SDK crate that bundles its own `reqwest`/TLS configuration would bypass these builders and likely trip `scripts/ci/crypto-provider-graph.py`; no such crate is present today (grep for `openai|anthropic|llm|ollama|rmcp` in manifests and lockfile returned only the `ak-mcp-introspector` bin name).
- Prompt/response content sent to an external provider would also be an information-egress question that the current SSRF controls do not address (they govern *where* connections go, not *what* is sent).
- Reuse notes: `sso_client_builder` = closest template for "operator-configured external HTTPS API with timeouts and capped JSON"; `internal_service_client_builder` = template for an in-cluster endpoint; `UPSTREAM_FETCHED` audit = precedent for recording outbound contact.

### Gaps
- I did not read `scripts/ci/crypto-provider-graph.py`, so the exact dependency-graph rule (which crates/features are allowed) is unverified.
- No generic "egress allowlist of hostnames" was found, but I did not exhaustively read `validation.rs` (2,867 lines) or `upstream_limits.rs`.
- Whether streaming *response* bodies from an external API (e.g. SSE from a provider) have any existing helper beyond `bytes_stream()` usage in proxy code was not investigated.

---

## 8. Configuration and feature gating

### Takeaway
Configuration has four tiers: a large env-driven `Config` struct (the default for instance-level switches), DB-backed key/value settings (`system_settings`, plus dedicated tables such as `telemetry_settings`), per-repository key/value settings (`repository_config`, used heavily by the MCP registry with instance-level locks), and a config-as-code export/plan/apply document that currently covers repositories only. Cargo features are used only for allocator/profiling/test-shards, not for product features. Optional subsystems are gated by env flags with an explicit opt-in or opt-out helper, and most integrations that reach out are off or unconfigured by default.

### Cited Findings
- `Config` struct and `Config::from_env()` — `backend/src/config.rs:1009`, `:2554`; helpers `env_parse` (`:156`), `parse_opt_in_flag` (`:510`), `parse_opt_out_flag` (`:523`); a custom `Debug` listing each field as `show` or `redact` — `config.rs:2196-2262`. Secrets also accept `<NAME>_FILE` — `docs/operations/file-based-secrets.md:1-30`.
- Examples of gating (default → switch): Swagger/OpenAPI off → `ENABLE_SWAGGER` (`config.rs:1255-1260`, `:2679`); gRPC reflection off → `GRPC_REFLECTION_ENABLED` (`:2672`); WASM plugins on → `PLUGINS_ENABLED=false` (`:1261-1264`, `:2683`); plugin signing required on (`:1275-1285`, `:2691`); device grant off → `DEVICE_AUTH_ENABLED` (`:647-649`); OpenSearch unset → `OPENSEARCH_URL` (`:2625`, graceful fallback `backend/src/main.rs:322-400`); scanner-adapter unset → `TRIVY_ADAPTER_URL` (`:1109-1122`, `:2608`); Dependency-Track off → `DEPENDENCY_TRACK_ENABLED` ("When `false` (the default), no part of the backend will contact Dependency-Track", `:1334-1343`, `:2728`); scan queue off → `SCAN_QUEUE_ENABLED` (`:2784`); demo mode off → `DEMO_MODE` (`:2641`); webhook producer off → `WEBHOOKS_V2_PRODUCER_ENABLED` (`backend/src/main.rs:1163-1185`); npm upstream feed off (`docs/air-gapped.md:579`); OTel only when `OTEL_EXPORTER_OTLP_ENDPOINT` is set (`config.rs:1345`).
- Optional services are `Option<Arc<...>>` on `AppState` (plugin_registry, wasm_plugin_service, scanner_service, search_service, dependency_track, quality_check_service, proxy_service, smtp_service, age_gate_service) — `backend/src/api/mod.rs:198-208`.
- Feature discovery for frontends: `GET /api/v1/system/config` is public but security-posture fields are redacted for non-admins — `backend/src/api/routes.rs:1116-1130`; it reports e.g. `auth.device_authorization_enabled` — `docs/device-authorization.md:37-38`.
- DB-backed settings: table `system_settings(key, value JSONB, description, is_sensitive, updated_by, ...)` — `backend/migrations/012_system_settings.sql:1-10`. Admin API `GET/POST /api/v1/admin/settings` (writable: audit/backup/build retention, stale-peer threshold; each change writes a `SETTING_CHANGED` audit row) — `docs/operations/system-settings.md:1-45`; `PATCH /api/v1/admin/settings/system` for runtime switches such as `upstream_jobs_paused` and `guest_access_enabled` — `docs/air-gapped.md:556-572`, `docs/operations/system-settings.md:34-36`. Env can pin a DB setting (e.g. `UPSTREAM_JOBS_PAUSED=true` "pins the switch on") — `backend/src/services/upstream_pause.rs:5-9`.
- Telemetry settings table and defaults: `telemetry_settings` keys `telemetry_enabled`, `telemetry_review_before_send`, `telemetry_scrub_level`, `telemetry_include_logs`; defaults `enabled: false`, `review_before_send: true`, `scrub_level: "standard"`, `include_logs: false` — `backend/src/services/crash_reporting_service.rs:82-96`, `:294-335`, `:371-387`. Service doc: "Opt-in crash reporting and telemetry service ... All reports are PII-scrubbed ... Strictly opt-in: disabled by default, requires explicit admin toggle." — `crash_reporting_service.rs:1-5`. Admin routes `/api/v1/admin/telemetry/{settings,crashes,crashes/pending,crashes/:id,crashes/submit}` — `backend/src/api/handlers/telemetry.rs:41-48`. "Crash reporting is opt-in and off by default ... The backend has no update check." — `docs/air-gapped.md:590-591`.
- Per-repository settings: table `repository_config(repository_id, key, value TEXT)` and `plugin_config(plugin_id, key, value)` — `backend/migrations/017_plugin_config_and_repo_config.sql:1-21`. MCP registry settings are each "one `repository_config` key of the same name", flattened into repository create/update requests; 13 keys (`mcp_server_deny`, `mcp_remote_posture`, `mcp_probe_remotes`, `mcp_sandbox_introspection`, ...), with **instance locks** (`mcp_remote_posture_locked`, `mcp_probe_remotes_locked`) only an instance admin can write — `backend/src/services/mcp_settings.rs:1-16`, `:26-69`.
- Config-as-code (#5292): `GET /api/v1/admin/config/export`, plus plan/apply; "This first version covers **repositories and their per-repository settings**"; every credential is replaced by a `secret_ref` placeholder; export reads each setting through the handler behind its own GET route — `docs/config-as-code.md:1-32`, `backend/src/services/config_document.rs:1-14`, mounted at `backend/src/api/routes.rs:1640-1641`.
- Credentials at rest: AES-256-GCM with HKDF-SHA256 key derivation (`CredentialEncryption`) — `backend/src/services/encryption.rs:1-8`, `:59-120`; dedicated key env vars exist per area (`SSO_ENCRYPTION_KEY`, `MIGRATION_ENCRYPTION_KEY`, `AK_WEBHOOK_SECRET_KEY`) — `docs/operations/file-based-secrets.md:16-27`.
- Cargo features: `vendored-openssl`, `jemalloc`, `mimalloc`, `profiling`, and six `test-shard-*` features that "gate TEST code only" — `backend/Cargo.toml:24-44`. No product-feature cargo flags exist.
- SSO can be bootstrapped from env at startup (OIDC/LDAP env bootstrap services) — `ARCHITECTURE.md:87-90`, `backend/src/services/oidc_env_bootstrap.rs`, `backend/src/services/ldap_env_bootstrap.rs` (file names).

### Inferences
- The house pattern for a new optional, outbound-reaching subsystem is: env flag via `parse_opt_in_flag` (default off), `Option<Arc<Service>>` on `AppState`, routes left unregistered or answering 404 when disabled (as `/plugins`, `/device`, Swagger do), state surfaced in `/api/v1/system/config`, secrets via env with `_FILE` support or encrypted DB columns, and admin-changeable runtime knobs in `system_settings` with `SETTING_CHANGED` audit rows.
- Per-repository opt-in with an instance-admin lock (the `mcp_*_locked` keys) is the precedent for "repository admins may enable X unless the instance admin forbids it".
- Product features are not compiled out with cargo features anywhere, so "build without it" would be a new convention.
- Reuse notes: `mcp_settings.rs` = template for validated per-repo keys + locks; `upstream_pause.rs` = template for an env-pinnable runtime switch; `crash_reporting_service` = the stated opt-in/PII-scrub posture for anything that sends data off-instance.

### Gaps
- I did not enumerate all `Config` fields (struct spans `config.rs:1009-2325`).
- Which settings `PATCH /api/v1/admin/settings/system` accepts in full was not extracted from `handlers/admin.rs`.
- Where crash reports are actually submitted (destination host, client used) was not traced; only the settings and admin routes were read.

---

## 9. Air-gapped / disconnected operation

### Takeaway
Disconnected operation is a first-class, documented and partly test-enforced deployment mode: there is a single switch that pauses scheduled outbound jobs, a cache-only mode for remotes, a table of every background job that reaches out with how to turn each off, and a verification checklist ("prove that nothing leaves the network"). Any feature that depends on a hosted model endpoint would be unavailable in that mode unless it can target an in-enclave endpoint, and any scheduled outbound job is expected to honour the pause switch.

### Cited Findings
- Purpose: "what a disconnected Artifact Keeper install needs: ... which settings keep it from reaching out, which background jobs still try, and how to prove that nothing leaves the network" — `docs/air-gapped.md:1-7`. Topologies: seed-then-disconnect, low-side/high-side peer pair, bundles (planned, #2464) — `docs/air-gapped.md:13-22`.
- One switch: `UPSTREAM_JOBS_PAUSED=true` (env, pins on) or `PATCH /api/v1/admin/settings/system {"upstream_jobs_paused": true}`; pauses curation sync and popularity lookups, environment advisory re-evaluation (OSV), npm change feed, peer replication transfers and mirror passes, Remote MCP registry sync; request-time proxy fetches are out of scope — `docs/air-gapped.md:552-573`.
- Code contract: "Every scheduled upstream job holds an `UpstreamPauseGate` and asks it at the top of each tick, before any network work ... A new scheduled upstream job adds its name to `PAUSABLE_JOBS` and calls the gate; the structural test at the bottom of this file fails when a listed job's loop no longer does." — `backend/src/services/upstream_pause.rs:1-19`, job names `:29-44`.
- Per-job table of outbound contacts (npm feed `replicate.npmjs.com`, curation sync, `pypistats.org`/`api.npmjs.org`, `api.osv.dev`/`api.github.com`, peers, "Webhooks, SMTP, LDAP, OIDC, tracing: Whatever you configured ... Point them at services inside the enclave, or leave them unset", MCP Remote sync) — `docs/air-gapped.md:575-588`.
- Scanners in an enclave (grype in the backend image, trivy server, scanner-adapter, OSV, DB age) — `docs/air-gapped.md:382-550` (section headings).
- Internal upstreams on private addresses require `AK_SSRF_ALLOW_PRIVATE_CIDRS` (preferred) or `UPSTREAM_ALLOW_PRIVATE_IPS`; metadata/loopback/link-local stay blocked — `docs/air-gapped.md:349-356`.
- Verification checklist (internal Docker network with no gateway, quiet egress-proxy ledger, `UPSTREAM_FETCHED` audit, cache-hit metrics, paused jobs, scanner readiness) — `docs/air-gapped.md:676-741`.
- The guide is linted against the code: a test asserts the air-gapped guide names only env vars and routes that exist (client-tool vars such as `HF_ENDPOINT` are an explicit allowlist) — `backend/src/api/openapi.rs:1391-1398`, `:1487-1527`.
- README positions air-gapped deployment as a documented capability — `README.md:305`.
- Related formats already aimed at AI workflows in enclaves: Hugging Face proxy/cache (`README.md:303`), MCP registry (`README.md:302`), Agent Plugins repositories for "AI coding-agent plugin bundles (Claude Code, Cursor, Codex, GitHub Copilot / VS Code ...)" — `docs/agent-plugins.md:1-8`.

### Inferences
- A feature that calls a *hosted* model API cannot function on a sealed instance; to fit the documented model it would need to (a) be off by default, (b) be configurable to an in-enclave endpoint (the doc's standing advice for every configured integration), (c) register any scheduled job in `PAUSABLE_JOBS`, and (d) appear in the "background jobs that reach out" table, which the doc-lint test ties to real env vars and routes.
- An MCP *server* surface on AK is inbound-only and has no inherent air-gap conflict; it would simply serve agents inside the enclave.
- The existing Hugging Face and MCP-registry formats mean AK already stores model artifacts and MCP server catalogs locally, which is contextually relevant to enclave AI use, but neither involves AK running inference.

### Gaps
- `docs/operations/disconnected-operation.md` (the full job list, including jobs the switch does *not* pause) was only skimmed (lines 14-19).
- I did not check how request-time (non-scheduled) outbound calls other than proxy fetches are expected to behave when paused; the doc says request-time proxy fetches are governed by cache-only mode instead.

---

## 10. Audit and attribution

### Takeaway
Audit is a typed, DB-backed log (`audit_log`) with an optional structured NDJSON export stream. Rows are attributed to `user_id` (nullable), with verified client IP and correlation ID; the export envelope has `actor.type` ∈ `system | user | anonymous`, plus a reserved-but-unemitted `service_account`. There is **no** actor type for an AI agent and emitters "do not currently carry principal kind"; the nearest discriminators today are the user's `is_service_account` flag, the API-token id recorded per request (used in some events), and the token's stored last-used user agent.

### Cited Findings
- `AuditAction` enum spans `backend/src/services/audit_service.rs:14-354` (about 139 variants by line count). `AuditEntry` fields: `event_id`, `user_id: Option<Uuid>`, `action`, `resource_type`, `resource_id`, `resource_name` (export only), `details: Option<Value>`, `ip_address`, `correlation_id`, `actor_name` (export only), `outcome_override` — `audit_service.rs:557-579`; builder methods `details`, `system_actor(label)`, `with_request_client_ip`, `actor_name`, `details_typed` — `:782-885`. Stored row shape — `:1512-1522`.
- Export stream: opt-in `AUDIT_STREAM=stdout` emits each audit record as NDJSON conforming to `backend/schemas/audit-event.v1.schema.json`; envelope fields `schema_version`, `category: "audit"`, `event_id`, `timestamp`, `action`, `outcome` (`success|failure|denied`), `actor {id,name,type}`, `source_ip`, `resource`, `correlation_id`, `details` — `docs/audit-events.md:1-53`.
- Actor types: "`actor.type` is one of `system`, `user`, `anonymous`, or the reserved `service_account` (not yet emitted)" — `docs/audit-events.md:63-69`; enum `ActorType { System, User, Anonymous, ServiceAccount /* reserved, #[allow(dead_code)] */ }` with the note "emitters do not currently carry principal kind" — `backend/src/services/audit_export.rs:241-259`.
- `source_ip` is the verified client address for request-time actions and `null` for background jobs — `docs/audit-events.md:55-61`.
- API-token attribution exists at request scope: `record_api_token(token_id)` is called by `AuthService::validate_api_token` on every surface that accepts an API token, readable via `recorded_api_token()` — `backend/src/api/middleware/request_span.rs:133-149`; used e.g. in `PROXY_SCAN_BLOCKED` details (`"api_token_id"`) "so two tokens of one user are told apart" — `backend/src/services/audit_service.rs:1752-1793`, `:1900-1913`. Token mint/revoke audit helpers carry `token_id`, `token_name`, `surface` — `audit_service.rs:1418-1451`.
- Login events record an `auth_method` (e.g. `federated`, `device_flow`) in details — `audit_service.rs:236`, `:1400`.
- Tokens store `last_used_ip` and `last_used_user_agent` — `backend/src/services/token_service.rs:57-60`, `:80-81`.
- Settings changes are audited (`SETTING_CHANGED` with old/new values) — `docs/operations/system-settings.md:38-43`.
- Retention: `audit_retention_days` (hourly job) — `docs/operations/system-settings.md:11`.
- Admin read API `GET /api/v1/admin/audit` with `action`/`from` filters — `docs/air-gapped.md:703-706`.
- CI gate requiring audit calls on auth/token paths — `scripts/ci/check-auth-event-audit.sh:1-26`.
- Domain events on the bus carry `actor: Option<String>` (username) only — `backend/src/services/event_bus.rs:21-22`.

### Inferences
- Today an action taken by an AI agent using a human's session or API token is indistinguishable in `audit_log` from the human acting (same `user_id`), except indirectly via `api_token_id` where an event records it. An agent using a dedicated service account is attributable by account but its `actor.type` would still export as `user` because `service_account` is not emitted.
- Distinguishing agents would need at least one of: emitting the reserved `service_account` type, adding an actor/principal kind, or consistently recording `api_token_id`/client identity in `details`; the envelope has a `schema_version` that is "bumped only on a breaking change", so additive `details` fields are the low-friction route.
- Reuse notes: `AuditEntry` builder + `BlockPrincipal::current()` = existing way to capture user, token id, IP and correlation id for a request; `UPSTREAM_FETCHED` = precedent for auditing outbound contact attributed to the triggering request.

### Gaps
- I did not read `backend/schemas/audit-event.v1.schema.json` or the typed `details` catalogue.
- I did not check how many audit events actually include `api_token_id` (only the proxy-scan-block and token lifecycle paths were seen).

---

## 11. Engineering constraints for any new subsystem

### Takeaway
The bar is high and largely mechanised: formatting, clippy with `-D warnings` (including the streaming ban), a 70% new-code coverage rule and 3% duplication rule, linked issue, changelog fragment, OpenAPI registration, online-migration safety scan, test-shard assignment, token-mint and audit pins, and (for bug fixes/behaviour changes) proofs in a separate test repo. Several documents disagree on details (see "Conflicts").

### Cited Findings

CI gates
- Project instructions: `cargo fmt --check`; `cargo clippy --workspace --all-targets -- -D warnings`; `cargo test --workspace --lib`; coverage ≥70% on new/changed lines; duplication ≤3% on changed files (jscpd); never `--admin` merge; never push to main; PR template required; no AI co-author lines or "Generated with" attribution — `CLAUDE.md` ("Merge Requirements", "Pre-push Quality Checklist", "Other Git Rules").
- CONTRIBUTING gate table: formatting, clippy, unique migration slots, unit tests via `cargo nextest` in shards, shell tests, coverage floor ("50% of lines ... PRs only, advisory"), new-code coverage ≥70% (skipped under 10 new lines), duplication ≤3% (`jscpd --min-lines 10 --threshold 3 --format rust`), integration tests, smoke E2E, `cargo audit`, linked issue (`Closes #N`), E2E proof (advisory), gate test for `behaviour-change` PRs (blocking), changelog fragment validation, CodeQL — `CONTRIBUTING.md:73-100`.
- Coverage policy file: `mode: "shadow"`, `enforce_after: "2026-10-08"`, `floor_percent: 76.0`, `newcode_percent: 70`, `newcode_min_lines: 10` — `.github/coverage-gate.json:4-10`; `shadow` "never blocks", `enforce` blocks unless exempt — `scripts/ci/coverage-gate-decision.sh:13-24`; "jscpd stays advisory" — `.github/workflows/ci.yml:2986-2993`. Per-format handler files are deliberately excluded from the duplication gate — `.jscpd.json` (`_comment`).
- Test shards: every inline `#[cfg(test)]` module carries `#[cfg(ak_test_shard = "...")]`; `python3 scripts/ci/test-shards.py apply` writes it; a module that builds the whole router must be gated or `check` fails — `TESTING.md:172-200`, `backend/Cargo.toml:30-44`. Many tests need `cargo nextest` (one process per test) and a migrated throwaway DB; a full test build peaks around 20 GB of rustc memory — `CONTRIBUTING.md:28-50`.
- Integration-test wiring gate: every target under `backend/tests/` must be wired into a workflow `--test` allowlist or explicitly listed — `backend/src/ci_test_surface.rs:1-16`.
- Regression-test contract for fixes, E2E proof in `artifact-keeper-test`, gate tests for behaviour changes — `CONTRIBUTING.md:178-298`; PR template sections (Summary, Regression test, End-to-end proof, Release gate, ...) — `.github/PULL_REQUEST_TEMPLATE.md:1-60`.

Migrations
- 347 files in `backend/migrations/`; the last five are `439_contract_of_279_proxy_dl_stats_cache_fk.sql`, `441_remote_upstream_usage.sql`, `447_builds_retention_rank_index.sql`, `457_sso_sessions_expires_at_index.sql`, `458_sync_tasks_redrive.sql`; highest number **458** (numbering has gaps: ... 438, 439, 441, 447, 457, 458) (`ls backend/migrations | tail`).
- Rules: append-only, monotonic numbering, additive backfills; embedded with `sqlx::migrate!`; `.sqlx/` offline cache at the workspace root must be regenerated and committed when queries change — `ARCHITECTURE.md:200-237`, `CONTRIBUTING.md:55-71`. Duplicate-slot check — `scripts/ci/check-duplicate-migrations.sh` (file name), `CONTRIBUTING.md:82`.
- Online-migration safety gate: a text-level scan of migrations fails the build on new blocking DDL on hot tables; an index goes in its own `-- no-transaction` migration with `CREATE INDEX CONCURRENTLY` — `backend/src/migration_safety.rs:1-22`, `docs/operations/online-migrations.md:1-25`.

Changelog
- One new file `changes/unreleased/<issue-or-pr-number>-<slug>.md` with front matter `section:` (`Added|Changed|Deprecated|Removed|Fixed|Security`) and `issues: [#N]`, body exactly one bold-lead bullet; do not edit `CHANGELOG.md`; validated by `python3 scripts/ci/changelog-fragments.py validate` — `changes/README.md:1-49`, `CONTRIBUTING.md:102-120`. 126 fragments currently pending (`ls changes/unreleased | wc -l`). Release notes must include Sponsors / Thank You sections — `CLAUDE.md` ("Changelog and Release Notes").

"Invariants a maintainer must not break" (`ARCHITECTURE.md:271-315`), one line each
- OpenAPI thresholds: ≥200 paths, ≥200 schemas, ≥250 operations, both security schemes; raise floors, never lower — `:276-280`.
- Streaming on artifact paths: clippy bans whole-body buffering; exempt sites annotated and enumerated — `:281-286`.
- `StorageBackend::put_stream` must have no default body — `:287-289`.
- Migration ordering and immutability — `:290-291`.
- `.sqlx` cache committed and current — `:292-293`.
- Format wire-protocol compatibility is a public contract; cover with native-client tests — `:294-298`.
- Auth surface asymmetry: Basic-with-token on format endpoints only, never on `/api/v1/*` — `:299-301`.
- A `GET` that writes must be visible to the read retry (`db_read_retry::spawn_write`/`note_write`) — `:302-311`.
- Fail-closed defaults (`AuthExtension::default`, plugin signature gate) — `:312-313`.
- MSRV — `:314-315` (states 1.75.0; see Conflicts).

Other structural pins relevant to new auth or API surface
- Token-mint endpoint set is pinned — `scripts/ci/check-token-mint-surface.sh:1-30`. Auth-event audit completeness — `scripts/ci/check-auth-event-audit.sh:1-26`. Wildcard-scope idiom — `scripts/ci/check-no-legacy-admin-scope.sh`. Caddy format-route parity — `scripts/ci/check-caddy-format-routes.sh` (file name).
- Handlers hold no business logic; services are "the only layer that talks to the database and the storage backends" — `ARCHITECTURE.md:16-20`.
- Security policy scope includes the backend API, authn/authz, format handlers, gRPC, published images — `SECURITY.md:39-55`.

Licence and contribution terms
- MIT, "Copyright (c) 2026 Brandon Geraci" — `LICENSE:1-3`; `license = "MIT"` — `Cargo.toml:8`; contributions are licensed under MIT — `CONTRIBUTING.md:304-306`.
- What to contribute: "New package format handlers — See the WASM plugin system"; feature requests go to GitHub Discussions — `CONTRIBUTING.md:143-149`.
- Maintenance branches `release/1.0.x`, `release/1.1.x`; bug fixes cherry-picked between lines — `CLAUDE.md` ("Maintenance Branches").

Conflicts between documents and code (reported, not resolved)
- MSRV: `ARCHITECTURE.md:314-315` says "MSRV 1.75.0. Set in `.clippy.toml`", and `CLAUDE.md` says "Rust 1.75+"; but `.clippy.toml:12` sets `msrv = "1.98.0"` and `rust-toolchain.toml:30` pins `channel = "1.98.0"`.
- Wasmtime: `CLAUDE.md` says "wasmtime 21.0+"; `Cargo.toml:195` pins `48.0.10`.
- Coverage gate: `CLAUDE.md` describes it as a hard merge requirement; `.github/coverage-gate.json:4` is `"mode": "shadow"` (never blocks) with `enforce_after` 2026-10-08, and `CONTRIBUTING.md:85` calls the floor "advisory".
- Directory sizes: `ARCHITECTURE.md:107`, `:110-111` say "~90 handler modules", "~40 native package-format implementations", "~107 business-logic services"; measured: 157 `.rs` files under `api/handlers`, 46 under `formats`, 264 under `services`.
- Middleware order: `ARCHITECTURE.md:52-62` lists "CORS + security headers" as position 7 (inside the guards); in code CORS and security headers are applied in `backend/src/main.rs:1442-1541` outside `create_router`, i.e. outside the backstop.
- Rate-limit comment: `backend/src/api/routes.rs:1904` says "100 req/min"; default is 10000 (`backend/src/config.rs:2441`).

### Inferences
- A new subsystem touching auth, API, DB and background work would cross at least these mechanical gates: OpenAPI registration and probe test, test-shard gating, new-code coverage (handlers are hard to cover, hence CLAUDE.md's advice to extract pure helpers), duplication (new non-format handler files are *not* exempt), migration numbering ≥459 plus the online-safety scan, changelog fragment, `.sqlx` regeneration, and possibly the token-mint/audit pins.
- The project's contribution guidance steers *format* extensions toward WASM plugins and *features* toward Discussions first, suggesting a sizeable new subsystem would need maintainer buy-in before a PR.
- The volume of hardening-driven process (regression/E2E proofs, release gates, 126 pending fragments) indicates the maintainers currently prioritise stability; that is context for sequencing, not a blocker.

### Gaps
- I did not read `RELEASING.md`, `TESTING.md` beyond the shard section, `SETUP-CI.md`, or `REDTEAM.md`.
- Whether the coverage gate has since been switched to `enforce` on upstream `main` cannot be known from this checkout (the fork's HEAD is the evidence).
- Upstream maintainers' stated position on AI/LLM features (issues, discussions) was not researched (repo-local task; `gh` not used).

---

## 12. Size signals

### Takeaway
This is a very large single-crate Rust backend: about 1.32 million lines across 571 source files under `backend/src`, of which roughly 155-157k are instrumentable production lines by the project's own coverage measurement (the rest is inline tests, comments and non-executable lines). API handlers and services dominate.

### Cited Findings
- `backend/src`: 571 `.rs` files, 1,316,208 lines (`find backend/src -name '*.rs' | xargs cat | wc -l`, 2026-12-03). All `.rs` in the repository excluding `target/`: 1,365,939 lines.
- By directory (lines, `.rs` files): `backend/src/api/handlers` 633,930 lines, 157 files (142 top-level entries); `backend/src/services` 521,749 lines, 264 files (222 top-level entries); `backend/src/formats` 41,419 lines, 46 files. Largest single files seen: `api/middleware/auth.rs` 14,715; `handlers/mcp.rs` 10,199; `services/scheduler_service.rs` 8,661; `config.rs` 8,587; `main.rs` 4,988; `api/routes.rs` 3,351.
- Production-line coverage measurements recorded by the project: "76.62% (118407/154528) ... and 77.08% (121164/157189)" — `.github/coverage-gate.json:3`.
- Tests: about 17.5k unit tests per `TESTING.md:176` and `backend/Cargo.toml:33`; 23,510 `#[test]`/`#[tokio::test]`/`#[sqlx::test]` attribute occurrences under `backend/src` (grep); 86 `.rs` files under `backend/tests`.
- Package formats: `RepositoryFormat` has 59 variants (Maven, Gradle, Npm, Pypi, Nuget, Go, Rubygems, Docker, Helm, Rpm, Debian, Conan, Cargo, Generic, Github, Mise, Aqua, Podman, Buildx, Oras, WasmOci, HelmOci, Poetry, Conda, Jupyter, Yarn, Bower, Pnpm, Chocolatey, Powershell, Terraform, Opentofu, Alpine, CondaNative, Composer, Hex, Cocoapods, Swift, Pub, Sbt, Chef, Puppet, Ansible, Gitlfs, Vscode, Jetbrains, Huggingface, Mlmodel, Cran, Vagrant, Opkg, P2, Bazel, Protobuf, Incus, Lxc, Pacman, AgentPlugins, Mcp) — `backend/src/models/repository.rs:11`; README markets "45+ package formats" — `README.md:17`, `:23`. Repository types: Local, Remote, Virtual, Staging — `backend/src/models/repository.rs:282-287`. Roughly 40 format route prefixes are nested in `format_routes` — `backend/src/api/routes.rs:79-145`.
- API: 603 `#[utoipa::path]` annotations in 76 files; 72 merged module docs; test floor of ≥500 documented operations — `backend/src/api/openapi.rs:881`.
- Database: 347 migration files, highest number 458 (`ls backend/migrations`).
- MCP-registry-related code alone: about 29,800 lines across `handlers/mcp*.rs` and `formats/mcp.rs`, plus 7,542 lines in the `ak-mcp-introspector` binary (`wc -l`), plus 16 `services/mcp*.rs` modules (15 `mcp_*.rs` and `mcpb.rs`).
- Workflows: 29 files under `.github/workflows` (`ls`). Compose services in the reference stack: postgres, backend, opensearch, trivy, openscap, dependency-track (apiserver, frontend), web, caddy — `docker-compose.yml:80-603`.
- Key dependency versions: axum 0.7, tokio 1.50, sqlx 0.9, reqwest 0.13, wasmtime 48.0.10, tonic 0.14, utoipa 5, rustls 0.23 — `Cargo.toml:85-216`, `backend/Cargo.toml:103`.

### Inferences
- The ratio of roughly 155k production lines to 1.3M total lines implies the bulk of the tree is inline test code; build and test cost (20 GB rustc peak, sharded CI) is a practical constraint on adding large new modules to the single crate.
- "45+ formats" versus 59 enum variants reflects aliases that share handlers (e.g. Docker/Podman/Buildx/Oras/HelmOci on OCI; Incus/Lxc), so neither number is a precise count of distinct protocol implementations.

### Gaps
- No tokei/cloc-style breakdown (code vs comment vs test) was run; only `wc -l` and the project's own coverage denominators.
- Exact count of distinct wire-protocol implementations was not derived.

---

## Cross-cutting: is there any existing MCP-server or LLM capability? (searched)

### Takeaway
No. The MCP-related code is a registry *format* plus a read-only MCP *client* used for introspection; there is no code path where Artifact Keeper answers MCP protocol requests about itself, and no code that calls a language model.

### Cited Findings
- Case-insensitive grep across `*.rs`, `*.md`, `*.toml`, `*.yml` for `llm`, `genai`, `generative ai`, `large language model`, `openai`, `anthropic`, `ollama`, `copilot`, `ai agent`, `agentic` matched only: release notes for 1.12.0/1.12.1, `services/mcpb.rs`, `handlers/agent_plugins.rs`, `handlers/huggingface.rs`, `handlers/oci_v2.rs`, `handlers/npm.rs`, `formats/agent_plugins.rs`, `formats/format_tests.rs`, `bin/mcp_introspector/sandbox/source.rs`, `README.md`, three `docs/plans/*` files (RPM, agent-plugins design, proxy-scan message), `docs/agent-plugins.md`, `docs/audits/honest-issue-analysis-2026-06-04.md`, `docs/mcp-registry.md`. The README hits are the "ML / AI" format table heading (`README.md:159`) and the MCP registry doc link (`README.md:302`); the audit doc hit describes an offline LLM-assisted issue classification exercise (`docs/audits/honest-issue-analysis-2026-06-04.md:4`), not a product feature.
- `jsonrpc` appears only in `backend/src/bin/mcp_introspector/{stdio,protocol,http}.rs`; `Mcp-Session-Id` only in `protocol.rs` and `http.rs` (grep).
- No MCP or LLM SDK crate in `Cargo.toml`, `backend/Cargo.toml` or `Cargo.lock` (grep for `rmcp|mcp-|openai|anthropic|llm|ollama|async-openai|eventsource` matched only the `ak-mcp-introspector` bin name at `backend/Cargo.toml:15`).
- `docs/plans/` contains no plan about an MCP server for AK or GenAI features (23 files, 2026-03-02 to 2026-11-03, by `ls docs/plans`; the only AI-adjacent one is `2026-11-03-agent-plugins-design.md`).
- "The backend never talks to an MCP server." — `backend/src/services/mcp_introspection.rs:3`; "the backend server process never connects to an MCP server, never starts one, and does not link this code" — `backend/src/bin/mcp_introspector/main.rs:3-4`.

### Inferences
- The deliberate separation of MCP protocol handling into a non-linked worker binary signals a maintainer preference for keeping protocol/untrusted-peer code out of the server process; an in-process MCP *server* endpoint would be a different trust situation (AK answering authenticated clients rather than dialling untrusted servers), but that existing stance is relevant context.
- The introspector's protocol constants show the project tracks MCP protocol revision `2026-07-28` and four legacy revisions, which indicates which revisions a server-side surface would be expected to interoperate with.

### Gaps
- Upstream issues/discussions/roadmap were not consulted; absence in this checkout does not prove absence of upstream intent.
- The separate repositories referenced by the docs (`artifact-keeper-web`, `artifact-keeper-api`, `artifact-keeper-test`, the `ak` CLI mentioned in `docs/agent-plugins.md:15`) were not inspected.

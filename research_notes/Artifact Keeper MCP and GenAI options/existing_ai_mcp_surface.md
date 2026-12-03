# Existing AI / agent / MCP surface in Artifact Keeper (v1.12.4, HEAD of main 2026-12-03)

Scope and method. Local-repository research only (Grep/Read over `backend/src`, `backend/migrations`, `docs`, `deploy`, `.github`, `CHANGELOG.md`, `changes/`, `README.md`, `ARCHITECTURE.md`, plus `git log`). HEAD is `2b2fa6fd` dated 2026-12-03; the newest released section is `## [1.12.4] - 2026-11-21` (CHANGELOG.md:12). Nothing was built or run. All citations are repo-relative `path:line`. "Verified" = I read the cited line(s). Items under "Inferences" are my reading, not statements in the repo.

One-paragraph orientation for the report writer: Artifact Keeper (AK) ships three AI-ecosystem **package formats** (`mcp`, `agentplugins`, `huggingface`, plus a generic `mlmodel`), one **security scanner for model files**, one **offline lint for MCP metadata**, and one **separate worker binary that acts as an MCP client** to list (never call) tools of catalogued servers. AK is a *registry/supply-chain control point for AI artifacts*. It is **not** itself an MCP server, it contains **no LLM/GenAI calls, no embeddings, no vector/semantic search**, and it is **not** an MCP gateway/proxy for tool traffic.

---

## Q1. What do the three formats (mcp, agentplugins, huggingface) do end to end: routes, data model, repo types, security controls?

### Takeaway
All three are real, shipped, heavily tested formats. `mcp` is by far the deepest (about 60k lines including tests; Local/Staging/Remote/Virtual; package pinning, lint, curation, capability snapshots, sandboxed introspection, MCPB signature checks, CI OIDC). `agentplugins` is a hosted marketplace generator for coding-agent plugin zips (Local/Staging/Remote, no Virtual). `huggingface` is a Hub-compatible model proxy/host (models only) with an in-process pickle/safetensors/GGUF scanner on hosted uploads.

### Cited Findings

**Format registration (all four are enum values and mounted routers)**
- `RepositoryFormat` has `Huggingface`, `Mlmodel`, `AgentPlugins`, `Mcp`, serialised as `huggingface`, `mlmodel`, `agentplugins`, `mcp` — backend/src/models/repository.rs:72-73, 89, 91, 228-229, 239-240.
- Routers mounted at `/huggingface`, `/mcp` (`handlers::mcp::MOUNT_PREFIX`), `/agentplugins` — backend/src/api/routes.rs:124-127; `MOUNT_PREFIX = "/mcp"` — backend/src/api/handlers/mcp.rs:37.
- README groups them under "ML / AI": HuggingFace ("Hub models (proxy and hosted; not datasets or Spaces)"), ML Model ("Generic ML artifacts"), MCP Registry ("Model Context Protocol server catalog (server.json, registry API v0.1; hosted)") — README.md:159-165. (The word "hosted" on line 165 is stale relative to docs/mcp-registry.md:17-21, which lists all four repo types.)
- Size (from `wc -l`, tests included): `formats/mcp.rs` 4,631; `api/handlers/mcp*.rs` 25,178 total; `services/mcp_*.rs` + `mcpb.rs` 23,111 total; `bin/mcp_introspector/**` 7,542; `formats/agent_plugins.rs` 2,187 + `handlers/agent_plugins.rs` 2,513; `formats/huggingface.rs` 229 + `handlers/huggingface.rs` 6,281; `services/model_file_scanner.rs` 2,258.

#### 1a. `mcp` format = private MCP *registry* (catalog of server.json documents)

*What it is*
- "An `mcp` repository is a private catalog of Model Context Protocol servers. It speaks the MCP registry API v0.1 (with the `/v0` alias) and stores server.json documents (schema `2025-12-11`)", so VS Code's MCP gallery, GitHub Copilot's private registry policy and `mcp-publisher` can read it instead of the official registry — docs/mcp-registry.md:3-8; same in backend/src/formats/mcp.rs:1-2, 11-13.
- "It is not the MCP protocol itself (the `2026-07-28` protocol revision is what a server speaks to its client). The registry only says which servers exist and how to run them." Packages the servers run live in ordinary AK repositories and by default the registry refuses any server whose packages are not there — docs/mcp-registry.md:10-15.
- Repo types: Local and Staging (hosted, publish here), Remote (allowlist populated from an upstream registry, deny by default), Virtual (merges MCP repositories) — docs/mcp-registry.md:17-21.

*Routes (base `/mcp/<repo_key>`, every route also under `/v0`)* — docs/mcp-registry.md:25-52
- `GET /v0.1/servers` (cursor, limit, `search` = case-insensitive substring of the name, min 3 chars, `version`, `updated_since`, `include_deleted`) — :32
- `GET /v0.1/servers/{serverName}/versions` and `.../versions/{version}` (`latest` allowed) — :33-34
- `POST /v0.1/publish` (200, or 202 `resolving`) — :35; `POST /v0.1/validate` dry run — :36
- `PUT .../versions/{version}` admin edit — :37; `DELETE .../versions/{version}` soft delete — :38; `POST .../versions/{version}/purge` instance admin — :39
- `PUT|GET .../versions/{version}/bundles/{file}.mcpb` MCPB bundle upload/download — :40-41
- `PATCH .../versions/{version}/status` and `PATCH .../servers/{serverName}/status` — :42-43
- `GET /v0.1/ping|health|version` — :44; `GET /v0.1/openapi.yaml` (upstream spec vendored verbatim; file is backend/src/formats/mcp_openapi.yaml) — :45 and :2225-2234
- `GET /v0.1/x/com.artifactkeeper/holds` (held versions + reason, for CI tooling) — :46 and :2190-2223
- `POST /v0/auth/github-oidc` (`mcp-publisher login github-oidc`) — :47; every other `/v0/auth/*` answers `501 mcp_auth_not_supported` — :52
- `GET|POST .../capabilities`, `GET .../capabilities/diff`, `POST .../capabilities/probe` — :48-51
- Admin: `/api/v1/admin/mcp/namespace-proofs` (list/create/get/verify/delete) — :54-62; mounted at backend/src/api/routes.rs:1624-1627
- Worker API: `POST /api/v1/mcp/introspection/jobs/claim` and `.../jobs/{id}/complete` (token scope `mcp:introspect`) — :64-70; backend/src/api/handlers/mcp_capabilities.rs:94-97; routes.rs:1781-1785
- Remote management API under `/api/v1/repositories/{key}/mcp`: `GET /catalog`, `GET /catalog/servers/{name}`, `POST /catalog/{id}/approve|block|reopen`, `POST /catalog/pins`, `POST /catalog/bulk-approve|bulk-block|bulk-decide`, `POST /catalog/{id}/request-approval`, `GET|POST /sync`, `POST /seed`, `GET /seed/{jobId}` — docs/mcp-registry.md:1853-1881; backend/src/api/handlers/mcp_remote.rs:31-47
- `GET /api/v1/mcp/pending-summary` (approval-queue counts across Remote MCP repos) — docs/mcp-registry.md:1883-1888; mcp_remote.rs:52-53; routes.rs:1772-1776
- Health roll-up: `GET /api/v1/repositories/{key}/mcp/servers/{serverName}/versions/{version}/health` — docs/mcp-registry.md:2361-2371; routes.rs:1316-1318
- Optional host-level alias: `MCP_DEFAULT_REPO=<repo_key>` serves `https://<ak>/v0.1/...` and `/v0/...` as that repo; off by default — docs/mcp-registry.md:427-434; read in backend/src/main.rs:1564, backend/src/api/handlers/mcp_edges.rs:300-332
- Generic API: MCP servers also appear in `GET /api/v1/packages` with `format: "mcp"` metadata (`transports`, `packagesCount`, `remotesCount`, `registryTypes`, ...) — docs/mcp-registry.md:1452-1466

*Clients documented*
- VS Code (`chat.mcp.gallery.serviceUrl` / `McpGalleryServiceUrl` policy), GitHub Copilot (org MCP registry URL), and "Claude Code has no registry subscription; configure servers directly, using the coordinates the registry serves" — docs/mcp-registry.md:413-422.
- Remote doc advises pairing with client allowlists: "Copilot's 'Registry only' policy, Claude Code `allowedMcpServers` with `allowManagedMcpServersOnly`, Cursor's team allowlist" — docs/mcp-registry.md:1689-1691.
- `mcp-publisher` works by writing `~/.config/mcp-publisher/token.json` with an AK API token, or via `login github-oidc` — docs/mcp-registry.md:232-243, 304-307.

*Data model (migrations)*
- 321: adds enum value `mcp` — backend/migrations/321_mcp_format.sql:1-3.
- One server version = one artifact at `servers/<name>/<version>/server.json`, content-addressed storage key, pins/registry state/package policy in the artifact's metadata — docs/mcp-registry.md:859-888.
- 322: `mcp_remote_sync_state` (repository_id PK, updated_since, resume_cursor, resume_since, last_started_at, last_finished_at, last_succeeded_at, last_error, last_summary JSONB) + partial index on `curation_packages ... WHERE format='mcp'` — backend/migrations/322_mcp_remote_sync_state.sql:10-26.
- 323: `mcp_version_tombstones` (repository_id, name, version, first_artifact_id, created_at; PK repo+name+version) filled by an AFTER INSERT trigger on `artifacts`; `mcp_resolve_jobs` (artifact_id PK, repository_id, requested_by, attempts, next_attempt_at, claim_token, claimed_by, claim_expires_at, last_error, ...) — backend/migrations/323_mcp_registry_write_path.sql:10-17, 38-42, 58-72.
- 324: `mcp_capability_snapshots` (id, repository_id, artifact_id, server_name, server_version, `source` CHECK in `publisher_declared|ci_reported|gateway_reported|remote_probe|sandbox_run`, provenance, origin, reported_by, auth_state, outcome, protocol_version, observed_at, ttl_ms, cache_scope, `tools` JSONB, `resources` JSONB, `prompts` JSONB, instructions, tools_hash, content_hash, worker_version, details JSONB, created_at) and `mcp_introspection_jobs` (kind `remote_probe|sandbox_run`, target_key, status, attempts, max_attempts default 3, not_before, claimed_by, lease_expires_at, claim_token_hash, snapshot_id, ...) — backend/migrations/324_mcp_capability_snapshots.sql:24-62, 74-100. The migration states: "The backend only ever STORES these rows ... nothing in the backend process connects to an MCP server" — :16-19.
- 325: `mcp_namespace_proofs` (namespace, domain, method `dns|http`, token, status `pending|verified|failed`, ...) — backend/migrations/325_mcp_namespace_proofs.sql:8-21.
- 326: `mcp_ci_sessions` (token_sha256 PK, user_id, claims JSONB, expires_at) so namespace grants can interpolate CI OIDC claims — backend/migrations/326_mcp_ci_sessions.sql:1-11.
- 327: `mcp_lint` admitted as `scan_results.scan_type` — backend/migrations/327_mcp_lint_scan_type.sql:17-21. (Stale comment: backend/src/services/mcp_lint.rs:39-40 says "migration 330".)
- 328: BEFORE INSERT guard trigger refusing a tombstoned `name@version` — backend/migrations/328_mcp_version_tombstone_guard.sql:24-47.
- 333: `mcp_remote_seed_jobs` (id, repository_id, status, items JSONB, ...) — backend/migrations/333_mcp_remote_seed_jobs.sql:9-22.
- 334: `last_seen_at` on snapshots (dedup) — 334_mcp_capability_snapshot_last_seen.sql:13; 335: index on jobs.snapshot_id — 335_...:16-18; 336: `(repository_id, lower(name))` index on tombstones — 336_...:15-16; 337: `gate_releases` — 337_...:11; 338: `claimed_by_user_id` — 338_...:22-23.
- Remote catalog/approval state reuses the generic `curation_packages` table (`format: mcp`, `version: "*"` name rows plus `name@version` rows) — docs/mcp-registry.md:1748-1750; backend/src/services/mcp_curation.rs:10-13.

*Security controls (verified in docs; code module named where read)*
- **Package policy** `mcp_package_policy`: `own-repos` (default; every `packages[]` entry must already be hosted/proxied in the AK repo mapped by `mcp_package_repos`, looked up in the DB, version pinned, served at AK coordinates, gated like any download) or `open` (foreign coordinates accepted but still pinned and gated) — docs/mcp-registry.md:440-487; "Nothing here opens an outbound connection" — backend/src/services/mcp_packages.rs:1-7. Publish error codes (`mcp_external_registry`, `mcp_package_not_found`, `mcp_package_shadowed`, `mcp_bundle_signature_required`, `mcp_package_version_unpinned`, `mcp_oci_floating_tag`, ...) — docs/mcp-registry.md:560-569.
- **Serve decision / holds**: one function `decide_mcp_serve` answers every read; held versions (quarantine, scan policy, backing package blocked, age gate, unresolvable, gate unavailable) are omitted from listings and answer a byte-identical unknown-name `404` to readers — docs/mcp-registry.md:772-805; rationale for `404` (VS Code/Copilot treat it as "not in the registry") — :838-844.
- **Write-once versions + tombstones** (409 on republish even after purge) — docs/mcp-registry.md:118-121; migrations 323/328 above.
- **Namespace controls**: reserved `io.modelcontextprotocol` namespace refused; `mcp_namespace_allow` allowlist — docs/mcp-registry.md:263-268. **Namespace grants** = permission rules with `conditions.mcp_namespaces` (globs, optional `{claim}` placeholders bound to `mcp_namespace_issuer`), enforced when `mcp_require_namespace_grant: true` — :309-379; backend/src/services/mcp_namespaces.rs:1-14. **Namespace proofs** (admin-initiated DNS TXT via DoH or HTTPS well-known challenge; "A proof is evidence shown and audited; it grants nothing") — :381-411.
- **CI OIDC sessions**: `/v0/auth/github-oidc` is bridged to AK's CI OIDC exchange (`/api/v1/auth/ci/token`), returns a short-lived service-account token (default 900 s) — docs/mcp-registry.md:274-302.
- **MCP lint** (`McpLintScanner`, see Q5) with `block|review|warn` actions mapped to scan severities; a hosted publish with a `block` finding is refused `422 mcp_lint_blocked` — docs/mcp-registry.md:2315-2325, 2350-2355.
- **Curation on Remotes**: postures `approval_required` (default) / `allow_with_gates`, instance-admin locks, `mcp_auto_approve_namespaces`, `mcp_server_deny`, `mcp_remote_mode` `allowlist|mirror`, `mcp_oci_floating_tag_policy` `pin|hide` — docs/mcp-registry.md:1643-1648, 1657-1665. Sync hourly (`MCP_REMOTE_SYNC_INTERVAL_SECS`), lookalike/typosquat detection routes names to `review`, content drift never overwrites a stored version and re-queues it — :1731-1800.
- **Virtual**: "Hosted shadows remote" dependency-confusion rule, case-insensitive; Virtual is read-only (`405 mcp_read_only`) — docs/mcp-registry.md:2135-2149, 2185-2186.
- **Capability snapshots, diffs, tool_drift, introspection sandbox** — see Q5.
- **MCPB bundle signing**: AK verifies the `MCPB_SIG_V1` PKCS#7 detached SignedData block appended by `mcpb sign` (RSA PKCS#1 v1.5 / SHA-256) — docs/mcp-registry.md:1356-1370; backend/src/services/mcpb.rs:1-14. Trust is an operator allowlist of certificate SHA-256 fingerprints in `MCP_TRUSTED_BUNDLE_SIGNERS` ("not a trust store"): `valid` vs `self_signed` — docs/mcp-registry.md:1371-1378; mcpb.rs:61. Invalid signature always refused; `mcp_require_bundle_signature` additionally refuses unsigned/self-signed — :1379-1385, :1655. Bundle ZIP hardening (entry names, symlinks, duplicates, entry-point case twins) — :1317-1352.
- **Text hygiene / URL rules**: AK never dereferences a URL in a server.json; control/bidi/zero-width/tag characters refused; templated transport URLs checked for every expansion — docs/mcp-registry.md:899-928.
- Per-repo MCP settings table (`mcp_probe_remotes`, `mcp_sandbox_introspection`, `mcp_require_oci_label`, `mcp_require_namespace_grant`, `mcp_require_bundle_signature`, `mcp_remote_sync_paused`, ...) — docs/mcp-registry.md:1641-1655.
- Audit event names present in source: `MCP_SERVER_PUBLISHED`, `MCP_SERVER_EDITED`, `MCP_PACKAGE_PINNED`, `MCP_PIN_DRIFT_DETECTED`, `MCP_TOOLS_DRIFT`, `MCP_CAPABILITIES_INGESTED`, `MCP_BUNDLE_SIGNATURE_REJECTED`, `MCP_SERVER_APPROVED/REJECTED/REOPENED`, `MCP_SERVER_CONTENT_DRIFT`, `MCP_MIRROR_SYNCED`, `MCP_NAMESPACE_GRANTED/REVOKED`, `MCP_NAMESPACE_PROOF_VERIFIED/FAILED` (grep of string literals in backend/src; documented at docs/mcp-registry.md:363-364, 410-411, 721-722, 3213-3215).
- Published versions fire `artifact.uploaded` webhooks, are scanned on upload and replicate like other artifacts — docs/mcp-registry.md:889-892.
- Tests: `backend/tests/mcp_auth_namespaces_tests.rs`, `mcp_introspection_queue_tests.rs`, `mcp_registry_proxy_tests.rs`, `mcp_server_json_conformance.rs`, `mcp_virtual_resolution_tests.rs` exist (directory listing); unit-test counts by `#[test]` grep: formats/mcp.rs 30, services/mcp_lint.rs 29, bin/mcp_introspector/protocol.rs 15.

#### 1b. `agentplugins` format = coding-agent plugin marketplace host

- Purpose: "hosts AI coding-agent plugin bundles (Claude Code, Cursor, Codex, GitHub Copilot / VS Code and the Agent Plugins Standard) ... Each plugin version is one zip. The repository generates the marketplace documents the agents and the `ak` CLI read" — docs/agent-plugins.md:3-8; backend/src/api/handlers/agent_plugins.rs:1-5. Designed as "the Artifact Keeper counterpart of JFrog Artifactory's 'Agent Plugins' package type" — docs/plans/2026-11-03-agent-plugins-design.md:6-13.
- Repo types: hosted (`local`, `staging`) yes; Remote yes but only proxying *another Artifact Keeper's* hosted Agent Plugins repo (#5289); Virtual "Not yet" (creation refused 400) — docs/agent-plugins.md:23-27; refusal string in backend/src/api/handlers/agent_plugins.rs:105.
- Routes — docs/agent-plugins.md:146-156; handler header backend/src/api/handlers/agent_plugins.rs:7-14; router :58-81:
  - `PUT /agentplugins/{repo}/{name}/{version}/{name}-{version}.zip` (raw zip, optional `X-Checksum-Sha256`, 409 if exists)
  - `GET|HEAD` same path (streamed by AK itself, never a presigned redirect — :158-162)
  - `GET /agentplugins/{repo}/marketplace.json`, `claude-marketplace.json`, `cursor-marketplace.json`, `codex-marketplace.json`, `vscode-marketplace.json`
  - `GET /agentplugins/{repo}/{name}/index.json`
  - `GET /agentplugins/t/{token}/{repo}/...` token-in-path variants (repo key `t` reserved — :29-30)
- Data model: only an enum value was added (backend/migrations/319_agentplugins_format.sql:1-2); a version is an ordinary artifact; index documents are "generated from the database on every request, never stored" — docs/agent-plugins.md:190-191.
- Package model: path is authoritative (`{name}/{version}/{name}-{version}.zip`, slug regex, strict SemVer without build metadata) — docs/agent-plugins.md:34-47; harness tags detected from manifests: `claude` (`.claude-plugin/plugin.json`), `standard` (`plugin.json` with agent-plugins.org `$schema`), `cursor`, `codex`, `gemini` ("detected and recorded; no index or installer") — :59-69. Components are *detected and recorded as metadata* (skills list, commands count, agents count, hooks, mcp, lsp, bin) — docs/agent-plugins.md:247; backend/src/formats/agent_plugins.rs:238-245, 342-362 (`skills/<x>/SKILL.md`, `commands/*.md`, `agents/*.md`, `hooks/hooks.json`, `.mcp.json`/`mcp.json`, `bin/`).
- Security controls: complete list of publish refusals (zip-bomb limits via `MAX_INGEST_ARCHIVE_ENTRIES` / `MAX_INGEST_DECOMPRESSED_BYTES`, duplicate names, path traversal, backslashes, symlinks, ambiguous root, manifest name/version must match path) — docs/agent-plugins.md:76-101; immutable versions — :119-124; repository visibility, scan-on-upload and quarantine holds, scan policies, publish quota, download statistics, Packages catalog, mesh push replication, audit all apply — :131-134; documents and download route apply the same gate, refused versions are left out before "latest" is chosen — :190-197; Remote verifies upstream SHA-256 before caching, mismatches answer 502 — :356-362; token-in-path exposure warning — :445-450.
- Marketplace name sanitisation against Claude Code reserved names (list includes `claude-plugins-official`, `anthropic-marketplace`, `skills-dir`, ...) — docs/agent-plugins.md:273-285; backend/src/formats/agent_plugins.rs:54, 60.
- Client flows: Claude Code consumes the repo natively (`claude plugin marketplace add <url>`; `extraKnownMarketplaces` with headers for private repos) — docs/agent-plugins.md:10-16, 396-431; Cursor/Codex/Copilot-VS Code install through `ak agent plugins install ... --harness ...` because "None of these agents accept a hosted marketplace URL" — :452-467.
- Tests: `backend/tests/agent_plugins_tests.rs` exists; 38 `#[test]` in formats/agent_plugins.rs.

#### 1c. `huggingface` format (+ `mlmodel`, + model-file scanner)

- Purpose: "speaks enough of the Hugging Face Hub HTTP API for `huggingface_hub` (... `hf` CLI, `transformers`, `sentence-transformers`) to download models through it" — docs/huggingface.md:3-6. Repo types: Remote (proxy/pull-through cache of huggingface.co), Local (hosted), Virtual (limited) — :8-13.
- Routes under `/huggingface/{repo_key}` — docs/huggingface.md:219-226; backend/src/api/handlers/huggingface.rs:5-10:
  - `GET|HEAD /{model_id}/resolve/{revision}/{filename}`
  - `GET /api/models/{model_id}`, `GET /api/models/{model_id}/revision/{revision}`, `GET /api/models/{model_id}/tree/{revision}`
  - `GET /api/models`
  - `POST /api/models/{model_id}/upload/{revision}` (AK's own single-file upload route; `X-Filename` header) — :247-258
- Client config: `HF_ENDPOINT=https://<ak>/huggingface/<repo_key>` and `HF_TOKEN=<AK API token>` — docs/huggingface.md:168-181.
- Security/controls: the client's token is never forwarded to huggingface.co; gated/private models need the Remote's own upstream credential — docs/huggingface.md:70-73; upstream filter patterns must match both `api/models/...` and `<org>/<name>/resolve/...` shapes — :92-100; files at a 40-char commit sha are immutable cache entries — :47-50; streaming uploads, immutable published files (409) — :263-272.
- **Model-file scanning** (scan type `model`, migration backend/migrations/331_model_scan_type.sql:14-18): in-process Rust scanner, "needs no sidecar, engine, signature feed or network access ... never executes, unpickles or imports anything from the file" — docs/security/model-file-scanning.md:10-13; applies to hosted `huggingface` and `mlmodel` repos for `.pt/.pth/.ckpt/.pkl/.pickle/.joblib/.bin` (pickle walk), `.safetensors` header, `.gguf` header — :22-31; a pickle importing e.g. `os.system` is a critical `malicious` finding — docs/huggingface.md:289-294.
- `mlmodel`: a generic path-parsing handler (`MlModelPathInfo { name, version, artifact_path }`) — backend/src/formats/mlmodel.rs:11-23; README calls it "Generic ML artifacts" — README.md:164; `grep mlmodel backend/src/api/routes.rs` returns nothing (no dedicated native route).
- Tests: 100 `#[test]`/`#[tokio::test]` in handlers/huggingface.rs; 18 in model_file_scanner.rs.

### Inferences
- Maturity ranking (my reading): `mcp` > `huggingface` > `agentplugins` in depth; all three landed or were substantially hardened in 1.12.0 (2026-11-17, CHANGELOG.md:381), i.e. only about 2.5 weeks before HEAD. The MCP feature had an unusually large number of post-merge security fixes inside the same release (CHANGELOG.md lines roughly 1022-1509, issue numbers #5384-#5636), which suggests it was red-teamed intensively and is treated as a flagship feature.
- `mlmodel` appears to be served only through the generic artifact API (no native route found); this is an inference from the routes grep, not a documented statement.
- AK's positioning for AI is "supply-chain governance of AI artifacts" (what agents may install/run), not "AI features inside the registry".

### Gaps
- I did not read `docs/mcp-registry.md` lines 941-1164, 1180-1300, 1467-1622 and 1804-1852, 1964-2116 line by line (resolver internals, tombstones, admin edit/delete/purge detail, generic API fields detail, "What a Remote serves", seeding detail); they were only sampled via grep. Nothing in the grep for gap phrases pointed there.
- Exact column-level persistence of agent-plugin metadata (which artifact metadata keys hold `harnesses`/`components`) was not traced in the handler.
- I did not verify behaviour by running anything (constraint: no builds).

---

## Q2. Which phases/milestones are done, and what is explicitly "not yet", "future", deferred or TODO?

### Takeaway
The MCP work is labelled Phase 1 / 2 / 3 in code and docs and all three phases are implemented (tracking issue #5253). There is no "Phase 4" anywhere. Explicit open gaps are few and specific; the richest "planned" list is in the Agent Plugins design doc (Skills repositories, content policy, attestation verification, Virtual repos).

### Cited Findings

**Phases**
- Phase markers found (grep over mcp sources, migrations and docs): "Phase 1" x2, "Phase 2" x5, "Phase 2 and 3" x2, "Phase 2/3" x11, "Phase 3" x9; no higher phase. Examples: write path "Phase 2 and 3" — docs/mcp-registry.md:932, 1623; lint "Phase 2" — backend/src/services/mcp_lint.rs:1; MCPB "Phase 3" — backend/src/services/mcpb.rs:1; namespace proofs/grants "Phase 3" — backend/migrations/325_mcp_namespace_proofs.sql:1, backend/src/services/mcp_namespaces.rs:1; sandbox "Phase 3" — backend/src/bin/mcp_introspector/sandbox.rs:1; Virtual "Phase 2" — backend/src/api/handlers/mcp_virtual.rs:1.
- Migration 321's comment "Hosted (Local/Staging) in this release; Remote/Virtual follow" (backend/migrations/321_mcp_format.sql:2) is historical: Remote and Virtual are implemented (docs/mcp-registry.md:17-21; migration 322; handlers mcp_remote.rs, mcp_virtual.rs).
- First commits: `c3a650e1` 2026-11-03 "feat(agentplugins): Agent Plugins repositories ... (#5251) (#5256)"; `4542321b` 2026-11-04 "feat(mcp): MCP Registry repository type (hosted, Remote, Virtual, registry API v0.1) (#5257)"; `e94ef198` 2026-11-05 "feat(scan): a model-file scanner for pickle, safetensors and GGUF (#5285) (#5337)"; `8bb09c01` 2026-11-05 agentplugins Remote (#5289) (#5334); `88f23c51` 2026-11-05 MCP seed (#5409) (git log). 58 commits mention "mcp" in their message.
- Hugging Face proxy guide dates from 1.11.0 (#3135) — CHANGELOG.md:1971 (section header `## [1.11.0] - 2026-10-11` at :1909).

**Explicit gaps: MCP registry**
1. "Not in this release: Drift detection for tag writes made by promotion and migration imports (pushes and Remote refreshes are covered)" — docs/mcp-registry.md:894-897.
2. Upstream's ownership proofs (DNS, GitHub OIDC, `mcpName` in `package.json`) "are not applied"; repository permissions decide who may publish — docs/mcp-registry.md:270-272. Namespace proofs exist only as recorded evidence that "grants nothing" — :383-386.
3. Every `/auth/*` route other than `github-oidc` (`none`, `github-at`, `dns`, `http`, ...) answers `501 mcp_auth_not_supported` — docs/mcp-registry.md:52, 293-294.
4. "Claude Code has no registry subscription; configure servers directly" — docs/mcp-registry.md:421-422 (a client-side limitation; AK ships no generator of Claude Code/Cursor MCP config from the registry in this repo).
5. Registry search is name-substring only (min 3 chars) — docs/mcp-registry.md:32; no search over descriptions, tools or capabilities on the `/v0.1` surface.
6. Remote probe: only `streamable-http` remotes with a concrete URL; "Legacy `sse` remotes are not probed"; templated URLs and URLs with userinfo are not probed — docs/mcp-registry.md:2724.
7. Sandbox run: only stdio `packages[]` of type `npm`, `pypi` or `oci` (not NuGet, Cargo or `mcpb`) — docs/mcp-registry.md:2725.
8. Introspection never executes tools: `tools/call`, `resources/read`, `prompts/get` "are refused in code" — docs/mcp-registry.md:2948-2951; hence no behavioural/dynamic analysis. "What a probe cannot catch": a server can detect the probe and answer differently — :3165-3184. "No snapshot ever marks a server safe" — :2427-2431.
9. Probes carry no credentials, so auth-gated servers yield `auth_required` and no tool list — docs/mcp-registry.md:2591-2593, 2935-2936.
10. "The repository ships no container image for the worker; build it with `cargo build --release --bin ak-mcp-introspector`" — docs/mcp-registry.md:3208-3209; not built into the backend image — backend/Cargo.toml:11-13.
11. Lint is "offline and deterministic: no network, no model" — docs/mcp-registry.md:2240-2241; `injection_phrase` is pattern/phrase based and "Decision 13: `review`, never `block`" — :2292.
12. MCPB signature trust is a fingerprint allowlist, "not a trust store"; only RSA/SHA-256 accepted — docs/mcp-registry.md:1371-1380.
13. `POST /validate` on a Virtual answers `501` — docs/mcp-registry.md:1175; the holds listing answers `404` on a Virtual — :2187-2188.
14. Timing side channel between held and missing versions is "narrowed, not closed" — docs/mcp-registry.md:806-814.
15. Age gate does not exist for OCI and NuGet backing packages — docs/mcp-registry.md:857.
16. CI coverage gap stated in the workflow: "Not covered here ...: npm and PyPI guests, which install from a running Artifact Keeper, and the Kubernetes launcher" — .github/workflows/mcp-sandbox.yml:16-17.
17. Sandbox residual risk: "a guest can still talk to the AK instance it installs from ... gVisor reduces but does not remove kernel attack surface" — docs/security/mcp-sandbox.md:26-29.

**Explicit gaps: Agent Plugins**
1. Virtual repositories "Not yet" — docs/agent-plugins.md:27, 101; backend/src/api/handlers/agent_plugins.rs:25, 105.
2. "Not supported yet (#5289): Virtual repositories merging hosted and Remote members, proxying a GitHub-hosted marketplace (git sources would have to be re-archived, which changes the SHA-256), and scan-on-proxy for agent plugin archives" — docs/agent-plugins.md:380-383.
3. "Virtual repositories, Remote repositories of a GitHub-hosted marketplace, content policies (deny hooks, `bin/`, MCP), Gemini CLI and OpenCode installers, and signature verification on install are not supported yet" — docs/agent-plugins.md:488-490.
4. Design non-goals "tracked as follow-ups": remote and virtual repositories, per-repository content policy (deny hooks / bin / MCP), **Skills repositories (ClawHub protocol)**, Gemini CLI and OpenCode harness installs, signing and attestation verification on install — docs/plans/2026-11-03-agent-plugins-design.md:29-32.
5. "Follow-ups to file after A merges": GitHub-hosted marketplace remote (clone and re-archive), virtual repositories, per-repository content policy (`deny_hooks`, `deny_bin`, `deny_mcp`, `require_harness`), attestation verification in `ak agent plugins install`, "Skills repositories (ClawHub v1 API, revisits #1644 now that a client protocol exists)", Gemini harness installer — docs/plans/2026-11-03-agent-plugins-design.md:464-470.
6. CLI naming reserves a future command: "`ak agent plugins <subcommand>`; the `agent` group leaves room for a later `ak agent skills`" — docs/plans/2026-11-03-agent-plugins-design.md:338-339.
7. Gemini: "detected and recorded; no index or installer" — docs/agent-plugins.md:69. A Standard-layout plugin's `mcp.json` "is not read by Claude Code, which only reads `.mcp.json`" — :215-216.
8. Component metadata is recorded so that "content policy (deny hooks, `bin/`, MCP) needs no re-index" (i.e. the data is there, the policy is not) — backend/src/formats/agent_plugins.rs:238.
9. Risk noted: "Claude Code behaviour is documented, not tested against a live https endpoint in CI" — docs/plans/2026-11-03-agent-plugins-design.md:474-476.

**Explicit gaps: Hugging Face / model scanning**
1. "Models only. Datasets and Spaces ... are not proxied" — docs/huggingface.md:305-308 (a `Dataset` kind exists in the path parser enum, backend/src/formats/huggingface.rs:11-18, but no dataset routes are documented).
2. "No Hub search or account calls"; `whoami`, `paths-info`, repository creation and the commit/upload API "are not implemented"; `upload_file`/`upload_folder`/`create_commit` do not work — docs/huggingface.md:247-250, 309-313.
3. Xet storage hidden from clients — docs/huggingface.md:314-318.
4. "Virtual repositories route downloads only"; `snapshot_download`/`hf download` fail against a Virtual — docs/huggingface.md:319-325.
5. "Files proxied by a Remote repository are not judged yet (Hugging Face has no scan-on-proxy)" — docs/huggingface.md:294-295; "scan-on-proxy for Hugging Face is #4097" — docs/security/model-file-scanning.md:144-145.
6. Scanner does not catch: malicious/backdoored weights; GGUF chat-template *content* ("Only the size of a GGUF chat template is judged in this release, not its Jinja"); ONNX, Keras, TensorFlow SavedModel, NumPy object arrays, compressed joblib; nested archives — docs/security/model-file-scanning.md:137-151.
7. Supported surface "is derived from the handler ... not from an exhaustive run of every `huggingface_hub` call against a live instance" — docs/huggingface.md:300-303.

**TODO/FIXME scan**
- Grep for `TODO|FIXME|not yet|future work|unimplemented|not supported yet` over all mcp*, agent_plugins, huggingface, model_file_scanner and introspector sources found no TODO/FIXME; only the agentplugins Virtual refusal (handlers/agent_plugins.rs:25, 105) and unrelated prose.

### Inferences
- The only issue numbers that denote *future* AI work are #4097 (HF scan-on-proxy), #1644 (Skills repositories, to be "revisited") and the residual part of #5289 (agentplugins Virtual / GitHub marketplace / scan-on-proxy). #5253 (MCP), #5251 (agent plugins), #5285 (model scanner) are delivered.
- There is no documented plan for a "Phase 4" of MCP; the feature is presented as complete apart from gap 1.

### Gaps
- Issue bodies were not consulted (constraint: `gh` only for thasami/artifact-keeper, and the fork's issue tracker was not queried), so the state of #1644 / #4097 / #5289 upstream is unknown.

---

## Q3. Does Artifact Keeper itself speak the Model Context Protocol as a server?

### Takeaway
**No.** The backend process exposes no JSON-RPC `initialize` / `tools/list` / `tools/call` endpoint, no Streamable HTTP MCP endpoint and no stdio MCP server; there is no MCP SDK crate in the dependency tree. AK (a) hosts a *catalog* of MCP servers (registry REST API v0.1) and (b) ships a separate worker binary that is an MCP *client* limited to discovery/list methods.

### Cited Findings
- The docs say so directly: an `mcp` repository "is not the MCP protocol itself ... The registry only says which servers exist and how to run them" — docs/mcp-registry.md:10-12.
- Protocol-term grep across `backend/src`, `backend/Cargo.toml`, `Cargo.toml`, `deploy`, `docs`, `scripts`, `.github`:
  - `jsonrpc` appears only in `backend/src/bin/mcp_introspector/{stdio,protocol,http}.rs`.
  - `tools/call` appears only in `bin/mcp_introspector/{stdio,main,protocol}.rs` and docs, always as "never sent": backend/src/bin/mcp_introspector/main.rs:7; protocol.rs:7-8; test assertion stdio.rs:175.
  - `tools/list` appears in the introspector files, plus one doc comment in backend/src/services/mcp_settings.rs:63 ("Remote `tools/list` probe from the isolated introspector").
  - `Mcp-Session-Id`, `MCP-Protocol-Version`, `notifications/initialized`, `resources/list`, `prompts/list`, `"initialize"`: introspector files and docs only.
  - `rmcp`: no hit anywhere. Strict Cargo.lock search for `rmcp`, `mcp*`, `*-mcp` crate names: none (943 packages in Cargo.lock).
- The server process does not even link the client: "the backend server process never connects to an MCP server, never starts one, and does not link this code" — backend/src/bin/mcp_introspector/main.rs:3-4; "The backend never talks to an MCP server" — backend/src/services/mcp_introspection.rs:3; "nothing in the backend process connects to an MCP server" — backend/migrations/324_mcp_capability_snapshots.sql:18-19.
- Two binaries only: `artifact-keeper` (src/main.rs) and `ak-mcp-introspector` (src/bin/mcp_introspector/main.rs) — backend/Cargo.toml:7-16.
- The `text/event-stream` hits in the backend are AK's own domain-event SSE stream (`/api/v1/events/stream`), not MCP Streamable HTTP — backend/src/api/handlers/events.rs:264-265; CHANGELOG entry for #5393 ("`GET /api/v1/events/stream` ...") in the 1.12.0 Security section.
- The introspector as MCP client: only `server/discover`, `initialize`, `notifications/initialized`, `tools/list`, `resources/list`, `prompts/list` are in `ALLOWED_METHODS`, and `request()`/`notify()` assert membership — backend/src/bin/mcp_introspector/protocol.rs:25-32, 306-313, 376-377. Server-to-client requests (`roots/list`, `sampling/createMessage`, `elicitation/create`) are answered "method not found" (-32601) — stdio.rs:3-4, 76-77.
- AK is not an MCP gateway either: every "gateway" mention in docs/mcp-registry.md refers to *third-party* gateways reporting inventories (Docker MCP Gateway / ToolHive, `gateway_reported`) or to the sandbox's `ak-gateway` TCP forwarder container — docs/mcp-registry.md:2437, 3114-3115, 3157-3163; backend/src/bin/mcp_introspector/adapters.rs:1-11.
- Machine-readable surfaces AK *does* expose (non-MCP): REST with an OpenAPI spec generated by utoipa and served at `/api/v1/openapi.json` (only when `ENABLE_SWAGGER=true`), exported on release tags and pushed to the `artifact-keeper-api` repo for five SDK generators — ARCHITECTURE.md:137-154; gRPC on port 9090 with `SbomService`, `CveHistoryService`, `SecurityPolicyService` — ARCHITECTURE.md:10-11, 45; backend/proto/sbom.proto:8, 38, 53; webhooks (e.g. `artifact.uploaded`) — docs/mcp-registry.md:889; SSE event stream (above).

### Inferences
- "AK as an MCP server" (an agent querying/operating the registry via `tools/list`/`tools/call`) is therefore a genuinely unoccupied feature slot in this codebase. The pieces an MCP server would wrap already exist: a broad annotated REST API (OpenAPI), scoped API tokens (`read:artifacts`, `write:artifacts`, `read:repositories`, `write:repositories`, `trigger:sync`, `mcp:introspect` seen in docs/mcp-registry.md:1857-1858, 1879-1881 and backend/src/services/token_service.rs:110, 169), per-repository visibility, and audit.
- An "AK MCP gateway" (proxying live MCP traffic, enforcing the catalog at call time) is likewise absent; today enforcement is at *install/discovery* time (registry `404` for held servers) and relies on client allowlists (docs/mcp-registry.md:1689-1691).

### Gaps
- Sibling repositories (`artifact-keeper-cli`, `artifact-keeper-web`, others) are not checked out here; whether any of them ships an MCP server (e.g. an `ak mcp serve` command) cannot be determined from this repo. No reference to such a thing exists in this repo's docs (grep for "mcp gateway", "A2A", "assistant", "ai agent" in docs returned only the Docker MCP Gateway line).

---

## Q4. Does the codebase call any LLM / GenAI provider, or contain embeddings / vector / semantic search / RAG / prompt templates / AI config?

### Takeaway
**No to all.** There is no LLM provider client, no embedding or vector code, no pgvector, no RAG, no prompt templates and no AI-related configuration settings. Every keyword hit is a package name in a test fixture, a media type, a comment, or an unrelated word.

### Cited Findings
- Word-boundary, case-insensitive counts over `backend/src`, `backend/migrations`, `backend/Cargo.toml`, `Cargo.toml`: `llm` 0, `llms` 0, `genai` 0, `bedrock` 0, `vertexai` 0, `vllm` 0, `langchain` 0, `pgvector` 0, `qdrant` 0, `weaviate` 0, `pinecone` 0, `chat/completions` 0, `api.openai.com` 0, `api.anthropic.com` 0, `generativelanguage` 0, `bedrock-runtime` 0, `text-embedding` 0.
- `openai` (21 hits) are all identifiers in tests/comments: Hugging Face test model ids `openai/whisper-large-v3`, `openai-community/gpt2` — backend/src/api/handlers/huggingface.rs:3871-3872, 4546, 4732, 5271; npm scoped-package examples `@openai/codex` in doc comments — backend/src/api/handlers/npm.rs:1020, 1023, 1157-1158; a credential-name sample `"OPENAI_APIKEY"` in a list of secret-looking names for the sandbox placeholder rule — backend/src/bin/mcp_introspector/sandbox/source.rs:1192.
- `anthropic` (2 hits): the MCPB signer package name `@anthropic-ai/mcpb` in a comment — backend/src/services/mcpb.rs:5; the reserved marketplace name `anthropic-marketplace` — backend/src/formats/agent_plugins.rs:54.
- `ollama` (1 hit): an OCI layer media type string `application/vnd.ollama.image.model` in an OCI manifest fixture ("Model blobs under a Docker image config") — backend/src/api/handlers/oci_v2.rs:40680-40686. `llama` hits: GGUF fixtures/comments about llama.cpp chat templates — backend/src/services/model_file_scanner.rs:105, 1673, 2055.
- `embeddings` (1 hit): Unicode *bidi embeddings* in a comment — backend/src/formats/mcp.rs:564.
- "vector"/"semantic" hits are PostgreSQL full-text search (`artifacts.search_vector`, `to_tsvector`, `to_tsquery`) and ordinary English — backend/src/services/search_service.rs:188-201. The only `CREATE EXTENSION` in migrations is `pg_trgm` — backend/migrations/004_artifacts.sql:2. Search backends are Postgres FTS and OpenSearch (crate `opensearch`, backend/Cargo.toml:206); no kNN/dense-vector usage was found in `opensearch_service.rs` (grep for `knn|dense|vector|semantic` returned nothing there).
- Case-insensitive `llm` substring hits are the words "enrollment"/"EnrollmentRequired"/"allMembers" (TOTP code) and base64 noise in sigstore test data, not LLM references (extracted-word frequency: `enrollment` 96, `enrollmentrequired` 6, `allmembers` 5, ...).
- Cargo.lock strict search for `rmcp`, `mcp*`, `async-openai`, `openai*`, `anthropic*`, `ollama*`, `llm*`, `langchain*`, `aws-sdk-bedrock*`, `pgvector`, `qdrant*`, `fastembed`, `candle*`, `tokenizers`, `tiktoken*`, `ort`, `hf-hub`, `rig-core`, `genai`: none found.
- `backend/src/config.rs` contains no `mcp`, `llm`, `openai`, `anthropic`, `embedding` or `ai_` setting (grep; the single hit at :1511 is the word "enrollment"). MCP env vars are read ad hoc: `MCP_DEFAULT_REPO` (backend/src/main.rs:1564), `MCP_REMOTE_SYNC_INTERVAL_SECS` (backend/src/services/mcp_remote.rs:2550), `MCP_TRUSTED_BUNDLE_SIGNERS` (backend/src/services/mcpb.rs:61), `MCP_NAMESPACE_PROOF_DOH_URL` (backend/src/services/mcp_namespace_proofs.rs:170), plus `AK_MCP_SANDBOX_*` / `AK_MCP_INTROSPECTOR_*` for the worker (docs/mcp-registry.md:2903-2904, 3108-3116).
- The one place where LLM-relevant *content* is analysed is deliberately model-free: the MCP lint is "A deterministic, offline lint ... No network, no model: the same input always yields the same findings" — backend/src/services/mcp_lint.rs:3-7; its `injection_phrase` rule matches fixed phrases/tags such as "ignore previous instructions", "system prompt", `<|im_start|>`, `[INST]` — docs/mcp-registry.md:2292; backend/src/services/mcp_lint.rs:340.
- The model-file scanner is also purely structural (opcode walk, header checks) and explicitly cannot see malicious weights or judge chat-template content — docs/security/model-file-scanning.md:10-13, 139-143.
- Process-only AI usage (not product code): `.claude/agents/dependency-health.md` and `.claude/agents/security-auditor.md` are Claude Code sub-agent prompt files for maintainers (dependency-health.md:1-11; security-auditor.md:1-11); an audit document classified 641 issues "by an LLM panel (22 agents ...)" — docs/audits/honest-issue-analysis-2026-06-04.md:4, 163.

### Inferences
- Any GenAI feature (LLM-assisted triage of lint/scan findings, semantic search over the catalog, natural-language policy authoring, summaries of capability diffs) would be net-new: new dependency, new configuration surface, new egress path. The project's strong air-gap/disconnected stance (model scanner "works the same inside a disconnected enclave", docs/security/model-file-scanning.md:10-12; lint "no network, no model") suggests such a feature would need to be optional and provider-pluggable (including local endpoints) to fit the codebase's conventions.
- Existing deterministic signals that an LLM feature could consume without new collection work: `mcp_capability_snapshots.tools/resources/prompts/instructions` JSONB, capability diffs, `mcp_lint` findings, `tool_drift` findings, agent-plugin `components` metadata, model-scan findings.

### Gaps
- Sibling repos (web UI, CLI, site) were not inspected; the web UI could in principle contain AI features that this repo does not reveal. Nothing in this repo's docs suggests so.

---

## Q5. What does `ak-mcp-introspector` do, which protocol revisions/transports does it speak, what is recorded, what happens with capability diffs, and what does `mcp_lint` check?

### Takeaway
The introspector is an isolated, credential-less (towards MCP servers) worker that claims jobs over AK's HTTP API, lists a server's tools/resources/prompts (never calls them) over Streamable HTTP (remote probe) or stdio in a gVisor/Kata sandbox (package run), and posts the result. AK stores snapshots, computes hashes and diffs, raises `tool_drift` findings that flow into the normal scan-policy gate and the web approval queue, and lints all agent-facing text with a deterministic rule set (`ak-mcp-lint/3`).

### Cited Findings

**Binary and subcommands**
- Separate binary of the backend crate, not in the backend image, holds no DB/storage credentials — docs/mcp-registry.md:2897-2900; backend/Cargo.toml:11-16; worker.rs:1-6.
- Subcommands: `run [--sandbox] [--once] [--poll-secs]`, `probe <url>`, `convert --from <inventory> <file>`, `push --from ... --repo --server --version <file>`, `render-sandbox <job.json>`, `sandbox-probe <job.json>` — docs/mcp-registry.md:2902-2911; backend/src/bin/mcp_introspector/main.rs:10-21, 48-108.
- Modules: `adapters`, `http`, `protocol`, `sandbox` (+ `sandbox/source.rs`), `stdio`, `worker` — main.rs:25-30.

**Protocol (as an MCP client)**
- Modern revision `2026-07-28` via `server/discover`; legacy fallback to `initialize` with `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05`, then `notifications/initialized`, then `tools/list`, `resources/list`, `prompts/list` following `nextCursor` — backend/src/bin/mcp_introspector/protocol.rs:1-3, 21, 23, 25-32; docs/mcp-registry.md:2938-2946. Max 50 pages (protocol.rs:39), 1000 items per list, 1 MiB per response, 10 s connect / 30 s request / 30 s whole probe — docs/mcp-registry.md:2930-2931; http.rs:30-31.
- Transports: Streamable HTTP (JSON and SSE answers both read) for remote probes — http.rs:1-10; stdio for sandbox guests — stdio.rs:3-4; protocol code is "Transport-agnostic (streamable HTTP or stdio)" — protocol.rs:3.
- Client identity: `clientInfo.name = ak-mcp-introspector` (protocol.rs:33), `User-Agent: ak-mcp-introspector/<version> (+<docs>; capability probe; never calls tools)` (http.rs:34-40); empty client capabilities; never a publisher header or credential — docs/mcp-registry.md:2932-2936.
- Hard method allowlist; `tools/call`, `resources/read`, `prompts/get` refused in code — protocol.rs:7-8, 25-32, 313; docs/mcp-registry.md:2948-2951.
- Egress/SSRF: `validate_outbound_url`, `SsrfGuardResolver` (re-check at connect), redirects refused, proxy env ignored; worker refuses to start if private-IP allowances are set — docs/mcp-registry.md:2925-2929; http.rs:3-10.
- Response/session integrity violations end the probe as `refused` (`response_id_mismatch`, `duplicate_response`, `unexpected_batch`, `session_id_changed`, `session_id_invalid`) — docs/mcp-registry.md:2953-2972.

**Sandbox runner**
- npm: `npx --yes --registry=<AK repo>`, default image `node:22-alpine` pinned by digest; PyPI: `uvx --no-config --default-index <AK>/simple`, default image `ghcr.io/astral-sh/uv:python3.12-alpine`; OCI: the AK-served digest-pinned image with no network — docs/mcp-registry.md:2977-2994. "Only what AK serves is run"; publisher `runtimeArguments` dropped; secrets replaced by `AK_PLACEHOLDER_<NAME>`; 120 s wall clock — :2996-3004.
- Runtime must be gVisor (`runsc`, default) or Kata unless `AK_MCP_SANDBOX_ALLOW_DEFAULT_RUNTIME=true`; rootless Podman default engine; per-guest internal network whose only other member is a forwarder to AK; `--read-only`, uid 65532, `--cap-drop=ALL`, `no-new-privileges`, pids/memory/cpu limits — docs/mcp-registry.md:3108-3145. External runner hook `AK_MCP_SANDBOX_COMMAND` (Firecracker launcher, Kubernetes job wrapper) — :3146-3155.
- Reference deployments: systemd unit, compose network file, nginx forwarder config, Kubernetes manifests (deployment, launcher script, NetworkPolicy, RBAC, gVisor RuntimeClass), sandbox-check scripts — `deploy/mcp-introspector/**` (14 files); threat model — docs/security/mcp-sandbox.md:15-29. CI: `.github/workflows/mcp-sandbox.yml` runs a real sandboxed probe under gVisor on changes to the worker and weekly — mcp-sandbox.yml:3-17, 33-36.
- Inventory adapters (`convert`/`push`, stored as `gateway_reported`): `docker-gateway`, `docker-catalog`, `toolhive`, `static` (e.g. Cisco MCP Scanner static JSON) — docs/mcp-registry.md:3157-3163; adapters.rs:1-11.

**Job queue and worker API**
- Job kinds: `remote_probe` (per `streamable-http` remote; opt-in `mcp_probe_remotes: off|hosted_only|all`, default off; re-queued every `max(ttlMs, 6 h)` for the latest version and versions published in the last 30 days) and `sandbox_run` (per stdio npm/pypi/oci package; opt-in `mcp_sandbox_introspection: on`; never re-queued) — docs/mcp-registry.md:2722-2725, 1649, 1653. Jobs are handed out only while the version is servable.
- 3 attempts, exponential backoff, 10-minute lease, scheduler pass every 15 minutes — docs/mcp-registry.md:2727-2735. Fair claim order across repositories — :2772-2776.
- Token scope `mcp:introspect` (admin-only to mint; `*`/`admin` tokens and interactive sessions do not qualify) — docs/mcp-registry.md:2780-2782; backend/src/api/handlers/mcp_capabilities.rs:48; backend/src/services/token_service.rs:110, 169. Claims bound to the worker principal (#5465), repo-scoped tokens (#5460), atomic completion with re-validation of the serve gate under locks (#5389, #5461-#5463, #5533) — docs/mcp-registry.md:2737-2811.

**What is recorded (capability snapshots)**
- A snapshot = `tools`, `resources`, `prompts` ("MCP spec objects, stored as received") + `instructions`, with provenance — docs/mcp-registry.md:2424-2426. Five sources: `publisher_declared` (`_meta["com.artifactkeeper/capabilities"]` or MCPB manifest), `ci_reported`, `gateway_reported`, `remote_probe`, `sandbox_run` — :2433-2439; backend/src/services/mcp_capabilities.rs:6-12.
- "Current" snapshot precedence: `sandbox_run` > `remote_probe` > `gateway_reported` > `ci_reported` > `publisher_declared`, freshest successful — docs/mcp-registry.md:2441-2449. Dedup of repeats and retention of the newest 20 per (version, source, origin) — :2456-2472.
- Hashing: per-item hash over identity members (tools: `name, title, description, inputSchema, outputSchema, annotations`; ...), order-independent; `toolsHash` and `contentHash` — docs/mcp-registry.md:2514-2520.
- Fields exposed by `GET .../capabilities`: `source`, `provenance`, `origin`, `authState`, `outcome`, `protocolVersion`, `observedAt`, `lastSeenAt`, `ttlMs`, `cacheScope`, `counts`, hashes, `workerVersion`, `details {era: modern|legacy, serverInfo, ...}`, plus `introspection.jobs` for members/admins, and a standing `notice` that capability lists are untrusted — docs/mcp-registry.md:2553-2611.
- CI/gateway reporting route `POST .../capabilities` (needs `write:artifacts` + namespace gate; body up to 1 MiB) — docs/mcp-registry.md:2613-2665.

**What is done with diffs**
- `GET .../capabilities/diff` returns added/removed/changed tools, resources, prompts, `instructionsChanged`, a `summary.text`, and `destructiveAdded` (tools newly carrying `destructiveHint: true`) — docs/mcp-registry.md:2667-2706. "The approval queue calls this with the `artifact_id`'s version and shows `summary.text`" — :2707-2708. Snapshots "feed the Tools tab, the approval queue's tool diff and the `tool_drift` finding" — :2426-2427.
- Drift: when a new successful snapshot's `contentHash` differs from the previous one of the same source, AK records a `tool_drift` finding (an `external` scan result, scanner `ak-mcp-capabilities`, class `policy`) and audits `MCP_TOOLS_DRIFT`; severity `high` for `remote_probe`/`sandbox_run` ("the remote rug pull"), `medium` for CI/gateway, `low` for declared — docs/mcp-registry.md:2522-2536. Because it is a normal finding, "A version whose repository has a scan policy that blocks on `high` is therefore held until the finding is acknowledged" — :2537-2538.
- Remote-registry *document* drift is a separate mechanism: changed upstream bytes never overwrite a stored version; a `name@version` row goes to `review` with `contentDrift`, the version is held until an administrator re-approves — docs/mcp-registry.md:1789-1796.

**What `mcp_lint` checks** (scanner version `ak-mcp-lint/3`, scan type `mcp_lint`) — docs/mcp-registry.md:2329-2330
- Inputs: server.json `title`, `description`, package `runtimeArguments`/`packageArguments`/`environmentVariables`/transport `headers`, remotes' `url`/`headers`/`variables`, declared capabilities, MCPB bundle tools/prompts, OCI pins and image labels, `statusMessage`; also every stored reported/observed capability snapshot — docs/mcp-registry.md:2240-2259.
- Rules — docs/mcp-registry.md:2288-2313:
  - `secret_literal` (block): recognisable credentials (AWS, GitHub, GitLab, npm, PyPI, Slack, Stripe, Google, `sk-` keys, JWT, PEM), high-entropy literals in value positions, passwords in URL user-info.
  - `secret_unmarked` (review): credential-named inputs without `isSecret: true`.
  - `injection_phrase` (review, never block): "ignore previous instructions", "you must", "do not tell the user", "system prompt", pseudo-tags, comments, chat role tags, credential-file references.
  - `hidden_text` (block; class `malicious`): control, bidi, zero-width, Unicode tag characters.
  - `dangerous_args` (block/review): registry-rerouting flags, `--privileged`, host-root or Docker-socket mounts, host namespaces, `LD_PRELOAD`/`NODE_OPTIONS`/`PYTHONPATH`.
  - `remote_url_shape` (review/warn): template variable in host, IP literals, localhost, plain http, internal hostnames.
  - `oci_tag_digest_mismatch` (warn), `oci_label_mismatch` (warn, or refusal under `mcp_require_oci_label`), `mcpb_missing_sha` (block/review).
  - `destructive_tool` (warn/review: destructive name contradicting `readOnlyHint`/`destructiveHint`), `shell_like_tool_name` (review), `confusable_name` (review; UTS #39 skeleton via the `unicode-security` crate, backend/Cargo.toml:246).
- Action mapping: `block` -> `critical` (hosted publish refused `422 mcp_lint_blocked`), `review` -> `high`, `warn` -> `low`; findings acknowledged through `POST /api/v1/security/findings/{id}/acknowledge` — docs/mcp-registry.md:2315-2325. Findings stored in `scan_results`/`scan_findings` with `source = mcp_lint/<source>` — :2329-2346; backend/src/services/mcp_lint.rs:9-22.
- Health roll-up endpoint combines backing-package scan counts/score/grade with lint counts into `ok|warning|critical|unknown` — docs/mcp-registry.md:2373-2420.

### Inferences
- The capability-snapshot store is effectively a structured, versioned, provenance-tagged corpus of tool schemas, descriptions, prompts and server instructions for every approved MCP server. It is the natural input for any future semantic search, risk summarisation or policy feature; today it is used only for display, diffing, drift findings and regex-style lint.
- Because introspection is opt-in (both settings default `off`) and needs a separately built and deployed worker (no image shipped), many installations probably only have `publisher_declared` snapshots. That is an adoption gap rather than a functional one.
- The lint's prompt-injection detection is phrase/pattern based and capped at `review`; there is no classifier, no semantic similarity and no tool-shadowing/cross-server collision analysis beyond `confusable_name` within a snapshot.

### Gaps
- I read protocol.rs/stdio.rs/http.rs/main.rs/adapters.rs/worker.rs/sandbox.rs only by header comments and key constants, not every function; behavioural claims above are cited to the docs where the code was not read.
- Whether `tool_drift` and lint findings surface in notifications/webhooks beyond the generic scan-finding paths was not traced.

---

## Q6. Is there an `ak` CLI or a web UI in this repo? Which other org repos are referenced?

### Takeaway
Neither lives here. This repo is the backend (two binaries). The `ak` CLI is the separate `artifact-keeper-cli` repo, the web UI is `artifact-keeper-web`, and the OpenAPI spec feeds an `artifact-keeper-api` repo with five generated SDKs.

### Cited Findings
- `backend/src/cli/` is only the server's own subcommands (`db_migrate`, `healthcheck`, `migrate`, `migrate_runner`) — backend/src/cli/mod.rs:3-6. No `ak` binary is defined (bins: backend/Cargo.toml:7-16).
- `ak` CLI = `artifact-keeper-cli`: "## 9. `ak` CLI (`artifact-keeper-cli`)" with `ak agent plugins {publish,install,list,update,uninstall,search,delete}` — docs/plans/2026-11-03-agent-plugins-design.md:113, 336-345; `ak config export|plan|apply` "in artifact-keeper-cli" — docs/config-as-code.md:207; user-facing usage `ak agent plugins install/publish/list` — docs/agent-plugins.md:14-15, 459-463, 472.
- Web UI: "Frontend removed: Moved to separate repository (artifact-keeper-web)" — CLAUDE.md:409; source/image/deployment table and the note that web `1.11.2` "predates the MCP UI ... The first web release with MCP views will be the next one, 1.12.0" — REDTEAM.md:151-154, 206-208. The web repo has an MCP stored-content Playwright suite covering "the MCP repository views, the catalog, server detail, each tab and each capability panel, curation, the audit log" — REDTEAM.md:163-171. Agent-plugins web work is planned in `artifact-keeper-web` (`constants.ts`) — docs/plans/2026-11-03-agent-plugins-design.md:371.
- Docs site: `artifact-keeper-site` — docs/plans/2026-11-03-agent-plugins-design.md:379, 459.
- Test/release-gate repo: `artifact-keeper-test` — CLAUDE.md:335; CONTRIBUTING.md:192; RELEASING.md:174.
- API/SDKs: spec "pushed to the artifact-keeper-api repo -> five SDK generators (TypeScript, Kotlin, Swift, Rust, Python) -> consumed by web, iOS, and Android" — ARCHITECTURE.md:151-153.
- IaC: `artifact-keeper-iac` — RELEASING.md:205. WASM example plugin: `artifact-keeper-example-plugin` — CONTRIBUTING.md:147.
- Mobile apps and others (names found by repo-wide grep, counts only, file:line not pinned): `artifact-keeper-ios` (12), `artifact-keeper-android` (7), `artifact-keeper-scanner-adapter` (16), `artifact-keeper-openscap` (9), `artifact-keeper/trivy` (35), `artifact-keeper/ci-mirror` (42). `.claude/agents/dependency-health.md:5-9` describes the ecosystem as backend, CLI, plugin, web, site, iOS, Android.
- The five-PR delivery plan for agent plugins names the repos touched by one feature: artifact-keeper, artifact-keeper-test, artifact-keeper-cli, artifact-keeper-web, artifact-keeper-site — docs/plans/2026-11-03-agent-plugins-design.md:453-459.

### Inferences
- A new MCP/GenAI feature that needs a CLI verb, a UI panel or SDK exposure is a multi-repo change (the agent-plugins plan is the template). A backend-only feature surfaced through the REST API/OpenAPI automatically reaches the generated SDKs.
- `ak` CLI already has an `agent` command group; an MCP-related CLI surface (e.g. writing MCP client config from the registry, or a local stdio MCP server wrapping the AK API) would have a natural home there, but that repo's current state is unknown.

### Gaps
- No Helm chart repository reference was found in the handful of top-level docs I pinned (README.md, ARCHITECTURE.md, CLAUDE.md, CONTRIBUTING.md, RELEASING.md, TESTING.md); I did not search the whole tree specifically for a chart repo name, so "no Helm chart repo" is not established.
- Contents and current feature set of `artifact-keeper-cli` and `artifact-keeper-web` are unknown (not checked out; `gh` access to other repos is denied in this session).

---

## Q7. Roadmap hints about AI / MCP / agents (CHANGELOG, unreleased fragments, release notes, plans, README)

### Takeaway
There is no forward-looking AI roadmap in the repo. The only stated future items are the Agent Plugins follow-ups (notably Skills repositories and content policy), Hugging Face scan-on-proxy (#4097) and the single MCP "not in this release" item. Nothing mentions AK as an MCP server, an MCP gateway, A2A, LLM features, assistants or semantic search.

### Cited Findings
- 1.12.0 (2026-11-17) is the AI-ecosystem release: "The headline additions are an **MCP Registry** repository format with Local, Remote and Virtual registries, capability introspection in an isolated sandbox, and lint (#5253), hosted **Agent Plugins** repositories for coding-agent plugin marketplaces ..." — .github/release-notes/1.12.0.md:3; MCP section — .github/release-notes/1.12.0.md:131-139. CHANGELOG "Added" entries: Agent Plugins (#5251) CHANGELOG.md:507; MCP gates/provenance :511; capability snapshots + introspection worker :513; lint + health :517; MCP Registry format :519; Remote MCP :523; Virtual MCP + GitHub Actions login + namespace grants :525; resolve through Remotes, tombstones, validate/edit/delete, MCPB bundles :529; model-file scanner (#5285, #3013) :535; Agent Plugins Remote (#5289) :543; HF upstream-filter guide (#5290, #840) :545.
- Since 1.12.0 the MCP entries are fixes only: #6249 (CHANGELOG.md:75), #6388 (CHANGELOG.md:91); git log shows fix commits through 2026-11-23.
- `changes/unreleased/` (124 fragments) contains only two AI-adjacent fragments, both fixes: `6390-mcp-sync-status-interrupted-pass.md` (#6390) and `6652-hf-remote-listing-at-sha-revalidates.md` (#6652). The other grep hits there (`4183`, `5526`, `6276`, `6383`, `6433`) are unrelated (conda, zip entry count, wasmtime, upload metadata, proxy cache gate).
- Planned/future statements (all cited in Q2): Skills repositories via ClawHub v1 API revisiting #1644, `ak agent skills`, per-repository content policy `deny_hooks`/`deny_bin`/`deny_mcp`/`require_harness`, attestation verification on install, agentplugins Virtual + GitHub-marketplace Remote + scan-on-proxy (#5289), Gemini installer — docs/plans/2026-11-03-agent-plugins-design.md:29-32, 338-339, 464-470; docs/agent-plugins.md:380-383, 488-490. HF scan-on-proxy #4097 — docs/security/model-file-scanning.md:144-145. MCP promotion/migration tag-drift — docs/mcp-registry.md:894-897.
- Keyword sweeps over README.md, ARCHITECTURE.md, CHANGELOG.md, `.github/release-notes/*.md`, `changes/`, `docs/`: no hit for `GenAI`, `generative`, `langchain`, `agent2agent`, `mistral`, `bedrock`, `vertex`, `vllm`, `pgvector`, `prompt template`; `A2A` hits are only base64 test data and CI runner scripts; "gateway" in an MCP sense is only third-party inventory sources (Q3); `copilot` hits are the agent-plugins/MCP client references (README.md:302; docs/agent-plugins.md; docs/mcp-registry.md).
- README's only AI statements: the "ML / AI" format table (README.md:159-165) and two doc links: "MCP registry — Host an MCP server catalog for VS Code, Copilot and `mcp-publisher`; every package a server runs resolves to an Artifact Keeper repository and is gated like any other artifact" and "Hugging Face proxy" — README.md:302-303. README.md does not mention Agent Plugins at all (`grep -i -E 'agent ?plugins|agentplugins' README.md` returns nothing), so the `agentplugins` format is undocumented in the README format tables even though it shipped in 1.12.0 (CHANGELOG.md:507).
- Among `docs/plans/*.md` (23 files) only `2026-11-03-agent-plugins-design.md` concerns AI/agents; there is no MCP design/plan document in `docs/plans/` (the MCP design lives in `docs/mcp-registry.md` and source comments referencing "Decision 13", "T6" etc. — docs/mcp-registry.md:2292; backend/src/bin/mcp_introspector/http.rs:3).
- Competitive framing used by the maintainers: JFrog Artifactory's "Agent Plugins" package type is the stated reference behaviour — docs/plans/2026-11-03-agent-plugins-design.md:10-13, 106.

### Inferences
- Candidate features that are demonstrably **not already present** (safe to propose): (1) AK exposing its own MCP server (read tools for search/provenance/scan status; gated write tools); (2) an MCP gateway/proxy enforcing catalog approval and pinned tool schemas at call time; (3) any LLM-backed analysis (semantic prompt-injection/tool-poisoning review of capability snapshots, natural-language summaries of capability diffs for the approval queue, finding triage); (4) semantic/embedding search over servers, tools, plugins or models; (5) generation of client configuration (Claude Code `allowedMcpServers`, Cursor, VS Code) from the approved catalog; (6) Skills repositories and agent-plugin content policy (already on the maintainers' follow-up list, so "planned, not built"); (7) tool-behaviour testing (the introspector never calls tools); (8) HF datasets/Spaces, scan-on-proxy for HF, chat-template content analysis; (9) sigstore/attestation verification for MCPB bundles or plugin installs.
- Features that **already exist** and should not be re-proposed: private MCP registry with Local/Remote/Virtual; approval-gated upstream allowlist with typosquat and content-drift detection; package pinning to internal repos; capability snapshots from five sources; tool/resource/prompt diff and `tool_drift` findings; sandboxed stdio and remote tool-list introspection; deterministic MCP lint incl. prompt-injection phrases, hidden Unicode, secrets, dangerous args, destructive/shell-like/confusable tool names; MCPB signature verification with trusted-signer allowlist; namespace grants bound to CI OIDC claims; namespace DNS/HTTP proofs; GitHub Actions OIDC login for `mcp-publisher`; holds listing for CI; health roll-up; coding-agent plugin marketplace hosting for Claude Code/Cursor/Codex/Copilot; HF model proxy/host with pickle/safetensors/GGUF scanning.
- The absence of an MCP plan in `docs/plans/` plus the density of numbered "Decisions"/threat IDs in comments suggests an MCP design document exists outside this repo (issue #5253 body or elsewhere).

### Gaps
- GitHub issues/discussions (e.g. #5253, #1644, #4097, Discussion #50) were not read, so maintainers' unpublished intentions are unknown.
- README was grepped, not read end to end; a roadmap section, if any, would have matched the keyword sweep, and none did.

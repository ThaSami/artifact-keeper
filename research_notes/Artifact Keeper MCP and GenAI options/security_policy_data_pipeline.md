# Security, policy, search and analytics data pipeline: what structured data and human-judgment decision points exist

Scope and conventions for these notes:

- Repository: `/home/user/artifact-keeper`, version 1.12.4 (`Cargo.toml:6`), HEAD `2b2fa6fd580f09bed52bf47a78ce06f6460d57d4` (2026-12-03). Read-only inventory; nothing was built or run.
- All paths are relative to the repository root. `file:line` citations are to the working tree at that HEAD.
- "Cited Findings" are verified by reading the cited lines. "Inferences" are my reading of what those facts imply. "Gaps" lists what I did not verify or could not find. Negative findings ("X does not exist") are keyword-grep results over `backend/src` and `docs` and are labelled as such.
- HTTP handlers are mounted under `/api/v1/...` in `backend/src/api/routes.rs` (admin nests verified at `:1607-1640`; the other nests sit at roughly `:1553-1870` and the exact line per nest was not recorded, so route citations below point at the handler file's own router).
- The key question "Human review queues and judgment points" is placed last so that the required decision-point table ends the notes.

## Scanning

### Takeaway

Artifact Keeper runs nine scanner engines behind one `Scanner` trait and stores results in a small, uniform schema (scan result, finding, package, repository score/grade), plus a digest-keyed verdict store for proxied content; findings carry CVE id, component, version, fixed version, severity, source URL and a finding class, but no CVSS, EPSS, KEV or reachability field. The only waiver mechanism is the admin "acknowledgement decision" (reason, optional expiry, scope); VEX is not produced or consumed.

### Cited Findings

Engines and what triggers them

- One `Scanner` trait; only Grype is "CVE-authoritative" (`backend/src/services/scanner_service.rs:6824-6952`, doc at `:6862-6884`).
- Registered engines (`backend/src/services/scanner_service.rs:9894-10012`): dependency scanner (`:9896-9897`), model-file scanner, always on (`:9898-9904`), container image scanner through a Harbor scanner adapter (`:9907-9928`), Trivy filesystem (`:9942-9950`, `:9964-9969`), Incus/LXC rootfs (`:9953-9959`, `:9972-9976`), Grype, fail-closed (`:9982-10000`), OpenSCAP sidecar (`:10002-10012`).
- The dependency scanner queries OSV.dev and the GitHub Advisory API (`backend/src/services/scanner_service.rs:7607`, `:7762`, `:7773`, `:7881`, `:8095`) after parsing manifests for npm, Cargo, pip, Go, Maven, RubyGems and NuGet (`:9161`, `:9184`, `:9217`, `:9245`, `:9266`, `:9320`, `:9342`).
- Allowed `scan_type` values: `dependency, image, license, malware, filesystem, grype, openscap, incus, external, mcp_lint, model` (`backend/migrations/331_model_scan_type.sql:16`).
- MCP lint is a deterministic rule engine, documented as using no network and no model (`backend/src/services/mcp_lint.rs:1-22`); rule table at `docs/mcp-registry.md:2288-2313`, action-to-severity mapping at `:2315-2319`.
- The model-file scanner is in-process Rust, never executes or unpickles the file, and runs through the normal scan path (`docs/security/model-file-scanning.md:10-20`).
- Triggers: scan on upload (`backend/src/services/artifact_service.rs:2122`, `:2132`; `backend/src/api/handlers/upload.rs:1766`), manual `POST /security/scan` (`backend/src/api/handlers/security.rs:66`, handler `:1601`, request `:232-257`), inline or background on proxy fetch (`docs/security/scan-on-proxy.md:58-72`), rescan after a vulnerability-database update (`backend/src/services/scan_rescan.rs:1-13`, default `SCAN_RESCAN_MAX_PER_DAY` 0), per-path proxy rescan (`backend/src/api/handlers/security.rs:108-109`, handler `:4064`), `POST /admin/rescan-for-inventory` (`backend/src/api/handlers/admin.rs:62`), and background jobs listed at `backend/src/services/scheduler_service.rs:2110` (includes a stuck-scan janitor and environment advisory re-evaluation).
- A durable scan queue exists (`backend/src/services/scan_queue.rs:1-7`, `backend/migrations/362_scan_queue.sql`), visible at `GET /admin/security/scan-queue` (`backend/src/api/handlers/admin_security.rs:64`).

Result schema

- Tables: `scan_configs`, `scan_results`, `scan_findings`, `repo_security_scores`, `scan_policies`, and `artifacts.quarantine_status` (`backend/migrations/022_security_scanning.sql:5-16`, `:19-38`, `:41-60`, `:63-77`, `:80-90`, `:93-94`).
- `ScanFinding` fields: `severity, title, description, cve_id, affected_component, affected_version, fixed_version, source, source_url, is_acknowledged, acknowledged_by, acknowledged_reason, acknowledged_at, acknowledgement_id, acknowledgement_expires_at, acknowledgements_left_effective, finding_class` (`backend/src/models/security.rs:610-641`). API shape: `FindingResponse` (`backend/src/api/handlers/security.rs:833-865`).
- `ScanResult` carries status, counts and vulnerability-database provenance (`backend/src/models/security.rs:563-603`, `VulnDbProvenance` `:1025-1031`; `backend/migrations/259_scan_results_vuln_db_provenance.sql`).
- Severity model: `critical, high, medium, low, info` (`backend/src/models/security.rs:48-54`) with score penalty weights 25/10/3/1/0 (`:58-66`); letter grade from score (`:202-211`); `grade_status` of rated / incomplete / unrated so that "nothing cataloged" is not shown as clean (`:224-254`, logic `:482-520`).
- Finding classes `vulnerability`, `malicious`, `policy` (`backend/src/models/security.rs:934-944`); an OSV `MAL-*` advisory is class malicious and graded critical (`:948`, `:996-1001`).
- Packages a scanner cataloged are stored per scan (`backend/migrations/085_scan_packages.sql`; `RawPackage` `backend/src/models/security.rs:1107-1113`).
- Proxied content is keyed by SHA-256, not by artifact row: `proxy_scan_results` has `checksum_sha256, scan_type, verdict (clean|vulnerable|error)`, severity counts, `max_severity`, `scanner_version`, `scanned_at` (`backend/migrations/181_proxy_scan_results.sql:1-37`); `proxy_scan_packages` has `name, version, purl, license` (`backend/migrations/202_proxy_scan_visibility.sql:41-50`); `proxy_scan_findings` has `cve_id, severity, package_name, package_version, fixed_version, title` (`:82-93`).
- No `cvss` identifier appears in `backend/src/models/security.rs`, `backend/src/api/handlers/security.rs` or `backend/src/api/handlers/admin_security.rs` (grep, 0 hits). A `cvss_score` column exists on `cve_history` instead (`backend/migrations/045_sbom_documents.sql`; see SBOM section).

Scan-on-proxy gate

- Per-repository settings `scan_on_proxy`, `proxy_scan_action` (`fail_open` default, `fail_closed`, `record_only`), `block_on_policy_violation`, `severity_threshold` via `GET/PUT /api/v1/repositories/{key}/security` (`docs/security/scan-on-proxy.md:18-26`); an instance lock can pin them (`:31-54`; `backend/migrations/300_scan_config_instance_lock.sql`).
- Behaviour per action, including HTTP 403 / 423 and the `X-AK-Scan` header (`docs/security/scan-on-proxy.md:373-382`).
- Format coverage table, including `huggingface` listed as accepted without scanning (`docs/security/scan-on-proxy.md:1033-1077`, `:1065`); documented known gaps (`:1079-1206`, e.g. no advisory data for CocoaPods/Swift `:1130-1134`).

API surface an agent could read

- `/security` router: `GET /dashboard`, `GET /proxy-blocked`, `GET /scores`, `GET /configs`, `POST /scan`, `GET /scans`, `GET /scans/:id`, `GET /scans/:id/findings`, `GET /artifacts/:artifact_id/scans`, `POST /findings/external`, `POST|DELETE /findings/:id/acknowledge`, `GET /acknowledgements`, `/acknowledgements/:id`, `/policies`, `/policies/:id` (`backend/src/api/handlers/security.rs:55-87`).
- Per-repository router: `/:key/security`, `/security/scans`, `/security/uncataloged-policy`, `/security/coverage/artifacts`, `/security/proxy-scans`, `/security/proxy-scans/rescan` (`backend/src/api/handlers/security.rs:91-110`).
- `DashboardSummary` aggregate (`backend/src/models/security.rs:1124-1144`); `proxy_blocked` listing with repository, path, digest, highest severity, up to 20 CVE ids, verdict time (`docs/security/scan-on-proxy.md:284-302`).
- Admin incident-response queries: CVE blast radius and artifact blast radius (`backend/src/api/handlers/admin_security.rs:49-51`; `BlastRadiusSummary :315-329`, `AffectedRepo :344-355`, `BlastDownloader :368-380`, `ProxyBlastRadius :404-420`), which users can reach an affected artifact (`:56-58`; `AccessibleUser :862-873`), a cross-repository findings list (`:62`; query `:1267-1283` with `state` of open / acknowledged / all; row `:1287-1313` including `first_detected_at`, `fixed_version`, `source_url`), and vulnerability-database status (`:66`; `backend/src/services/vuln_db_status.rs`).
- External scanners can push findings: `POST /security/findings/external` with token scope `write:findings`; input fields `severity, title, description, cve_id, affected_component, affected_version, fixed_version, source, source_url` (`backend/src/api/handlers/security.rs:2034-2125`, handler `:2274`; scan type `external` in `backend/migrations/220_external_scan_type.sql`).
- gRPC equivalents exist for CVE history and security policy (see SBOM section; `backend/proto/sbom.proto:38-64`).

Package content analysis (ingest-time, not scan-time)

- Stored in `package_analysis`, `package_vendored_components`, `package_install_scripts` (`backend/migrations/222_package_analysis.sql`; rationale `docs/plans/2026-09-19-package-content-analysis-design.md:74-92`).
- `GET /api/v1/artifacts/{id}/package-analysis` (`backend/src/api/handlers/package_analysis.rs:42-43`) returns completeness (`complete|partial|not_read|unsupported` plus reason, `:63-76`), vendored components with CPE candidates and a `cpe_ambiguous` flag whose doc says a reviewer "must disambiguate against upstream themselves" (`:79-158`, `:161+`), and install scripts with findings `{rule_id, severity, title, description?, line?, snippet?}`, `content_available`, `analysis_skipped_reason` (`:194-216`). Script bodies are deliberately not serialised (`docs/plans/2026-09-19-package-content-analysis-design.md:141-144`).
- Install-script behaviours analysed: remote code execution, network egress, credential access, writes outside the prefix, privilege change, obfuscation, persistence (`docs/plans/2026-09-19-package-content-analysis-design.md:44-47`). The conda script module states "The output is a review queue, not a verdict" (`backend/src/services/conda_scripts.rs:9`).
- Documented evasions: nested interpreters (`node -e`, `python -c`), indirection through another file, no cross-line dataflow (`docs/plans/2026-09-19-package-content-analysis-design.md:146-164`).

Waivers, false positives, exclusions

- Acknowledgement decisions: `POST /api/v1/security/findings/{id}/acknowledge` with `reason`, optional `expires_at`, `scope` (`repository` or `all_repositories`), optional `repository_id` (`backend/src/api/handlers/security.rs:868-903`, handler `:2412`). The decision is keyed on bytes (SHA-256), repository, advisory, component, component version, finding class and a severity ceiling; a re-grade above the ceiling reopens it (`docs/security/download-holds.md:166-176`; table `backend/migrations/316_finding_acknowledgements.sql:64-86`; service `backend/src/services/finding_acknowledgements.rs:1-22`).
- Only an instance administrator may decide (`docs/security/download-holds.md:201-207`). Proxied files have no acknowledgement (`docs/security/download-holds.md:245-246`).
- `cve_history.status` accepts `open, fixed, acknowledged, false_positive` with a free-text reason (`backend/migrations/045_sbom_documents.sql`; `backend/src/models/sbom.rs:143-148`; `UpdateCveStatusRequest {status, reason}` at `backend/src/api/handlers/sbom.rs:593-596`).
- Operator-level advisory exclusions are purl globs in the `ADVISORY_EXCLUDE_PATTERNS` setting (`backend/src/services/advisory_exclusions.rs:1-22`).
- Dependency-Track triage is proxied: `PUT /dependency-track/analysis` with `state, justification, details, suppressed` (`backend/src/api/handlers/dependency_track.rs:53`, `:97-106`).
- Negative keyword results over `backend/src`, `docs` and the top-level README/ARCHITECTURE/SECURITY/REDTEAM files: `epss` 0 hits; `kev|known exploited` 1 hit, which is a "not in this change" list (`docs/plans/2026-09-19-package-content-analysis-design.md:168`); `vex|openvex|csaf` 1 hit, an unchecked plan item (`docs/plans/2026-07-15-release-assurance-implementation-plan.md:249`); `clamav|yara` 0 hits; `exploitab` appears only in test strings and unrelated comments (e.g. `backend/src/services/sbom_service.rs:5065`).

### Inferences

- Finding triage is currently a pure human task with thin inputs: a reviewer sees advisory id, component, version, fixed version, severity and a source URL, and writes a free-text `reason`. There is no exploitability, reachability or prioritisation signal in the stored schema, so "which of these matter" is not computed anywhere.
- Two parallel triage states exist (acknowledgement decisions on scan findings, and `cve_history.status`), plus a third in Dependency-Track when it is deployed. I did not verify whether they are synchronised; they look like separate stores.
- The digest-keyed proxy verdict store and the admin blast-radius endpoints already answer "who pulled this vulnerable thing and who can still reach it" as structured JSON; that is read-and-explain material that needs no new data.
- `record_only` plus `would_block=true` is an existing dry-run mechanism for policy changes on proxies (see Policy section).

### Gaps

- Bodies of `docs/security/vuln-db-age.md`, `docs/openscap-scanning.md`, `docs/iso-image-scanning.md`, `docs/incus-image-scanning.md` were not read (headings only). ISO rootfs scanning (`backend/src/services/iso_rootfs/`, `docs/plans/2026-10-23-scanner-iso-rootfs-design.md`) was identified but not examined.
- The word "reachability" matches in `backend/src/services/scanner_service.rs` and several unrelated services (LDAP, storage GC, proxy); I did not inspect the scanner hit. No reachability field exists in `ScanFinding`.
- `cvss` appears in `scanner_service.rs` and `image_scanner.rs`; I did not check whether a score is parsed and then dropped, or folded into severity.
- Whether acknowledgement decisions and `cve_history.status` are kept in sync was not traced.
- `bundle_scan_evidence` (`backend/migrations/263_bundle_jobs.sql`) and the `/bundles` API were not examined.
- Who may author scan policies (`create_policy`, `backend/src/api/handlers/security.rs:2581`) was not verified at the authorisation check.

## SBOM

### Takeaway

SBOMs are generated, not ingested: CycloneDX 1.5 and SPDX 2.3 documents are built from scanner output plus declared dependencies and stored as JSONB with a normalised component table; a gRPC service on port 9090 mirrors the REST API. Licence data is captured per component and checked against hand-written allow/deny lists; there is no ML-BOM or AI-BOM support.

### Cited Findings

- Formats and versions: CycloneDX "1.5" and SPDX "2.3" (`backend/src/services/sbom_service.rs:1825-1836`, `:1971-1972`, `:2069`); format enum `cyclonedx|spdx` (`backend/src/models/sbom.rs:13-16`, content types `:33-38`).
- Storage: `sbom_documents` (format, `content JSONB`, counts, `licenses[]`, `generator`), `sbom_components` (name, version, purl, cpe, component_type, licenses, hashes, supplier, author, external_refs), `cve_history`, `license_policies` (`backend/migrations/045_sbom_documents.sql`).
- Service operations: `generate_sbom` (`backend/src/services/sbom_service.rs:844`), `convert_sbom` (`:1030`), `record_cve` (`:1094`), `update_cve_status` (`:1324`), `get_cve_trends` (`:1555`), `check_license_compliance` (`:1780`).
- Component sources: scanner output merged with the artifact's own declared dependencies parsed from Maven POM, npm `package.json` and Helm `Chart.yaml` (`backend/src/services/declared_dependencies.rs:1-12`).
- REST routes under `/sbom` (`backend/src/api/handlers/sbom.rs:513-558`): list/generate (`:516`), get (`:517`), components (`:518`), convert (`:519`), by artifact (`:520`), CVE history (`:528-533`), `POST /cve/status/:id` (`:534`), status by artifact and CVE (`:539-541`), `GET /cve/trends` (`:543`), licence policies (`:545-550`), `POST /check-compliance` (`:553`), environment SBOM (`:557-559`). The only POST routes are generate, convert, CVE status, licence policy upsert, compliance check and environment SBOM generation (`:516`, `:519`, `:534`, `:541`, `:547`, `:553`, `:559`); none accepts an externally produced SBOM document.
- Proxied content has its own SBOM route: `/:key/security/proxy-sbom` (`backend/src/api/handlers/sbom.rs:282-283`).
- gRPC: `SbomService` (`backend/proto/sbom.proto:8-34`), `CveHistoryService` including `TriggerRetroactiveScan` (`:38-49`), `SecurityPolicyService` (`:53-64`); enums and messages (`:69-157`). Served on `GRPC_PORT`, default 9090 (`backend/src/main.rs:1578-1581`, `:1620`); reflection off by default (`backend/src/config.rs:1245-1250`).
- CVE history: `cvss_score`, `cve_published_at`, `first_detected_at`, `last_detected_at`, status, `acknowledged_reason` (`backend/migrations/045_sbom_documents.sql`); timeline and trend DTOs (`backend/src/models/sbom.rs:274-282`, `:296+`).
- Licence policy: allowed and denied lists, `allow_unknown`, action `allow|warn|block`; the default policy row is inserted disabled (`backend/migrations/045_sbom_documents.sql`; `backend/src/models/sbom.rs:175-179`, `:202+`). SPDX identifier handling lives in `backend/src/services/spdx_licenses.rs`.
- Dependency-Track integration is a client plus pass-through API: status, projects, findings, components, metrics, portfolio metrics, violations, analysis (triage), policies (`backend/src/services/dependency_track_service.rs:1-14`; `backend/src/api/handlers/dependency_track.rs:23-55`).
- Lockfile "environments": ingest of `pixi.lock`, `conda-lock.yml`, `package-lock.json`, `Cargo.lock`, `poetry.lock`, `uv.lock` (`backend/src/services/environment_lock.rs:37-43`), with an environment SBOM (`backend/src/services/environment_sbom.rs:1-22`), a reverse lookup `GET /api/v1/environments/lookup?purl=` and `GET /advisory-transitions` (`backend/src/api/handlers/environments.rs:1-24`, `:587-608`), and scheduled advisory re-evaluation (`backend/src/services/environment_reeval.rs:1-22`).
- Negative keyword result: `ml-bom|ai-bom|machine-learning-model` 0 hits in `backend/src` and `docs`.

### Inferences

- Because documents are stored as JSONB with a normalised component table, component-level questions ("which artifacts contain purl X", "what licences does this image carry") are answerable from existing tables without re-parsing.
- The lockfile environment graph is the nearest thing to a transitive dependency graph in the product; ordinary artifacts only get direct declared dependencies plus whatever a scanner cataloged.
- Licence policy authoring is a hand-maintained allow/deny list with a default that is off, so licence review is opt-in and manual.

### Gaps

- I did not read the body of `LockedEnvironment::explain` (`backend/src/services/environment_lock.rs:11`) and cannot say what it returns.
- I did not verify which CycloneDX component types are emitted, so "no ML-BOM" rests on the keyword search only.
- Dependency-Track upload direction (whether Artifact Keeper pushes generated SBOMs to it automatically) was not traced beyond the module doc.

## Policy and gates

### Takeaway

Policy is spread across about a dozen independent mechanisms, each expressed as typed columns plus a JSON config, with globs, two regex dialects and version constraints as the matching languages; there is no single policy language and no policy-as-code for anything except repository definitions. Every mechanism records its decision differently (violation string lists, gate result arrays, status columns, audit rows).

### Cited Findings

Scan policies (download and promotion gate)

- `ScanPolicy`: `name, repository_id (optional), max_severity, block_unscanned, block_on_fail, block_uncataloged, is_enabled, min_staging_hours, max_artifact_age_days, require_signature, predicates (JSON)` (`backend/src/models/security.rs:764-785`); predicate JSON has typed conda and origin sections (`:811-840`, `:868-889`, `:909-912`).
- CRUD at `/security/policies` (`backend/src/api/handlers/security.rs:83-85`, `create_policy :2581`); gRPC `SecurityPolicyService` (`backend/proto/sbom.proto:53-64`).
- Evaluation is one internal function, `PolicyService::evaluate_artifact` (`backend/src/services/policy_service.rs:1025`), called from approval (`backend/src/api/handlers/approval.rs:3398`), promotion (`backend/src/api/handlers/promotion.rs:5341`, `:5503`, `:5684`), promotion-rule evaluation (`backend/src/api/handlers/promotion_rules.rs:456`), the security handler (`backend/src/api/handlers/security.rs:11182`), the holds queue (`backend/src/services/download_holds_service.rs:565`) and acknowledgement release (`backend/src/services/finding_acknowledgements.rs:1436`). Result type `PolicyResult` (`backend/src/models/security.rs:1117-1120`).
- Grade-status enforcement: gates can require a rated grade, not only a score threshold (`docs/security/grade-status.md:87-100`; `backend/migrations/361_grade_status_enforcement.sql`; `AcceptedGradeStatus` `backend/src/models/security.rs:292-297`; `UncatalogedPolicy` `:399-403`).

Quarantine and download holds

- Download status depends on why an artifact is held: upload quarantine period or administrator hold gives 409, scan-policy hold or rejection gives 403 (`docs/security/download-holds.md:11-20`); `quarantine_source` values (`:52-60`; `backend/migrations/299_artifact_quarantine_source.sql`).
- Quarantine API: `GET /:artifact_id`, `POST /:artifact_id/quarantine`, `/release`, `/reject` (`backend/src/api/handlers/quarantine.rs:28-38`); request bodies carry an optional `reason` and an `expected_digest` guard (`:62-135`).
- Holds queues: `GET /admin/holds/summary`, `/quarantine`, `/policy-blocks` (`backend/src/api/handlers/download_holds.rs:21-25`; shapes `:42-73`, `:189-214`; semantics `docs/security/download-holds.md:132-162`). A policy-block item includes `violations: Vec<String>`, `max_severity`, `scanned_at`, `hold_source`.

Curation (staging repositories for upstream packages)

- Rule types `pattern`, `publisher_trust`, `popularity` (`backend/src/models/curation.rs:13`); actions `allow|block` (`:18`); scopes `repository|global` (`:29`); rule row with `package_pattern`, `version_constraint`, `architecture`, `priority`, `reason`, `config` JSON (`:40-56`).
- Decisions are `Allow`, `Flag(reason)`, `Block(reason)`, `NotApplicable` (`backend/src/models/curation.rs:72-77`); a tracked package has `status`, `evaluated_by`, `evaluation_reason`, `rule_id`, `metadata`, and attestation state fields (`:81-129`).
- API: rules CRUD, package list/get, approve/block, bulk approve/block, re-evaluate, sync, search, stats (`backend/src/api/handlers/curation.rs:65-91`); `CreateRuleRequest` with example popularity config `download_name_checks`, `block_typosquat`, `ascii_lookalikes`, `popular_packages` (`:100-143`); `BulkStatusRequest {ids, reason}` and `ReEvaluateRequest {staging_repo_id, default_action}` (`:477-486`).
- Engines: typosquat detection by edit distance, homoglyph skeleton and affix (`backend/src/services/curation/typosquat.rs:1-33`), popularity (`popularity.rs:1-45`, `popularity_source.rs:1-11`), publisher trust (`publisher_trust.rs:1-45`, `publisher_source.rs:1-24`), attestation verification (`attestation_verify.rs:1-45`). Migrations: `backend/migrations/071_curation.sql`, `180_curation_rule_types.sql:9-21`, `195_curation_attestation_verification.sql`, `421_curation_popularity_ascii_lookalikes_block.sql`.
- On the download path a name check has no review queue: a match is either a 403 or a served-and-logged flag (`docs/security/curation-download-checks.md:5-18`).

Age gate

- Per-repository config `enabled, min_age_days, mode, instance_locked` (`backend/src/api/handlers/age_gate.rs:124-150`); review rows show package, version, `upstream_published_at`, status, `request_count`, `last_requested_at`, reviewer and `review_reason` (`:85-110`).
- Review API: list, get, approve, reject, reopen, plus per-repository listings (`backend/src/api/handlers/age_gate.rs:40-71`); the action body is an optional `reason` (`:119-121`).
- Scheduled auto-approval once the age threshold is crossed, recorded with reason "auto-approved: crossed age threshold" (`backend/src/services/age_gate_service.rs:1-7`, `:28`; `backend/migrations/146_age_gate.sql`).

Promotion, promotion rules, approval

- `PromotionRule`: `source_repo_id, target_repo_id, max_cve_severity, allowed_licenses, require_signature, min_staging_hours, max_artifact_age_days, min_health_score, auto_promote, accepted_grade_status` (`backend/src/models/promotion.rs:11-30`); CRUD and `POST /:id/evaluate` (`backend/src/api/handlers/promotion_rules.rs:29-33`).
- Promotion evaluation result: `passed, action, violations[{rule, severity, message, details}], cve_summary, license_summary, gate_results[{rule, passed, reason}]` (`backend/src/services/promotion_policy_service.rs:16-44`, summaries `:147-161`); rule and auto-promotion results (`backend/src/services/promotion_rule_service.rs:54-70`).
- Promotion routes (`backend/src/api/handlers/promotion.rs:31-47`, bulk promote at `:33`).
- Approval workflow: request, pending list, get, approve, reject, history (`backend/src/api/handlers/approval.rs:36-43`); the approval row carries `policy_result` JSON and requester `notes`; both request and review accept `skip_policy_check` (`:51-106`). Tables in `backend/migrations/054_promotion_approvals.sql`, `055_promotion_gates.sql`, `056_promotion_rules.sql`.

Quality gates

- Health and checks API: artifact/repository health, dashboard, trigger checks, list checks and issues, suppress/unsuppress an issue, gates CRUD, `POST /gates/evaluate/:artifact_id` (`backend/src/api/handlers/quality_gates.rs:22-43`; admin list `:810-811`).
- Evaluation result: `passed, action, gate_name, health_score, health_grade, violations[{rule, expected, actual, message}], component_scores{security, license, quality, metadata}` (`backend/src/models/quality.rs:137-164`). Tables in `backend/migrations/053_quality_gates.sql`.
- Checkers include metadata completeness and Helm lint (`backend/src/services/metadata_checker.rs:1-5`, `helm_lint_checker.rs:1-3`, `quality_check_service.rs:1-4`).

Upstream filter, allowlists, routing

- Upstream filter: include/exclude regular expressions per Remote repository, with documented limits and a two-path-shape pitfall for npm and Hugging Face (`docs/upstream-filter.md:1-86`, limits `:35-37`, pitfall `:49-55`).
- Conda virtual allowlist entries (`docs/conda-virtual-allowlist.md:1-60`, entries `:51-60`).
- npm name controls on Remote/Virtual repositories: `npm_allow_unscoped`, `npm_allowed_name_patterns` (globs), `npm_virtual_isolate_hosted_names` (`backend/src/api/handlers/repositories.rs:1190-1204`; scope policy route `:953-954`).
- Routing rules (`backend/src/services/routing_rules.rs:1-9`), guest access policy (`backend/src/services/guest_access_policy.rs:1-24`).

Lifecycle and retention

- Policy types: `max_age_days, max_versions, no_downloads_days, tag_pattern_keep, tag_pattern_delete, size_quota_bytes, composite` (`backend/src/services/lifecycle_service.rs:972-980`).
- API includes `POST /:id/preview`, `/:id/execute`, `/execute-all`, `GET /capabilities` (`backend/src/api/handlers/lifecycle.rs:57-71`).
- Tag patterns are PostgreSQL regular expressions, with documented pitfalls (`docs/lifecycle-policy-assignments.md:18-78`); composite policies (`:100-119`).
- Sync policies have `/evaluate` and `/preview` (`backend/src/api/handlers/sync_policies.rs:57-64`; `backend/src/services/sync_policy_service.rs:1-6`). Trash supports list, purge, restore (`backend/src/api/handlers/trash.rs:44-46`; `backend/src/services/trash_service.rs:1-24`).

Publish locks and quotas

- The publish lock is an internal concurrency lock, not an operator policy (`backend/src/api/handlers/publish_lock.rs:1-11`); publish quota is an admission check (`backend/src/api/handlers/publish_quota.rs:1-24`).

Config as code

- `GET /api/v1/admin/config/export` and `POST .../import?mode=plan|apply` exchange a JSON document (`docs/config-as-code.md:1-60`, `:129-212`; `backend/src/api/handlers/admin_config.rs:38-41`).
- Explicitly not covered: scan policies and per-repository scan configuration, curation rules, age-gate policy, lifecycle policies, quality gates, promotion rules, sync policies, permissions/groups/roles, and several per-repository settings (`docs/config-as-code.md:198-210`).

### Inferences

- Matching languages in play: globs (curation `package_pattern`, npm name patterns, conda allowlist, advisory exclusion purls, MCP namespace patterns), Rust regex (upstream filter, routing rules), PostgreSQL regex (lifecycle tag patterns), version constraints (curation), and typed thresholds elsewhere. An operator has to hold all of these in their head; the docs already carry "pitfall" sections for two of them.
- Because most policy types are outside config-as-code, they can only be authored and reviewed through the REST API or the web UI, one object at a time, and cannot be diffed as a file.
- Dry-run surfaces already exist for several policy types (lifecycle preview, sync policy preview, promotion rule evaluate, quality gate evaluate, proxy `would_block=true`, MCP bulk `dryRun`, config import `mode=plan`). These return structured "what would happen" data.
- Decision records are heterogeneous. An explanation of "why was this blocked" has to be assembled from the policy-block `violations` strings, promotion `gate_results`, quality-gate `violations`, curation `evaluation_reason`, age-gate `review_reason` and audit rows.

### Gaps

- I did not read `PolicyService::evaluate_artifact` itself, only its signature location and callers, so the exact content of `PolicyResult.violations` strings is unverified.
- Authorisation level required to author each policy type was verified only where the docs state it (acknowledgements: instance administrator; MCP catalog decisions: "admin" per `docs/mcp-registry.md:1866-1881`).
- `docs/security/maven-age-gate.md` and the remainder of `docs/security/grade-status.md` (`:101+`) were not read.
- The curation `publisher_trust` config keys were not enumerated.

## Trust

### Takeaway

Trust features are verification-and-display rather than policy engines: repository metadata signing keys, sigstore attestation verification inside curation for PyPI and conda, pass-through of npm attestations, display of OCI SLSA provenance, MCPB bundle signatures, MCP namespace ownership proofs and a storage scrub. Whether a given signer, publisher identity or namespace should be trusted is left to a human.

### Cited Findings

- Signing service for repository metadata keys (`backend/src/services/signing_service.rs:1-4`); routes for key list/create, get/delete, revoke, rotate, public key and `POST /artifacts/:artifact_id/sign` (`backend/src/api/handlers/signing.rs:30-62`).
- Signing-key trust attestations record `verification_status` of `signature_valid|invalid|unverified` and state that this is "not a PKI trust decision" (`backend/migrations/291_signing_key_trust_attestations.sql`).
- `/attestations` exposes only `GET /policy`, the conda CEP-27 trust policy (`backend/src/api/handlers/attestations.rs:1-14`, `:25-26`).
- Curation attestation verification stores `attestation_state` (`unverified|verified|failed`), cert-bound `attestation_identity`, `attestation_issuer`, `attestation_owner`, `attestation_verified_at`, `attestation_error` on each curated package (`backend/src/models/curation.rs:108-128`; `backend/src/services/curation/attestation_verify.rs:1-45`; `backend/migrations/195_curation_attestation_verification.sql`).
- npm attestations: the registry's attestation endpoint is proxied with a negative cache (`backend/src/services/npm_attestation_cache.rs:1-24`; `backend/src/api/handlers/npm.rs:2665-2773`).
- OCI: Referrers API (`backend/src/api/handlers/oci_v2.rs:2980-2981`); image inspection extracts SLSA provenance from an in-toto statement for display (`backend/src/services/oci_inspect.rs:4`, `:75-79`, `:366-370`); image build metadata (`backend/src/services/image_build_service.rs:1-16`, `:1026`).
- `require_signature` exists as a flag on scan policies and promotion rules (`backend/src/models/security.rs:764-785`; `backend/src/models/promotion.rs:11-30`).
- MCPB bundles: signature handling (`backend/src/services/mcpb.rs:1-24`). MCP namespace proofs by DNS TXT or HTTP well-known, with admin routes for list/create, get/delete and `POST /:id/verify` (`backend/src/services/mcp_namespace_proofs.rs:1-18`; `backend/src/api/handlers/mcp_namespace_proofs.rs:19-23`; namespace rules `backend/src/api/handlers/mcp_namespaces.rs:1-29`).
- Storage integrity: `POST /admin/storage-scrub` and `GET /admin/storage-scrub/findings` (`backend/src/api/handlers/storage_integrity.rs:50-59`; `backend/src/services/storage_scrub_service.rs:1-24`).
- The project's own release verification procedure (signature on `checksums.txt`, build provenance, dependency graph, container images) is documented in `SECURITY.md:57-162` (headings read only).

### Inferences

- From my earlier reading of `attestation_verify.rs` (module doc `:1-45`), sigstore verification covers PyPI PEP 740 and conda CEP-27, and npm attestations are ingested but recorded as unsupported. I am confident of the PyPI/conda part and less sure of the exact npm wording; treat the npm status as needing a re-read before it is quoted.
- OCI provenance is shown, not enforced: I found extraction-for-display code and no gate that consumes it. The `require_signature` flags are the only enforcement hooks I saw, and I did not trace what they check.
- A successful attestation yields an identity (workflow SAN, issuer, owner); deciding whether that identity is the expected publisher is the `publisher_trust` rule's job, configured by hand.

### Gaps

- What `require_signature` actually verifies (which signature, against which key) was not traced.
- MCPB signer trust: I read only the module header; whether there is a trusted-signer list or only a validity check is unverified.
- `SECURITY.md` and `REDTEAM.md` bodies were not read beyond headings.
- No cosign/sigstore signing of hosted artifacts by the registry itself was looked for specifically.

## Search

### Takeaway

Search is lexical only: PostgreSQL full-text search plus trigram matching by default, with optional OpenSearch for the quick-search endpoint; indexed fields are names, paths, versions and repository attributes. There is no vector, embedding or semantic search capability.

### Cited Findings

- PostgreSQL: a `search_vector` tsvector over name, path and version (`backend/migrations/176_artifacts_search_vector.sql:32-51`); `pg_trgm` extension and a GIN index on artifact name (`backend/migrations/004_artifacts.sql`).
- Service types: `SearchResult` (`backend/src/services/search_service.rs:14-33`), `SearchQuery` (`:59-117`), `SearchFacets` (`:130-134`).
- Search routes (`backend/src/api/handlers/search.rs:44-60`, module doc `:1-13`); search admin nest (`backend/src/api/routes.rs:1615`).
- OpenSearch (optional): `ArtifactDocument` (`backend/src/services/opensearch_service.rs:121-135`), `RepositoryDocument` (`:154-163`), `multi_match` with `fuzziness: AUTO` (`:541-545`, `:611-615`), edge n-gram analyser (`:1164-1190`); indexer (`backend/src/services/search_indexer.rs:1-6`).
- OpenSearch replaced Meilisearch (`docs/plans/2026-04-22-opensearch-migration-design.md:9-15`; mappings `:73-88`).
- Curation has its own package search within a staging repository (`backend/src/api/handlers/curation.rs:83`); the MCP catalog has substring search on name (`docs/mcp-registry.md:1868`).
- Negative keyword result: `embedding|pgvector|semantic search|vector search|knn` produced only incidental hits (lifecycle/GC services and sigstore test data), none in search code.

### Inferences

- Package descriptions, READMEs, licence text, finding text and audit details are not in any search index that I saw; the indexed surface is identifiers. Natural-language questions ("a YAML parser for Rust with no critical findings") cannot be answered by the existing search alone.
- No pgvector extension or embedding column appears in migrations I listed, so any semantic capability would be new infrastructure.

### Gaps

- I recorded from an earlier reading that OpenSearch serves only `/search/quick`; I did not re-verify the handler line for that claim in this pass.
- The exact field list of `ArtifactDocument` was read but not transcribed here; see `backend/src/services/opensearch_service.rs:121-135`.
- I did not grep every migration for `vector` types; the negative result is from `backend/src` and `docs`.

## Dependency knowledge

### Takeaway

The registry knows packages, versions, sizes, download counts, direct declared dependencies for three ecosystems, scanner-cataloged components, and full lockfile graphs when a lockfile is uploaded; there is no general transitive dependency graph and no single "is this package allowed and safe?" call. Typosquat and dependency-confusion defences exist as rules and settings; nothing detects hallucinated ("slopsquatted") names, though upstream 404s can be logged.

### Cited Findings

- Catalog tables: `packages` (with `description`, `metadata JSONB`), `package_versions`, `builds`, `build_artifacts` (`backend/migrations/019_builds_packages.sql`); `artifacts`, `artifact_metadata`, `download_statistics` with user id, IP and user agent (`backend/migrations/004_artifacts.sql`); proxy cache catalog (`backend/migrations/159_proxy_cache_catalog.sql`).
- `PackageResponse`: `id, repository_key, name, version, format, description, size_bytes, download_count (nullable when not tracked), created_at, updated_at, metadata` (`backend/src/api/handlers/packages.rs:212-229`); `PackageVersionResponse`: `version, size_bytes, download_count, created_at, checksum_sha256` (`:572-580`); routes (`:174-178`); service (`backend/src/services/package_service.rs:1-5`).
- Dependencies: direct declared dependencies only, from Maven POM, npm `package.json`, Helm `Chart.yaml` (`backend/src/services/declared_dependencies.rs:1-12`); scanner-cataloged packages per scan (`backend/migrations/085_scan_packages.sql`); SBOM components (`backend/migrations/045_sbom_documents.sql`); proxied package inventory (`backend/migrations/202_proxy_scan_visibility.sql:41-50`).
- Lockfile environments give a resolved graph with reverse lookup by purl and advisory transitions (`backend/src/api/handlers/environments.rs:1-24`, `:607-608`; `backend/src/services/environment_lock.rs:1-52`).
- The only route with "dependencies" in its path is the RubyGems protocol endpoint (`backend/src/api/handlers/rubygems.rs:64`); `/tree` is a folder browser over artifact paths, not a dependency tree (`backend/src/api/handlers/tree.rs:1-3`).
- Presence check: `POST /api/v1/repositories/{key}/artifacts-missing` (`backend/src/api/handlers/artifact_presence.rs:1-22`).
- Typosquat detection lives in curation `popularity` rules: edit distance, homoglyph skeleton, affix (`backend/src/services/curation/typosquat.rs:1-33`); download-time behaviour table (`docs/security/curation-download-checks.md:13-18`). The MCP lint has a `confusable_name` rule (`docs/mcp-registry.md:2288-2313`).
- Dependency-confusion controls: npm scope and name-pattern allowlists and Virtual isolate mode (`backend/src/api/handlers/repositories.rs:953-954`, `:1190-1204`); PyPI PEP 708 `tracks` handling and local-owner isolation in virtual repositories (`backend/src/api/handlers/pypi.rs:907`, `:1179`, `:1253`, `:1414`); MCP virtual repositories let a hosted name shadow a remote one (`backend/src/api/handlers/mcp_virtual.rs:13-17`).
- Negative caching: the proxy cache sidecar metadata stores `negative_cached_until` in storage, not in the database (`backend/src/services/proxy_service.rs:2285-2291`, `:8542`); a separate npm attestation negative cache (`backend/src/api/handlers/npm.rs:2665-2773`). In handler files, "negative cache" appears only in doc comments for conda, maven and npm (`backend/src/api/handlers/conda.rs:3474`, `maven.rs:1276`, `maven.rs:2384`, `npm.rs:2665`), not in any route.
- Upstream misses can be audited: `UPSTREAM_FETCHED` rows with result `not_found` when `AUDIT_UPSTREAM_FETCHES=errors|all`, off by default (`docs/audit-events.md:287-311`).
- Closest existing "would this pass?" calls, each partial: `POST /promotion-rules/:id/evaluate` (`backend/src/api/handlers/promotion_rules.rs:33`), `POST /quality/gates/evaluate/:artifact_id` (`backend/src/api/handlers/quality_gates.rs:43`), `POST /sbom/check-compliance` (`backend/src/api/handlers/sbom.rs:553`), `GET /quarantine/:artifact_id` returning `is_blocked` (`backend/src/api/handlers/quarantine.rs:30`, `:62-68`), `GET /security/proxy-blocked?would_block=true` (`docs/security/scan-on-proxy.md:312-322`), `GET /environments/lookup?purl=` (`backend/src/api/handlers/environments.rs:607`).
- Negative keyword results: `slopsquat|hallucinat` 0 hits; `typosquat` 140 hits; `dependency confusion` 55 hits.

### Inferences

- "Is package X at version Y allowed and safe to use from repository Z?" today requires combining at least: curation status, age-gate status, quarantine status, scan-policy evaluation, proxy verdict by digest, licence compliance and (for npm/PyPI) name-policy settings. The internal `evaluate_artifact` covers only the scan-policy part and takes an artifact id, so it cannot answer for a package that has not been fetched yet.
- The raw material for slopsquatting detection (names requested that do not exist upstream) exists only as opt-in audit rows and a non-queryable storage sidecar; nothing aggregates it.
- Download counts per package and version are available and nullable when untracked, which is a usable popularity signal for hosted content but not for names never cached.

### Gaps

- What `packages.metadata` and `artifact_metadata` actually contain per format (description, licence, maintainers, README) was not verified.
- I did not find a listing API for negative-cache entries; absence is from the handler grep above, not from reading the proxy service.
- Whether a pre-fetch "dry-run resolve" exists for Remote repositories (ask the gates about a name/version without downloading) was not found and not exhaustively searched. The MCP registry has a `POST /validate` route mentioned at `docs/mcp-registry.md:1165` which I did not read.
- `backend/src/services/artifact_origin.rs:1-17` and `index_time.rs` were seen by header only.

## Observability data

### Takeaway

There is a broad set of structured operational data behind admin APIs: storage and download analytics, service health log and alert state, a typed audit log with a documented NDJSON stream schema, webhooks, server-sent events, Prometheus metrics, builds with VCS fields, peer replication tasks, storage GC reports and trash. All of it is raw rows or time series; interpretation is left to the operator.

### Cited Findings

- Analytics routes: storage trend, storage breakdown, growth summary, stale artifacts, download trends, repository trend, snapshot (`backend/src/api/handlers/analytics.rs:17-25`); response structs (`backend/src/services/analytics_service.rs:21-151`); daily snapshot tables `storage_metrics` and `repository_metrics` (`backend/migrations/035_storage_metrics.sql`).
- Monitoring: `GET /admin/monitoring/health-log`, `GET /alerts`, `POST /alerts/suppress`, `POST /check` (`backend/src/api/handlers/monitoring.rs:31-36`); `ServiceHealthEntry` and `AlertState` (`backend/src/services/health_monitor_service.rs:21-39`); tables `service_health_log`, `alert_state` (`backend/migrations/035_storage_metrics.sql`).
- Admin: `/admin/stats`, `/admin/downloads`, `/admin/audit` and others (`backend/src/api/handlers/admin.rs:36-64`, `:54`, `:56-58`, `:64`); Prometheus metrics and telemetry (`backend/src/api/handlers/telemetry.rs:42-46`; `backend/src/api/routes.rs:1620`).
- Audit: `AuditAction` enum (`backend/src/services/audit_service.rs:14`); stream envelope schema (`docs/audit-events.md:38-52`), typed `details` (`:118-126`), detection events (`:202-206`), MCP events (`:224-247`), `PROXY_SCAN_BLOCKED` (`:253`), upstream fetch events (`:287-311`), retention (`:354-373`).
- Webhooks: routes (`backend/src/api/handlers/webhooks.rs:110-125`); event enum covering artifact, repository, user, build and age-gate events (`:328-345`). Server-sent events (`backend/src/api/handlers/events.rs:20`; `backend/src/services/event_bus.rs:210`).
- Builds: list/create, diff, delete, add artifacts (`backend/src/api/handlers/builds.rs:350-359`); `BuildResponse` with status, timing, agent, artifact count, modules and VCS url/revision/branch/message (`:403-425`); `CreateBuildRequest` (`:713-733`).
- Peers and replication: register, announce, identity, heartbeat, trigger sync, sync tasks (`backend/src/api/handlers/peers.rs:26-41`); sync policies (`backend/src/api/handlers/sync_policies.rs:57-64`).
- Storage: GC run and OCI blob report (`backend/src/api/handlers/storage_gc.rs:32-48`); scrub findings (`backend/src/api/handlers/storage_integrity.rs:50-59`); trash (`backend/src/api/handlers/trash.rs:44-46`).
- Security aggregates: dashboard summary (`backend/src/models/security.rs:1124-1144`), repository scores (`:645-679`), CVE trends (`backend/src/services/sbom_service.rs:1555`), holds summary counts (`backend/src/api/handlers/download_holds.rs:42-46`), MCP pending summary (`docs/mcp-registry.md:1883-1896`), curation stats (`backend/src/api/handlers/curation.rs:91`).
- System config endpoint (`backend/src/api/handlers/system_config.rs:28-29`).

### Inferences

- The audit stream has a versioned, documented schema with typed details, which makes it the most machine-consumable history in the system; most "why did this happen" narratives can be reconstructed from it plus the per-subsystem decision fields.
- Analytics endpoints return trends and "stale artifact" lists without recommendations; deciding what to clean up, or what a growth curve means for capacity, is manual.
- Health data is a log plus alert suppression; I saw no correlation or root-cause grouping.

### Gaps

- I counted roughly 179 `AuditAction` variants by a rough grep; the number is approximate and the variants were not enumerated.
- Response shapes for peers, sync tasks, storage GC and scrub findings were not read.
- Whether the audit log has a query API beyond `/admin/audit` (filters, export formats) was not examined in the handler.
- `backend/src/services/open_findings.rs`, `component_dedup.rs`, `scan_state.rs` were read by header only.

## Migration tooling and config-as-code

### Takeaway

A built-in migration tool imports from Artifactory or Nexus with an assessment step, per-item results and a final report that includes generated recommendations; the operator supplies repository mappings and conflict handling by hand. Config-as-code is a JSON export/plan/apply cycle that covers repository definitions only, so every policy object must be recreated manually on a new instance.

### Cited Findings

- Migration API: connections with test, migrations CRUD, start/pause/resume/cancel, progress stream, items, report, `POST /:id/assess`, `GET /:id/assessment` (`backend/src/api/handlers/migration.rs:80-108`; module doc `:1-7`); Nexus support (`:73`, `:217-226`, `:237`); source registry abstraction (`backend/src/services/source_registry.rs:1-4`).
- Job types (`backend/src/models/migration.rs:97-101`). `MigrationConfig`: `include_repos, exclude_repos, exclude_paths, repo_mappings, include_users, include_groups, include_permissions, include_cached_remote, dry_run, conflict_resolution, concurrent_transfers, throttle_delay_ms, verify_checksums, date_from, date_to` (`:115-162`); `conflict_resolution` defaults to "skip" (`:168-170`).
- The report builds recommendations in code (`backend/src/services/migration_service.rs:1497-1567`). Tables in `backend/migrations/020_migration_tables.sql`.
- Config-as-code: JSON export and import with `mode=plan|apply` (`docs/config-as-code.md:1-60`, `:129-212`; `backend/src/api/handlers/admin_config.rs:38-41`); uncovered object types (`docs/config-as-code.md:198-210`), which also lists a CLI (`ak config export|plan|apply`) as not yet available.

### Inferences

- Migration imports repositories, artifacts and optionally users, groups and permissions; I saw no field for importing source-side policy (Xray watches/policies, Nexus routing rules or cleanup policies). Translating those into scan policies, curation rules, lifecycle policies and upstream filters is hand work, and the target objects are also outside config-as-code.
- The assessment and report are structured outputs that an operator reads to decide mappings and to judge whether a migration succeeded.

### Gaps

- I did not read the assessment result structure or the full list of report recommendations.
- Whether any Artifactory/Nexus policy objects are detected in the assessment (even if not migrated) is unverified.
- Only "skip" (default) and "overwrite" (seen in a test, `backend/src/models/migration.rs:693`) were observed as `conflict_resolution` values; the full set was not confirmed.

## Models as artifacts

### Takeaway

Models are stored through the `huggingface` and `mlmodel` formats with a Hugging Face compatible API and a small safetensors header summary in metadata; a purpose-built in-process scanner judges pickle, safetensors and GGUF files on hosted uploads. Model cards, tags, licences and gating are not modelled, proxied model files are not scanned, and model weights or behaviour are out of scope.

### Cited Findings

- Hugging Face format support and API description (`docs/huggingface.md:1-13`, `:214-325`; `backend/src/formats/huggingface.rs:11-33`).
- Model listing returns `"tags": []` and takes `pipeline_tag` from metadata (`backend/src/api/handlers/huggingface.rs:538-556`); model info returns siblings, sha, `gated: false`, `tags: []` (`:720-747`).
- Safetensors header summary is recorded into `artifact_metadata` for eligible files (`backend/src/formats/mlmodel.rs:216-226`, `:238-262`, `:621-636`).
- Model-file scanner scope: applies to repositories of format `huggingface` or `mlmodel` and the extensions `.pt .pth .ckpt .pkl .pickle .joblib .bin .safetensors .gguf`; everything else is recorded `not_applicable` (`docs/security/model-file-scanning.md:22-33`).
- Pickle analysis classifies every import as denylisted, allowlisted or unknown (`docs/security/model-file-scanning.md:48-68`); rule table with class and severity, e.g. `model.pickle.dangerous-global` malicious/critical and `model.pickle.unknown-global` policy/medium (`:95-113`); limits (`:120-132`).
- Documented exclusions: malicious or backdoored weights, chat template content (only size is judged), proxied files from a Remote `huggingface` repository, ONNX/Keras/SavedModel/NumPy object arrays, nested archives, allowlist misuse (`docs/security/model-file-scanning.md:139-157`).
- Scan-on-proxy lists `huggingface` and `mlmodel` as accepted without a proxy scan (`docs/security/scan-on-proxy.md:1065-1066`).
- Negative keyword result: `ml-bom|ai-bom` 0 hits; `picklescan|modelscan|fickling` 7 mentions, all in `backend/src/services/model_file_scanner.rs` (context not inspected).

### Inferences

- `model.pickle.unknown-global` findings (one per unrecognised import, up to 64) are by design a review item: the scanner cannot tell a legitimate `nn.Module` pickle from a suspicious one, so a human reads the import names and decides.
- Because tags are always empty and `gated` is always false, model discovery and model governance metadata (licence, intended use, base model) are not available as structured data even when a model card file is stored.

### Gaps

- I did not check whether README/model-card files are parsed anywhere, or whether `pipeline_tag` is ever populated automatically.
- No model signing or provenance verification for Hugging Face content was found; this is a not-found, not an exhaustive negative.
- The `mlmodel` format's wider metadata handling (beyond safetensors) was not read.

## Human review queues and judgment points

### Takeaway

At least eight distinct queues wait for a human decision (finding acknowledgement, quarantine holds, policy blocks, curation packages, age-gate reviews, promotion approvals, quality-check issues, MCP catalog approvals and drift), and a larger set of policy objects must be written by hand in several matching languages. In almost every case the reviewer is given identifiers, counts and a free-text reason box, with no assistance in interpreting the evidence.

### Cited Findings

Queues (state that waits for a person)

- Open findings: listed per scan and across repositories; decided by `POST /security/findings/{id}/acknowledge` with a required `reason` (`backend/src/api/handlers/security.rs:69`, `:74-79`, `:868-903`; `backend/src/api/handlers/admin_security.rs:62`, `:1267-1313`). Decider: instance administrator (`docs/security/download-holds.md:201-207`).
- Holds: summary counts of pending age-gate reviews and active/rejected quarantine holds; quarantine list with `kind`, `hold_source`, `remaining_seconds`, `quarantine_reason`; policy-block list with `violations`, `max_severity`, `scanned_at` (`backend/src/api/handlers/download_holds.rs:21-25`, `:42-73`, `:189-214`; `docs/security/download-holds.md:132-162`). Actions: quarantine now, release, reject (`backend/src/api/handlers/quarantine.rs:28-38`, `:62-135`).
- Curation packages with status pending/approved/blocked/review; reviewer sees name, version, checksum, `evaluation_reason`, `rule_id`, `metadata`, attestation state and identity; acts with approve/block, bulk variants with a `reason`, or re-evaluate (`backend/src/api/handlers/curation.rs:74-80`, `:430-486`). `Flag` routes a package to manual review (`backend/src/models/curation.rs:58-77`).
- Age-gate reviews: reviewer sees package, version, upstream publish time, request count, last requested; approves, rejects or reopens with an optional reason; untouched reviews auto-approve at the threshold (`backend/src/api/handlers/age_gate.rs:40-71`, `:85-121`; `backend/src/services/age_gate_service.rs:28`).
- Promotion approvals: pending list; reviewer sees source, target, artifact, requester, notes and `policy_result` JSON; approves or rejects with notes and an optional `skip_policy_check` (`backend/src/api/handlers/approval.rs:36-43`, `:51-106`).
- Quality-check issues: list per check; suppress with a reason, or unsuppress (`backend/src/api/handlers/quality_gates.rs:30-35`, `:214-216`).
- MCP Remote catalog: statuses `pending|approved|blocked|review`, a `queue=true` filter, approve/block/reopen, version pins, bulk approve/block by pattern with `dryRun`, bulk decide by ids, and user-initiated `request-approval` with a note (`docs/mcp-registry.md:1866-1881`; `backend/src/api/handlers/mcp_remote.rs:31-53`). `GET /api/v1/mcp/pending-summary` counts pending, review and drifted rows (`docs/mcp-registry.md:1883-1896`).
- MCP lint findings with action `review` (rules include `injection_phrase`, `hidden_text`, `dangerous_args`, `destructive_tool`, `shell_like_tool_name`, `confusable_name`, `secret_literal`) (`docs/mcp-registry.md:2288-2319`; `backend/src/services/mcp_lint.rs:1-22`). MCP capability introspection runs as claimed jobs (`backend/src/api/handlers/mcp_capabilities.rs:66-97`; `backend/src/services/mcp_capabilities.rs:1-22`, `mcp_introspection.rs:1-28`).
- Install-script findings and ambiguous CPE candidates on package analysis (`backend/src/services/conda_scripts.rs:9`; `backend/src/api/handlers/package_analysis.rs:79-216`).
- Model-file findings of class `policy` (`docs/security/model-file-scanning.md:95-113`).
- CVE status triage including `false_positive` (`backend/src/api/handlers/sbom.rs:534`, `:593-596`); Dependency-Track analysis triage (`backend/src/api/handlers/dependency_track.rs:53`, `:97-106`).
- Storage scrub findings (`backend/src/api/handlers/storage_integrity.rs:52-53`); trash restore or purge (`backend/src/api/handlers/trash.rs:44-46`); alert suppression (`backend/src/api/handlers/monitoring.rs:35`).
- Proxy-blocked content and per-path release or rescan (`docs/security/scan-on-proxy.md:284-302`; `backend/src/api/handlers/security.rs:108-109`).
- Download-time typosquat flags have no queue at all: a flag is served and logged (`docs/security/curation-download-checks.md:5-9`).

Hand-authored policy (covered in detail under "Policy and gates")

- Scan policies, per-repository scan configuration and proxy action; curation rules; age-gate config; promotion rules; quality gates; licence policies; lifecycle policies; sync policies; upstream filter regexes; conda allowlists; npm name patterns; routing rules; advisory exclusion globs; MCP namespace proofs and bulk patterns; migration configuration. Citations are in the table below.

### Inferences

- The common reviewer experience is: a list row of identifiers and counts, a link out (`source_url`) for the actual advisory text, and a free-text reason field. Explanations of the evidence, comparison with prior decisions, and suggested reasons are not produced anywhere I looked.
- Several queues have machine-written rationale strings already (`evaluation_reason`, `violations`, `gate_results[].reason`, lint finding titles/descriptions, install-script finding snippets). These are the natural inputs for an explain-style feature and require no schema change to read.
- Queue summaries are split across three endpoints (`/admin/holds/summary`, `/mcp/pending-summary`, `/curation/stats`) plus the security dashboard; there is no single "what is waiting for me" view in the API.
- Decisions made in one queue do not obviously inform another (for example an acknowledged finding and a curation approval of the same package), so reviewers may repeat reasoning.

### Gaps

- I did not read the web UI repository (it lives elsewhere, per `CLAUDE.md`), so "what the reviewer is shown" is inferred from API response shapes, not from screens.
- MCP capability-diff approval details (`docs/mcp-registry.md:2422+`, `:2667`) were not read; "drifted" semantics come from the pending-summary description only.
- Notification paths to reviewers (webhook events exist for age-gate only in the enum lines I read, `backend/src/api/handlers/webhooks.rs:328-345`) were not traced for the other queues.
- Existing AI/MCP surfaces of the product itself are covered by the sibling notes file `existing_ai_mcp_surface.md` in the same directory and were not re-examined here. Keyword hits for `llm|openai|anthropic|gpt|genai` in `backend/src` looked incidental but were not individually verified.

### Decision points requiring human judgment today

| Subsystem | What the human decides | Inputs available to them | Citation |
| --- | --- | --- | --- |
| Vulnerability findings | Acknowledge (waive) a finding, with reason, optional expiry, repository or all-repository scope; later revoke | Finding row: CVE id, component, version, fixed version, severity, class, source URL; no CVSS/EPSS/KEV/reachability | `backend/src/api/handlers/security.rs:74-79`, `:868-903`; `backend/src/models/security.rs:610-641`; `docs/security/download-holds.md:166-207` |
| CVE history | Set status open / fixed / acknowledged / false_positive with a reason | CVE timeline entry, CVSS score, first/last detected | `backend/src/api/handlers/sbom.rs:534`, `:593-596`; `backend/migrations/045_sbom_documents.sql` |
| Dependency-Track | Set analysis state, justification, details, suppressed | Dependency-Track findings and components passed through | `backend/src/api/handlers/dependency_track.rs:53`, `:97-106` |
| Scan policy | Choose `max_severity`, `block_unscanned`, `block_on_fail`, `block_uncataloged`, staging hours, age, signature requirement, predicate JSON; global or per repository | Dashboard, repository scores and grade status | `backend/src/models/security.rs:764-912`; `backend/src/api/handlers/security.rs:83-85` |
| Scan-on-proxy | Enable per repository; choose fail_open / fail_closed / record_only and severity threshold; decide when to move from record_only to enforcement | `would_block=true` preview list, proxy-blocked list, coverage and known-gap tables | `docs/security/scan-on-proxy.md:18-26`, `:312-322`, `:373-382` |
| Uncataloged / grade status | Whether to block artifacts no scanner could catalog; which grade statuses a gate accepts | Coverage per artifact, grade status | `backend/src/api/handlers/security.rs:91-110`; `docs/security/grade-status.md:87-100` |
| Advisory exclusions | Which purl globs to exclude from advisory matching instance-wide | None beyond the findings themselves | `backend/src/services/advisory_exclusions.rs:1-22` |
| Quarantine | Hold now, release or reject an artifact | Hold source, status, reason, time remaining; scan results | `backend/src/api/handlers/quarantine.rs:28-38`, `:62-135`; `docs/security/download-holds.md:11-20` |
| Policy blocks queue | Whether to acknowledge findings, change policy or leave blocked | `violations` strings, `max_severity`, `scanned_at`, hold source | `backend/src/api/handlers/download_holds.rs:21-25`, `:189-214`; `docs/security/download-holds.md:132-162` |
| Proxy cache | Release a cached path or force a rescan | Digest verdict, CVE ids (up to 20), severity counts | `backend/src/api/handlers/security.rs:108-109`; `docs/security/scan-on-proxy.md:284-302` |
| Curation queue | Approve or block a package (single or bulk) with a reason; re-evaluate with a default action | Name, version, checksum, `evaluation_reason`, matched rule, metadata, attestation state and identity | `backend/src/api/handlers/curation.rs:74-80`, `:430-486` |
| Curation rules | Write pattern (glob + version constraint + architecture), publisher_trust and popularity rules; priority; global or per repository | Curation stats; prior decisions | `backend/src/api/handlers/curation.rs:65-91`, `:100-143`; `backend/src/models/curation.rs:8-56` |
| Typosquat on download | Whether to block or only flag each lookalike class; which names count as popular; follow up on flags (no queue) | Logged flags only | `docs/security/curation-download-checks.md:5-18` |
| Age gate | Approve, reject or reopen a too-new package; set minimum age and mode per repository | Package, version, upstream publish time, request count | `backend/src/api/handlers/age_gate.rs:40-71`, `:85-150` |
| Promotion approval | Approve or reject a promotion request; whether to use `skip_policy_check` | Source, target, requester notes, `policy_result` JSON | `backend/src/api/handlers/approval.rs:36-43`, `:51-106` |
| Promotion rules | Thresholds per source/target pair: max CVE severity, allowed licences, signature, staging hours, age, health score, auto-promote | `POST /:id/evaluate` result with gate results | `backend/src/models/promotion.rs:11-30`; `backend/src/api/handlers/promotion_rules.rs:29-33`; `backend/src/services/promotion_policy_service.rs:16-44` |
| Quality gates | Gate thresholds; suppress an individual quality issue with a reason | Health scores by component, check issues | `backend/src/api/handlers/quality_gates.rs:22-43`, `:214-216`; `backend/src/models/quality.rs:137-164` |
| Licence policy | Allowed and denied licence lists, unknown-licence handling, action | Component licences from SBOMs; compliance check result | `backend/src/api/handlers/sbom.rs:545-553`; `backend/migrations/045_sbom_documents.sql` |
| Install scripts | Whether a flagged install script is acceptable | Rule id, severity, title, line, snippet; no script body in the API | `backend/src/api/handlers/package_analysis.rs:194-216`; `backend/src/services/conda_scripts.rs:9` |
| Vendored components | Which CPE an ambiguous vendored component really is | CPE candidates, `cpe_ambiguous` flag, advisories | `backend/src/api/handlers/package_analysis.rs:79-158` |
| Model files | Whether unknown or unresolved pickle imports are legitimate | Import names, reference and call counts per finding | `docs/security/model-file-scanning.md:63-68`, `:95-113` |
| MCP catalog | Approve, block, reopen, pin a server version; bulk decisions by pattern; respond to approval requests and content drift | Catalog item, status, request notes, pending summary | `docs/mcp-registry.md:1866-1896`; `backend/src/api/handlers/mcp_remote.rs:31-53` |
| MCP lint | Judge `review`-level findings (injection phrases, hidden text, dangerous args, destructive tools, confusable names) | Rule id, severity, finding text | `docs/mcp-registry.md:2288-2319` |
| MCP namespaces | Register and verify namespace ownership proofs | DNS TXT or HTTP well-known check result | `backend/src/api/handlers/mcp_namespace_proofs.rs:19-23`; `backend/src/services/mcp_namespace_proofs.rs:1-18` |
| Signing keys | Create, rotate, revoke keys; record a trust attestation for a key | `verification_status` only; explicitly not a PKI trust decision | `backend/src/api/handlers/signing.rs:30-62`; `backend/migrations/291_signing_key_trust_attestations.sql` |
| Publisher trust | Which attested identities, issuers and owners to trust per package | Attestation identity, issuer, owner, error | `backend/src/models/curation.rs:108-128`; `backend/src/services/curation/publisher_trust.rs:1-45` |
| Upstream filter | Write include/exclude regexes per Remote repository | Documentation of limits and path-shape pitfalls | `docs/upstream-filter.md:1-86` |
| Conda allowlist, npm name policy | Which names, scopes and patterns may resolve; isolate mode | Repository settings only | `docs/conda-virtual-allowlist.md:51-60`; `backend/src/api/handlers/repositories.rs:1190-1204` |
| Lifecycle / retention | Policy type and parameters; PostgreSQL regex for tag patterns; when to execute | `POST /:id/preview` result; stale-artifact analytics | `backend/src/api/handlers/lifecycle.rs:57-71`; `backend/src/services/lifecycle_service.rs:972-980`; `docs/lifecycle-policy-assignments.md:18-78` |
| Replication | Sync policy definitions; when to trigger a peer sync | Preview and evaluate results; sync task list | `backend/src/api/handlers/sync_policies.rs:57-64`; `backend/src/api/handlers/peers.rs:26-41` |
| Incident response | Interpret blast radius of a CVE or artifact and who can reach it; decide remediation | Affected repositories, downloaders, accessible users, proxy blast radius | `backend/src/api/handlers/admin_security.rs:47-69`, `:315-420`, `:862-898` |
| Monitoring | Interpret health log; suppress alerts | Health entries, alert state | `backend/src/api/handlers/monitoring.rs:31-36`; `backend/src/services/health_monitor_service.rs:21-39` |
| Storage | Act on scrub findings; restore or purge trash; run GC | Scrub findings, OCI blob report, trash list | `backend/src/api/handlers/storage_integrity.rs:50-59`; `backend/src/api/handlers/storage_gc.rs:32-48`; `backend/src/api/handlers/trash.rs:44-46` |
| Migration | Repository mappings, include/exclude lists, conflict resolution, whether to bring users/groups/permissions; judge assessment and report | Assessment, per-item results, report recommendations | `backend/src/models/migration.rs:115-170`; `backend/src/api/handlers/migration.rs:80-108`; `backend/src/services/migration_service.rs:1497-1567` |
| Config as code | Review an import plan before apply; recreate every uncovered policy type by hand | Plan output for repositories only | `docs/config-as-code.md:129-212`, `:198-210` |

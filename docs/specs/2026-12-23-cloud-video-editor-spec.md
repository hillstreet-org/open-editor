# Cloud Video Editor — Product and Technical Specification

**Status:** Approved design; specification drafted for review  
**Date:** 2026-12-23  
**Owner:** HillStreet / HoopStreet  
**Repositories:** `hillstreet-org/open-editor` (primary application), `hillstreet-org/fsmarketing` (affiliate workflow integration)  
**Design decision:** Hybrid editor — retain the existing AI studio and add a deterministic FFmpeg rendering pipeline  
**Deployment preference:** Cloudflare-first; GitHub Actions for on-demand render workers  
**Cost policy:** USD 0 target; no paid fallback and no unapproved subscriptions  
**Publishing policy:** Human approval required; no automatic publishing

---

## 1. Executive summary

Build a cloud-operated short-form video editing system that combines the existing Open Editor AI-generation experience with the affiliate product workflow and rendering capabilities already present in FSMarketing.

Open Editor remains the primary editing and generation interface. FSMarketing remains the affiliate campaign, product intake, job orchestration, and approval workflow. A shared, versioned job contract connects the two repositories. FFmpeg performs deterministic media composition in ephemeral GitHub Actions runners. Cloudflare R2 stores source and rendered media; Cloudflare D1 stores job metadata, state transitions, and audit records. Cloudflare Pages/Workers host the web application and API surfaces where compatible with the existing deployment.

The system must continue to work for deterministic editing even when AI generation services are unavailable. AI generation, transcription, and hosted model inference are optional capabilities, not prerequisites for the base rendering pipeline. The design must never imply that third-party AI inference is free merely because the surrounding application is deployed on free tiers.

This specification defines the target behavior and interfaces. It does not assert that the infrastructure, credentials, deployment, or integrations have already been provisioned.

## 2. Goals

1. Provide a browser-based workflow for creating vertical affiliate videos without requiring local Mac storage or local rendering.
2. Reuse the current Open Editor studio rather than replacing it.
3. Reuse FSMarketing's existing product intake, affiliate content, renderer, job progress, and approval concepts where implementation inspection confirms they are suitable.
4. Provide a deterministic FFmpeg rendering path that can run on an ephemeral GitHub Actions runner.
5. Store source media and output artifacts in private Cloudflare R2 storage.
6. Store structured metadata, job state, and audit history in Cloudflare D1.
7. Generate multiple creative variants from one approved product/campaign brief.
8. Support preview, review, correction, approval, and download before any publishing action.
9. Keep all credentials server-side and enforce authenticated access to customer and administrative operations.
10. Operate within free-tier quotas where possible, stop or queue work when limits are reached, and never silently switch to paid services.

## 3. Non-goals

- Replacing the existing AI generation studio or its model catalog.
- Guaranteeing free access to third-party AI models, transcription APIs, voice services, stock media, or inference.
- Building a full nonlinear editing timeline comparable to a desktop NLE in the first release.
- Automatically publishing content to TikTok, Instagram, Facebook, YouTube, or other networks.
- Scraping private, login-gated, or access-controlled product content without authorization.
- Circumventing platform restrictions, rate limits, copyright controls, affiliate rules, or API terms.
- Guaranteeing a fixed render time or unlimited throughput on GitHub-hosted runners.
- Introducing paid infrastructure, subscriptions, or usage without explicit owner approval.
- Migrating or deleting existing production infrastructure as part of this specification.

## 4. Confirmed design decisions and implementation assumptions

### 4.1 Confirmed decisions

- The architecture is hybrid: retain the existing AI studio and add free, deterministic FFmpeg editing.
- Cloudflare is the preferred application, database, and object-storage platform.
- GitHub Actions is the preferred on-demand render execution environment.
- The cost target is USD 0, with no paid fallback and no unapproved spending.
- Publishing remains approval-only.
- Open Editor and FSMarketing are separate repositories with distinct responsibilities.

### 4.2 Assumptions requiring repository validation during implementation

- Existing FSMarketing renderer code can be extracted or called through a stable service/worker boundary without duplicating the renderer.
- Existing Clerk configuration can be reused or integrated without weakening current tenant and role checks.
- Existing Cloudflare accounts and free-tier quotas are sufficient for a limited initial workload.
- GitHub Actions usage is available within the account's current included quota and billing controls.
- The exact production domains, Cloudflare account identifiers, R2 bucket names, D1 database identifiers, and Clerk application identifiers will be discovered from the repositories and authorized dashboards; they must not be guessed.
- Any existing Railway or Vercel resources are treated as legacy/current dependencies until a verified migration plan exists. This specification does not authorize deletion or paid usage.

## 5. System architecture

### 5.1 Logical components

| Component | Responsibility | Target runtime |
|---|---|---|
| Open Editor web app | Primary studio UI, editing controls, media selection, job status, preview | Existing Next.js app; deploy target validated before migration |
| Open Editor API | Authenticated job creation, status, cancellation, output access | Cloudflare Worker/Pages Functions or compatible existing server runtime |
| FSMarketing | Product intake, affiliate campaign metadata, script/disclosure workflow, approval queue | Existing application, integrated through shared API contract |
| Shared job contract | Versioned request, status, event, and output schema | TypeScript package or versioned JSON schema |
| FFmpeg renderer | Compose video, audio, captions, overlays, variants, and thumbnails | Ephemeral GitHub Actions runner |
| Cloudflare R2 | Private source media, intermediate artifacts if needed, final MP4s, thumbnails | Object storage |
| Cloudflare D1 | Products, media metadata, jobs, variants, approvals, audit events | SQLite-compatible serverless database |
| Clerk | User identity, organization membership, role/permission enforcement | Existing Clerk configuration, subject to verification |
| GitHub Actions | Queue-triggered/on-demand rendering and CI | GitHub-hosted runners |
| Cloudflare Pages | Static/front-end hosting where compatible | Free-tier deployment target subject to limits |

### 5.2 Data flow

1. An authenticated user opens a product/campaign in FSMarketing or the Open Editor studio.
2. The user selects authorized source assets and confirms product facts, script, captions, affiliate disclosure, output format, and variant settings.
3. The application creates a job record in D1 with an idempotency key and immutable input manifest.
4. The application issues a short-lived, scoped upload URL or uses a server-mediated upload path to place source files in a private R2 bucket.
5. The API validates that required assets exist and that the caller is authorized to use the associated organization and campaign.
6. The API dispatches a render request to GitHub Actions using a narrowly scoped credential and a non-sensitive job identifier. No raw long-lived storage credentials are placed in workflow inputs.
7. The runner obtains the job manifest through an authenticated, short-lived download mechanism, downloads only the required assets, and runs the pinned FFmpeg toolchain.
8. The runner validates every output and uploads artifacts to R2 using short-lived credentials or a narrowly scoped upload endpoint.
9. The API verifies uploaded object metadata/checksums, updates D1, and emits an audit event.
10. The application displays preview links and job status. The job enters `awaiting_approval`.
11. An authorized reviewer approves, rejects, or requests changes. Approval records the reviewer, timestamp, and output version.
12. Only approved outputs become eligible for manual download or a separately authorized publishing workflow. No publishing is triggered by render completion.

### 5.3 Trust boundaries

- Browser clients are untrusted. They never receive Cloudflare API tokens, GitHub tokens, R2 secret keys, or provider API secrets.
- API services enforce authentication, organization scoping, ownership, role checks, request validation, and rate limits.
- GitHub Actions runners are ephemeral and receive only the job-specific capabilities needed for one render.
- R2 buckets are private by default. Access is mediated by short-lived signed URLs or authenticated API proxying.
- D1 stores metadata and references, not large media payloads or secret values.
- AI provider credentials are separate from rendering credentials and remain optional.

## 6. User roles and authorization

Use the existing Clerk identity and role model after confirming actual configuration in both repositories.

Minimum logical permissions:

| Capability | Member | Organization admin/owner |
|---|---:|---:|
| View own organization campaigns/jobs | Yes | Yes |
| Create product/video job | Yes, if enabled by current policy | Yes |
| Upload authorized source media | Yes, within scoped campaign | Yes |
| View/download permitted outputs | Yes | Yes |
| Approve own job | Policy-configurable; default no | Yes |
| Approve another member's job | No by default | Yes |
| Cancel own queued job | Yes | Yes |
| Cancel another user's job | No | Yes |
| Manage organization settings/secrets | No | Yes |

Requirements:
- Every database query and object access must be scoped to the authenticated organization.
- Never trust a client-supplied `organization_id`, role, or owner identifier without resolving it from the verified session.
- Admin routes must require explicit server-side authorization.
- If identity or organization context cannot be verified, fail closed.
- Preserve existing FSMarketing authorization behavior; do not replace it with a weaker check.
- Audit all approval, cancellation, permission, and asset-access decisions.

## 7. Functional requirements

### FR-01 — Product and campaign intake

- Accept a product record containing product name, factual product description, source URL/reference, campaign/niche tags, and affiliate disclosure text.
- Preserve provenance for externally sourced product facts and media.
- Distinguish user-entered claims from scraped or imported facts.
- Require user confirmation before publishing claims that have not been independently verified.
- Do not infer product benefits, performance, health outcomes, warranties, or guarantees from an image alone.

### FR-02 — Media intake

- Accept only configured media formats and enforce file-size, duration, and dimension limits.
- Initial supported inputs: JPEG, PNG, WebP, MP4, and WAV, subject to the existing renderer's verified capabilities.
- Validate MIME type using file inspection, not only filename or browser-provided content type.
- Store source media in private R2 object paths scoped by organization and job.
- Generate checksums and retain original filenames as metadata only.
- Reject malformed, unsupported, oversized, or unauthorized assets with actionable errors.
- Do not expose public object URLs for private source assets.

### FR-03 — Script and disclosure

- Allow a user to provide or edit hook, script, captions, call-to-action, and affiliate disclosure.
- Keep affiliate disclosure visible and legible in the rendered video or accompanying required placement as configured for the destination platform.
- Do not generate unsupported product claims.
- Keep generated copy editable and require review before approval.

### FR-04 — Render configuration

Initial default profile:
- Aspect ratio: 9:16.
- Target resolution: 1080 × 1920.
- Container: MP4.
- Video codec: H.264.
- Audio codec: AAC when audio is present.
- Frame rate: preserve source where suitable or normalize to a documented profile.
- Pixel format: yuv420p for broad compatibility.
- Fast-start metadata enabled for progressive playback where supported.

A lower-resolution profile may be offered when runner resources or input constraints require it. The UI must disclose the selected profile. Never silently claim that a lower-resolution file is 1080 × 1920.

### FR-05 — Deterministic FFmpeg rendering

- Implement a reproducible renderer with pinned FFmpeg version and explicit command construction.
- Support trimming, scaling/cropping, safe aspect-ratio handling, image-to-video motion, text/caption overlays, audio mixing, volume normalization where appropriate, and output encoding.
- Support a configurable intro/hook, product sequence, supporting footage, CTA, and disclosure overlay.
- Support multiple variants from one job through declarative variant configuration.
- Avoid shell interpolation of untrusted strings. Pass arguments as an array and validate all paths and filter parameters.
- Bound render duration, input count, output count, memory/disk usage, and parallelism.
- Record the renderer version, FFmpeg version, configuration hash, and input checksums for reproducibility.

### FR-06 — Variants

- Initial target: three variants per campaign job.
- Variants may vary hook text, sequence, overlay copy, pacing, or approved audio selection.
- All variants must use the same verified product facts and required disclosures.
- Each variant receives a stable ID, independent output object, checksum, and preview record.
- Variant count is configurable and subject to resource limits; default maximum is three until measured capacity supports more.

### FR-07 — Captions and transcription

- Support user-supplied captions/subtitles as a deterministic baseline.
- Support importing a validated subtitle file if the renderer can safely parse it.
- Optional speech-to-text may be integrated later only through a separately approved provider or a self-hosted/free-quota method.
- Do not make paid transcription a required dependency.
- Captions must be editable and reviewed for accuracy before approval.

### FR-08 — Job lifecycle and progress

Canonical states:
`draft → queued → rendering → uploading → awaiting_approval → approved`

Additional terminal or recovery states:
- `failed`
- `cancelled`
- `rejected`
- `needs_changes`
- `quota_blocked`

Rules:
- State transitions are validated server-side and recorded.
- Jobs are idempotent; duplicate submission with the same idempotency key must not create duplicate renders.
- Retries must not overwrite an already approved output.
- A cancelled job must not be marked approved.
- A quota-blocked job remains queued or requires user action; it must not trigger a paid fallback.
- Progress events should identify stages, not expose secrets or internal environment values.

### FR-09 — Preview and approval

- Provide preview playback for generated outputs using authorized, short-lived access.
- Display output dimensions, duration, file size, variant, and render profile.
- Provide approve, reject, and request-changes actions according to role policy.
- Approval is bound to a specific output version and checksum.
- Any re-render creates a new output version and invalidates approval for the previous version unless explicitly re-approved.
- Record reviewer identity, timestamp, decision, optional note, and exact output version.

### FR-10 — Download and publishing handoff

- Permit authorized download of approved outputs.
- Keep publishing outside the initial scope.
- A future publishing integration must be separately specified, separately authorized, and retain manual approval as the default.
- Never auto-publish merely because a job completed or an output was approved.

### FR-11 — Administration and audit

- Provide admin visibility into job state, failed jobs, quota blocks, retry history, output versions, and audit events.
- Redact secrets, signed URL query parameters, authorization headers, and private provider responses from logs.
- Retain a bounded audit history and define a configurable retention policy before production rollout.

## 8. API contract

All endpoints require authenticated sessions unless explicitly designed as a signed, short-lived upload/download exchange. All request bodies are schema-validated. Exact route placement may follow the existing Next.js or Worker conventions, but the logical contract must remain stable.

### 8.1 Create job

`POST /api/video/jobs`

Example request:

```json
{
  "schema_version": "1",
  "idempotency_key": "client-generated-unique-key",
  "campaign_id": "campaign-id",
  "product_id": "product-id",
  "input_assets": [
    {
      "asset_id": "asset-id",
      "role": "product_image"
    }
  ],
  "content": {
    "hook": "User-approved hook",
    "script": "User-reviewed script",
    "captions": [],
    "call_to_action": "User-approved CTA",
    "affiliate_disclosure": "Required disclosure text"
  },
  "render_profile": {
    "aspect_ratio": "9:16",
    "width": 1080,
    "height": 1920,
    "container": "mp4",
    "video_codec": "h264",
    "audio_codec": "aac"
  },
  "variants": [
    {"variant_key": "A", "hook_style": "direct"},
    {"variant_key": "B", "hook_style": "curiosity"},
    {"variant_key": "C", "hook_style": "problem_solution"}
  ]
}
```

Response: `202 Accepted` with `job_id`, current state, and status resource. The server must reject unknown schema versions, invalid asset references, missing disclosure requirements, unauthorized organization references, and unsupported render profiles.

### 8.2 Read job

`GET /api/video/jobs/{job_id}`

Returns the caller-authorized job, state, progress stage, timestamps, variant summaries, and safe error information. It must not return credentials, raw runner environment, or unrestricted object URLs.

### 8.3 List outputs

`GET /api/video/jobs/{job_id}/outputs`

Returns output metadata and short-lived preview/download access only when the caller is authorized. Signed links must have a short expiry and least-privilege scope.

### 8.4 Approve output

`POST /api/video/jobs/{job_id}/approve`

Request includes the exact `output_id` and `output_checksum`, plus optional review note. Server verifies the output belongs to the job and organization, is complete, passes validation, and has not changed.

### 8.5 Reject/request changes

`POST /api/video/jobs/{job_id}/review`

Request contains `output_id`, decision (`rejected` or `needs_changes`), and optional note. Server records the review and preserves the prior output as immutable history.

### 8.6 Cancel job

`POST /api/video/jobs/{job_id}/cancel`

Allowed only for cancellable states and authorized users. The API records cancellation intent; the runner checks cancellation between stages. A running FFmpeg process should be terminated within a bounded grace period.

### 8.7 Upload initialization

`POST /api/video/assets/upload-intents`

Creates a scoped, short-lived upload intent for a declared file. The response provides either a presigned R2 upload URL or an equivalent authenticated upload flow. It must bind organization, job/campaign, object key, allowed content type, maximum size, and expiry.

### 8.8 Error model

Use a consistent response shape with a stable machine-readable `code`, safe human-readable `message`, optional `retryable`, and request/correlation ID. Never return stack traces, secrets, signed URLs, or provider credentials.

## 9. Data model

D1 is the system of record for workflow metadata. R2 stores binary media.

### 9.1 Tables

| Table | Purpose | Key fields |
|---|---|---|
| `organizations` | Organization mapping if not already owned by existing auth model | `id`, external Clerk organization ID, timestamps |
| `products` | Affiliate product metadata | `id`, `organization_id`, name, description, source reference, provenance, status |
| `campaigns` | Campaign-level settings | `id`, `organization_id`, `product_id`, niche, disclosure policy, status |
| `media_assets` | Source media metadata | `id`, `organization_id`, `r2_key`, MIME, size, checksum, dimensions, duration, role |
| `video_jobs` | Render jobs | `id`, `organization_id`, campaign/product IDs, state, idempotency key, manifest version, timestamps |
| `video_variants` | Variant configurations | `id`, `job_id`, variant key, config JSON, state |
| `video_outputs` | Rendered artifact metadata | `id`, `variant_id`, `r2_key`, checksum, MIME, dimensions, duration, size, version |
| `approval_records` | Human review decisions | `id`, `job_id`, `output_id`, reviewer ID, decision, note, timestamp |
| `render_events` | Append-only job event history | `id`, `job_id`, event type, safe payload JSON, timestamp |
| `upload_intents` | Scoped upload authorization and expiry | `id`, organization, object key, expected size/type, expiry, status |

Use existing organization/product/campaign tables if present and suitable; avoid duplicate sources of truth. Define foreign keys, indexes, uniqueness, and retention in migration files. Enforce uniqueness on organization-scoped idempotency keys and output version identifiers.

### 9.2 Object key conventions

Use opaque IDs rather than user-controlled filenames in object keys. Suggested layout:

```text
org/{organization_id}/assets/{asset_id}/source
org/{organization_id}/jobs/{job_id}/inputs/{asset_id}
org/{organization_id}/jobs/{job_id}/outputs/{output_id}/video.mp4
org/{organization_id}/jobs/{job_id}/outputs/{output_id}/thumbnail.jpg
```

Bucket names and account-specific identifiers are deployment configuration, not hardcoded constants.

### 9.3 Data integrity

- Store SHA-256 checksums for source and output objects.
- Verify uploaded object size and checksum before marking a render complete.
- Treat output objects as immutable; create a new output ID/version for each rerender.
- Store metadata and provenance for imported assets.
- Avoid storing personal data that is not required for workflow, authorization, or audit.

## 10. GitHub Actions render worker

### 10.1 Trigger

Use a controlled dispatch mechanism. The workflow accepts only a job ID and non-secret correlation metadata. It must fetch the authoritative manifest from the authenticated API. Never accept arbitrary shell commands, arbitrary URLs, or arbitrary R2 object keys from a workflow dispatch payload.

### 10.2 Runner stages

1. Validate dispatch input and obtain short-lived job authorization.
2. Fetch immutable job manifest.
3. Validate manifest schema and organization/job state.
4. Download authorized source assets to a temporary workspace.
5. Verify checksums and media types.
6. Run pinned FFmpeg renderer.
7. Validate output codec, dimensions, duration, size, and decodability.
8. Generate thumbnail and output checksums.
9. Upload outputs using scoped short-lived credentials.
10. Call completion endpoint with output metadata and checksums.
11. Clean temporary workspace and revoke/expire job credentials.

### 10.3 Workflow security

- Pin third-party Actions to full commit SHAs.
- Set minimal `permissions` at workflow and job level.
- Use protected environments/secrets where supported.
- Do not print tokens, signed URLs, or full environment variables.
- Do not run untrusted pull-request code with production secrets.
- Restrict concurrency and use a job-level concurrency group to prevent duplicate execution.
- Apply timeouts and cancellation handling.
- Avoid privileged self-hosted runners for the initial implementation.
- Keep R2 credentials out of logs and workflow artifacts.
- Use repository/environment secrets only where short-lived credential exchange is not available.

### 10.4 Quota and cost guardrails

- Default maximum concurrent render jobs: 3, configurable downward.
- Bound job duration, media size, source count, variant count, and output size.
- Use queueing/back-pressure when concurrency or quota is exhausted.
- Do not automatically switch to Railway, Vercel Blob, paid GPUs, paid AI inference, or another paid service.
- If GitHub Actions included quota is exhausted or billing is blocked, mark the job `quota_blocked` and surface the reason.
- Provide an owner-visible estimate of expected resource consumption before dispatch where practical.
- Keep a usage ledger for render minutes, bytes stored, and transfer volume.

## 11. Cloudflare implementation

### 11.1 R2

- Create or reuse a private bucket only after inspecting current account resources.
- Use separate prefixes or buckets for source assets and generated outputs if isolation and lifecycle controls warrant it.
- Keep public bucket access disabled.
- Use short-lived signed operations or an authenticated Worker upload/download proxy.
- Configure lifecycle cleanup for abandoned temporary uploads and expired intermediate files.
- Preserve approved outputs according to a documented retention policy.
- Monitor storage and egress against current plan limits.

### 11.2 D1

- Use migrations committed to the repository.
- Use prepared statements and parameterized queries.
- Add indexes for organization, campaign, state, creation time, and idempotency key lookups.
- Apply transaction boundaries to job state and event writes where supported.
- Test migrations against a disposable database before production.
- Do not store binary media in D1.

### 11.3 Workers/Pages

- Keep API logic stateless and compatible with Workers runtime constraints.
- Separate development, staging, and production bindings.
- Use environment-specific secrets and bindings.
- Add health and readiness endpoints that disclose no secrets.
- Confirm compatibility of the current Next.js 16 application and its dependencies before selecting a Pages/Workers deployment adapter. If incompatible, preserve the existing working deployment while the API and storage services move incrementally; do not force an unverified migration.

### 11.4 Cloudflare quotas

Free-tier limits change and vary by product. Before launch, record current official limits for Workers requests/CPU, D1 storage/reads/writes, R2 storage/operations/egress, and Pages builds. Implement configurable guardrails below the account's observed limits. A free-tier label is not a guarantee of unlimited capacity.

## 12. Integration between Open Editor and FSMarketing

### 12.1 Ownership boundary

- Open Editor owns the studio UX, render configuration, job visualization, and editor-specific API contract.
- FSMarketing owns affiliate product/campaign context, approved product facts, affiliate disclosure policy, and the review/approval workflow unless repository audit confirms a better existing owner.
- The shared contract defines stable IDs and payload shapes. Neither application should reach directly into the other's private database.
- Prefer authenticated API calls and shared schema package over cross-repository database coupling.

### 12.2 Integration requirements

- Use a service-to-service identity or short-lived signed token for backend calls.
- Validate audience, issuer, expiry, and allowed scopes.
- Enforce organization mapping on both sides.
- Propagate correlation IDs across intake, render, and approval.
- Handle retries with idempotency keys.
- Maintain backward compatibility for at least one contract version during rollout.
- Do not expose internal admin endpoints to customer sessions.

### 12.3 Failure behavior

- If FSMarketing is unavailable, existing Open Editor editing should remain usable with manually supplied product/campaign metadata.
- If Open Editor is unavailable, FSMarketing should preserve campaign/job records and show a retryable integration error.
- If R2 is unavailable, do not mark uploads or renders complete.
- If D1 is unavailable, fail closed for state-changing operations.
- If GitHub Actions cannot be dispatched, keep the job queued or mark it retryable; do not silently render locally.
- If AI generation is unavailable, deterministic FFmpeg editing remains available.

## 13. Observability and operations

- Structured logs with request ID, job ID, organization ID (opaque), stage, duration, and safe error code.
- Metrics for queue depth, render duration, failure rate, retry rate, output size, quota blocks, and storage usage.
- Audit events for job creation, asset upload, render dispatch, output creation, approval/rejection, cancellation, and administrative changes.
- Health checks for API, D1 access, R2 access, and dispatch integration.
- Alert or dashboard indication for repeated failures, stuck jobs, expired upload intents, and quota blocks.
- Define job recovery rules for stale `queued`, `rendering`, and `uploading` jobs.
- Retain enough diagnostics to reproduce failures without retaining secrets or unnecessary personal data.

## 14. Privacy, security, and content rights

- Accept only media the user is authorized to use.
- Keep user-provided assets private by default.
- Do not scrape or download content from private or restricted sources without authorization.
- Preserve source/provenance information for product images and footage.
- Do not remove watermarks, attribution, or rights notices.
- Validate upload types and scan or reject malformed media as appropriate.
- Apply least privilege to user sessions, service credentials, Actions permissions, and object access.
- Rate-limit uploads, job creation, and signed URL issuance.
- Protect state-changing endpoints against CSRF where cookie-based sessions are used.
- Enforce request size limits and reject path traversal or arbitrary remote fetch targets.
- Keep logs free of credentials and personal content wherever possible.
- Provide deletion/retention behavior for source assets and outputs consistent with applicable user and platform requirements.

## 15. Testing and acceptance criteria

### 15.1 Unit tests

- Job state transition validation.
- Idempotency behavior.
- Organization and role authorization.
- Render manifest schema validation.
- FFmpeg argument construction and escaping.
- Object-key generation.
- Output metadata/checksum validation.
- Approval bound to exact output version/checksum.
- Quota-block and retry logic.

### 15.2 Integration tests

- Authenticated job creation and rejection of unauthorized organization IDs.
- R2 upload intent creation, expiry, and scoped upload.
- D1 persistence and migration rollback/recovery behavior.
- GitHub Actions dispatch with a non-production test job.
- Worker asset download and checksum verification.
- FFmpeg output validation and R2 upload.
- Job state progression and event history.
- Approval and rejection flows.
- Signed preview/download authorization and expiry.
- Failure recovery for API, R2, D1, and Actions dispatch errors.

### 15.3 Media test fixtures

Maintain small, licensed or generated test fixtures covering:
- Portrait, landscape, and square images.
- Short MP4 with audio, MP4 without audio, and unsupported/corrupt media.
- Caption/subtitle samples including Unicode text.
- Long filenames, punctuation, and non-Latin text.
- Missing audio, variable frame rate, and unusual dimensions.

### 15.4 End-to-end acceptance criteria

A release candidate is acceptable only when all of the following pass:

1. An authenticated member can create a job for their own organization.
2. Cross-organization access is denied for jobs, assets, outputs, and approvals.
3. Source files are stored privately and verified by checksum.
4. A dispatch starts one bounded render job without exposing long-lived secrets.
5. The renderer creates the configured vertical MP4 output and thumbnail.
6. All three default variants are produced when requested and resources permit.
7. Every output passes codec, dimensions, duration, size, and decodability checks.
8. Outputs are uploaded to private R2 and metadata is committed to D1.
9. The job reaches `awaiting_approval` only after artifact verification.
10. An authorized reviewer can approve or reject a specific output version.
11. Re-rendering creates a new version and does not inherit stale approval.
12. Unapproved outputs cannot be represented as approved or published.
13. Quota exhaustion queues or blocks work without paid fallback.
14. No publishing action occurs automatically.
15. CI tests, security checks, and deployment health checks pass.
16. A rollback path exists for application/API deployment and D1 migrations.

## 16. Rollout plan

### Phase 0 — Repository and runtime audit

- Inspect current Open Editor app, APIs, upload path, auth, package scripts, deployment configuration, and tests.
- Inspect FSMarketing renderer, job orchestration, approval model, API routes, deployment configuration, and existing tests.
- Identify current Railway/Vercel dependencies and classify as retain, replace, or deprecate.
- Verify actual Clerk, Cloudflare, GitHub Actions, R2, and D1 configurations without exposing secrets.
- Produce a compatibility matrix and gap list.
- Do not modify production infrastructure in this phase.

### Phase 1 — Contract and data layer

- Add shared JSON schema/TypeScript types.
- Define D1 migrations and repository data-access layer.
- Implement job state machine, idempotency, audit events, and organization authorization.
- Add contract tests and migration tests.

### Phase 2 — Renderer hardening

- Inspect and reuse the FSMarketing FFmpeg renderer where practical.
- Extract deterministic rendering into a reusable module or service boundary.
- Pin FFmpeg and dependency versions.
- Implement manifest validation, safe argument construction, bounded execution, output validation, and test fixtures.
- Verify three-variant output generation.

### Phase 3 — Cloudflare storage and API

- Provision or reuse R2 and D1 after account inventory.
- Implement private upload/download and signed access.
- Implement authenticated job APIs and quota guardrails.
- Add development/staging environment bindings.
- Validate runtime compatibility before moving any production front end.

### Phase 4 — GitHub Actions worker

- Add a manually/securely dispatched render workflow.
- Implement short-lived job authorization and asset transfer.
- Add concurrency, timeout, cancellation, cleanup, and quota handling.
- Run only non-production test jobs until security review passes.

### Phase 5 — Open Editor and FSMarketing integration

- Add job creation and status UI to Open Editor.
- Connect FSMarketing product/campaign intake to the shared contract.
- Integrate approval state and output previews.
- Preserve existing AI studio capabilities.
- Verify failure isolation between applications.

### Phase 6 — Staging validation and release

- Run unit, integration, security, media, and E2E tests.
- Perform staging render trials with small licensed fixtures.
- Validate cost/quota behavior and storage lifecycle.
- Document operations, rollback, and support procedures.
- Release behind a feature flag or limited organization allowlist.
- Expand only after observed resource consumption and failure rates are acceptable.

### Phase 7 — Production migration (separate approval gate)

- Prepare a verified cutover plan with DNS, environment variables, secrets, data migration, rollback, and downtime impact.
- Obtain explicit approval before changing production routes, replacing current hosting, deleting old services, or enabling new recurring compute.
- Keep legacy infrastructure until new production health and data integrity are verified.
- No automatic destructive cleanup.

## 17. Delivery structure

Suggested implementation ownership:

| Workstream | Primary repository | Deliverables |
|---|---|---|
| Shared schemas and job API | Open Editor (or a small shared package if repository policy supports it) | Versioned contract, validation, idempotency |
| FFmpeg renderer | FSMarketing initially, then reusable module/package if needed | Deterministic render engine, fixtures, tests |
| Cloudflare D1/R2 | Open Editor API/infrastructure | Migrations, bindings, private object flow |
| GitHub Actions | Open Editor or renderer repository after ownership decision | Secure render workflow |
| Studio UI | Open Editor | Job creation, progress, preview |
| Affiliate intake and approvals | FSMarketing | Campaign handoff, review records |
| Operations/security | Both | Secrets, quotas, audit, recovery, runbooks |

Avoid duplicating the renderer or introducing a third repository unless the audit shows a concrete maintenance benefit.

## 18. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| GitHub Actions quota or billing lock | Jobs cannot render | Queue/block safely; no paid fallback |
| Free-tier limits change | Unexpected service interruption | Track limits, configurable guardrails, pre-release verification |
| Large source media exceeds runner disk/time | Failed jobs | Enforce media limits, use streaming/chunked transfer where feasible, bounded profiles |
| Next.js runtime incompatibility with Workers | Deployment failure | Compatibility audit; incremental API migration; preserve working deployment |
| Duplicate renderer implementations | Divergent output behavior | Reuse FSMarketing renderer after audit; one canonical engine |
| Signed URL leakage | Unauthorized media access | Short expiry, scoped object key, log redaction |
| Cross-organization access bug | Data exposure | Server-side organization scoping and negative authorization tests |
| Third-party AI provider cost | Unplanned spending | Keep AI optional, explicit provider selection, no paid fallback |
| Product claims or media rights unclear | Compliance/reputation risk | Provenance, user review, disclosure, rights checks |
| Failed/partial upload | Corrupt or missing output | Checksums, immutable output versions, completion verification |
| Stuck jobs | Queue congestion | Stale-job monitor, bounded retry policy, cancellation/recovery |

## 19. Open implementation decisions

These are intentionally deferred until repository and account inspection; do not guess:

1. Whether the existing FSMarketing renderer can be reused as a package, called as a service, or needs a minimal extraction.
2. Whether the current Open Editor Next.js deployment can run on Cloudflare Workers/Pages without unsupported dependencies.
3. Whether D1 is the correct primary job database or an existing database should remain authoritative during migration.
4. Exact R2 bucket/prefix layout and retention policy.
5. Exact Clerk organization/role mapping across both applications.
6. Exact dispatch mechanism and short-lived credential exchange for GitHub Actions.
7. Maximum input size, duration, frame rate, and render timeout based on measured runner capacity.
8. Whether subtitle burn-in, audio mixing, and thumbnail generation already exist in the FSMarketing renderer.
9. Current free-tier quotas and GitHub Actions billing state at implementation time.
10. Existing production domains and DNS cutover approach.

## 20. Definition of done

The design is implemented only when:
- The repository audit and compatibility decisions are documented.
- The shared contract and state machine are versioned and tested.
- One canonical FFmpeg renderer produces verified outputs.
- R2 and D1 integration is private, scoped, and tested.
- GitHub Actions render execution is bounded, secure, and quota-aware.
- Open Editor and FSMarketing exchange jobs without direct database coupling.
- Human approval is enforced and auditable.
- No automatic publishing exists in the initial release.
- The zero-cost target is enforced through queue/block behavior, not an assumption of unlimited free usage.
- Staging E2E tests pass and rollback is documented.
- Production cutover is separately approved and verified.

---

## Appendix A — Initial configuration defaults

These are conservative application defaults, not guaranteed account quotas:

| Setting | Default |
|---|---|
| Render concurrency | 3 maximum |
| Variants per job | 3 |
| Output aspect ratio | 9:16 |
| Output dimensions | 1080 × 1920 target |
| Container | MP4 |
| Video codec | H.264 |
| Audio codec | AAC when audio exists |
| Storage access | Private |
| Signed URL lifetime | Short-lived; exact TTL set during security implementation |
| Publishing | Disabled / manual only |
| Paid fallback | Disabled |
| Quota exhaustion | Queue or mark quota-blocked |
| Local rendering requirement | None |
| AI generation dependency | Optional |

## Appendix B — Related implementation references

- Open Editor repository: `hillstreet-org/open-editor`
- FSMarketing repository: `hillstreet-org/fsmarketing`
- Existing FSMarketing deployment and renderer behavior must be confirmed against current source and configuration before implementation.
- This document is the approved design baseline. Implementation changes that materially alter cost policy, data ownership, authorization, publishing behavior, or hosting architecture require a design update and explicit review.

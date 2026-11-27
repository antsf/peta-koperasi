# Implementation Plan — Local Discovery MVP

Date: 2026-10-20. Status: planned; no application changes implemented.

Contract: [implementation specification](../specs/local-discovery-mvp.md). Launch work and code execution require a later user instruction; this plan is not a claim of execution. [GLM implementation prompt](../prompts/glm-implementation.txt) is intended for that later run.

## 1. Working agreement

- Repo: `C:/src/peta-koperasi`; one checkout, no worktree/copy. Docs branch created for this task: `docs/local-discovery-spec-plan` from `3835057`.
- At planning time origin/main was an ancestor, with current HEAD one commit ahead for existing CI work. Preserve those changes; never reset to main and lose them. Re-fetch/re-evaluate ancestry before code; do not blindly replay the old base SHA.
- For implementation create a local `feat/local-discovery-mvp` branch from the latest safe reviewed base in this checkout; if it already exists, verify its relationship and purpose before reusing. Do not force switch/reset/stash/delete unrelated WIP. Documentation WIP for this same task can be carried safely to the feature branch if Git permits; unrelated/conflicting WIP needs user direction.
- No commit/push/PR/tag/deploy, production migration/data write, seed, external outreach, key rotation or paid provider call without explicit authorization. Do not edit protected `CLAUDE.md`.
- Implement all independent P0+P1 code packages below, not only a visual mockup or the first patch. P2/P3 are human pilot/product decisions, not automatic tasks for the agent.
- Use RED -> smallest implementation -> focused tests -> refactor. Reuse production helpers in tests. Run risk-focused suites per package, then full gates once at final integration; do not repeatedly rerun unrelated tests for every file change.

## 2. Baseline and scope discovery — WP-00

Requirements: establishes evidence for all REQ-001..REQ-015. Dependencies: none.

Read `CLAUDE.md`, `soul.md`, root `SPEC.md`, implementation spec, this plan, package/lockfile, CI and actual affected source. Inspect current status/diff/branch/remote ancestry first. Confirm existing unit tests and TypeScript before attributing new failures. Do not assume 66 old passing tests are current evidence.

Discover available Node/npm, Docker/Postgres/Supabase CLI, browser and credential-presence metadata without printing secrets. Never run `db push`, reset, seed or migrate against an `.env` project merely because it is configured. Local integration requires an explicitly disposable target with confirmed host/database identity; existing URL is not authorization.

Create `docs/plans/local-discovery-progress.md` when coding actually starts, with:

- baseline commit/branch and pre-existing WIP/failures;
- each work package status (not-started/in-progress/blocked/done);
- each REQ status (pass/fail/unverified), evidence commands/paths and skipped checks;
- migration files and local/staging application status separately;
- next concrete step, unresolved decisions, safe resume instructions.

Exit: baseline known, local scope safe, test commands discovered, risks recorded. Do not create a fake progress report during the docs-only task.

## 3. P0 — integrity and honest behavior

### WP-01 — Rendering, projections and request/error contracts

Requirements: REQ-001, REQ-007, REQ-011, part REQ-013. Depends on WP-00.

Likely touchpoints: `src/components/map-view.tsx`, `src/app/point/[id]/page.tsx`, `src/lib/validation.ts`, `src/lib/geo.ts`, `src/types/index.ts`, stats/regions route handlers and corresponding tests.

1. Add failing tests for popup text and JSON-LD breakout strings. Replace HTML interpolation with safe DOM/text rendering and safe JSON-LD serialization. Avoid moving server trust into input regexes.
2. Centralize safe public summary/detail projections, including nullable kecamatan and correct photo comment/contract. Do not expose row spreads containing future sensitive fields.
3. Validate UUIDs and query/body inputs before DB effects; distinguish actual 404 from downstream errors.
4. Make stats check all query errors; regions check HTTP status. Define honest loading/empty/error/stale/limited state and retry semantics, not console-only failures.
5. Update helpers/routes together without adding wrappers or inline DB queries that violate repo rules.

Evidence: focused Vitest route/helper/escaping/error tests; manual local hostile-text smoke when a browser is available. Commit/push are still not authorized. Exit: no unsafe known sink, projections safe and state errors have explicit contracts.

### WP-02 — Atomic voting, DB permissions and shared rate limits

Requirements: REQ-001, REQ-002, REQ-013; supports REQ-015. Depends on WP-01 contracts.

Likely touchpoints: additive SQL migrations after actual latest migration, new helpers under `src/lib/supabase/`, `vote/route.ts`, submit route, shared production vote function and tests.

1. Extract the production transition function used by TypeScript tests; do not merely keep a duplicated state machine inside a test file.
2. Add restricted transaction/RPC: row lock, terminal check, unique tuple insert, current-counter increment, exact transitions, committed output. Preserve `idx_votes_dedup` and existing votes.
3. Replace route read/insert/update with the helper/RPC. Map duplicate/missing/terminal/dependency errors exactly; never ignore update errors or blind retry an uncertain commit.
4. Add atomic fixed-UTC-hour quota helper/table/RPC (10 submit/30 vote per hashed IP); Retry-After; no raw values or per-process bypass. Bound fingerprint header and document trusted proxy extraction.
5. Revoke inappropriate PUBLIC/anon base-table access and internal RPC execution. Test exact signature/overload grants and public-read projections. No new admin or generic override endpoint.
6. Add disposable-DB integration for unique/same-tuple concurrency, three distinct upvotes reaching approved, terminal rejection, forced rollback and quota races. A many-upvote test must not expect votes to continue after terminal closure.

Evidence: Vitest production-logic/API tests plus real isolated DB assertions. Migration text/mocks alone cannot pass REQ-002. If local DB unavailable after discovery, write/run independent code tests and mark integration unverified; do not aim the tests at production or claim integrity is proven.

Exit: all code paths use the atomic write contract; grants/quota/dedup are covered. Actual application of migration is separately recorded.

### WP-03 — Private photo delivery and partial submission outcomes

Requirements: REQ-008, REQ-010, part REQ-011/013. Depends on WP-01/WP-02 access contracts.

Likely touchpoints: `src/lib/geo.ts`, storage helpers, new `/api/points/[id]/photo`, existing submit route/form/photo display, DB/storage migration instructions.

1. Add tests across pending/approved/flagged/removed. Removed has null URL and denied photo read; every other status can have a valid photo.
2. Replace public bucket URLs with dynamic status-aware application URLs; private bucket ACL, no-store, no image optimizer/CDN path that bypasses a new status check. Validate internal stored paths and never accept user URLs.
3. Implement allowed image content/byte/dimension validation and server-derived extension/path. Justify any new direct dependency rather than assuming a transitive package is supported.
4. Keep record-first submission honest: if optional upload/attach fails after record commit, return saved id plus warnings. Attempt safe cleanup only of that request's new orphan; report photo failure in UI without resubmitting a second record.
5. Document access migration for existing public buckets/links and in-flight/downloaded-photo limitation. Do not change remote bucket settings automatically.

Evidence: route/storage mocks and failure-injection tests; isolated storage ACL/direct-URL verification if available. Exit: app and API visibility match; storage deployment still requires separate readback.

## 4. P1 — useful local discovery

### WP-04 — Bounded search, region metadata and extent

Requirements: REQ-003, REQ-004, part REQ-009/014/015. Depends on WP-01/02.

Likely touchpoints: validation/types, `src/lib/geo.ts`, new SQL RPC signature(s), points/regions/extent routes and tests.

1. Compose query validation for finite world bbox, ordering, Indonesia intersection, q<=100, region parents/status enum; blank coordinates must not become zero.
2. Add literal case-insensitive q with escaped wildcard characters, nullable kecamatan filter, deterministic name/id ordering, LIMIT 501 and trim-to-500 response metadata. Do not replace ST_Within or use lat/lng comparisons.
3. Define a migration strategy that removes ambiguity and weak grants from old RPC overloads. Route all consumers through one documented contract.
4. Aggregate region options in DB. Retain provinsi/kabupaten_list, add typed `kecamatan_by_kabupaten`, and support the queue's selected status so pending-only/flagged-only areas remain selectable.
5. Add extent aggregate and single-point/no-data handling. Extent is data extent, not official boundaries. Inspect geography-to-geometry index compatibility and query plan before adding a justified expression index.

Evidence: validation/route tests; 499/500/501+ and interior/boundary/outside DB tests; metadata beyond default row cap and pending-only region tests. Inspect representative EXPLAIN, do not require planner index use on tiny fixtures. Exit: no point-download-all path; full type/SQL/caller contract coherent.

### WP-05 — Home discovery controller, list and fluid map

Requirements: REQ-004, REQ-005, REQ-006, REQ-011, REQ-012, part REQ-013. Depends on WP-04, with WP-01 state contract.

Likely touchpoints: home page, map-view, region-filter, small results/search/controller components and global theme CSS only where justified.

1. Make one typed state for q, area, status, filter hierarchy and selected point. Pure helpers can implement cascade and request-generation rules; avoid a new state-management dependency.
2. Rebind or ref-read current map callbacks, abort prior requests and reject stale-generation results. Keep old results explicitly stale on refresh/failure; retry retains selection/filter intent.
3. Build name search, status/area context, result list and connected map. Avoid desktop/mobile hidden duplicated functionality or nested page-wrapper scroll containers. Preserve Leaflet dynamic import and StrictMode-safe init/cleanup.
4. Add opt-in location button, permission/timeout/manual fallbacks and a supported-area query. No automatic permission prompt, GPS persistence or globally-nearest claim.
5. Provide safe marker labels/popups, keyboard list, sensible focus and accessible status announcements. Motion is feedback only; reduced motion applies to camera calls too.

Evidence: focused query/controller tests for stale ordering and filter->zoom behavior; manual narrow/wide/fluid/keyboard/permission/reduced-motion checklist. Do not add E2E suite or a heavy animation library. Exit: a resident can find/open a result with or without using the map.

### WP-06 — Detail, share, contribution and verification integration

Requirements: REQ-007, REQ-008, REQ-009, part REQ-005/010/011/012. Depends on WP-03/04/05.

1. Update detail and new JSON detail route to the same safe projection; truthful community/created-at copy, optional contacts, validated OSM link, share/copy fallback.
2. Preserve submit form's existing map/photo behavior, honeypot/bounds/hashing; integrate quota and photo warning responses. No automatic retry of ambiguous submission and no arbitrary status input.
3. Extend existing `/pending` to pending/flagged views, status-specific metadata and viewport filtering. Show subset/no-data counts honestly; photos remain visible for eligible records.
4. Keep terminal vote controls disabled and reconcile committed server status/counters after a vote. Never optimistically manufacture approved/removed without server confirmation.
5. Reconcile README/CONTRIBUTING/root SPEC descriptions that contradict the photo/visibility contract or new functionality. Do not edit protected CLAUDE.md. Do not replace unverified historical market claims with new invented facts.

Evidence: focused route/domain/partial-submit/queue tests and manual end-to-end walkthrough checklist only (no committed E2E framework). Exit: discovery->detail->contribution/verification is coherent, not isolated components.

## 5. Integration, evidence and operations

### WP-07 — Migration safety, diagnostics and release runbook

Requirements: REQ-013, REQ-014, REQ-015 and all DB-dependent requirements. Depends on WP-02/03/04; can prepare docs in parallel with UI.

- Provide an explicit integration command/script/config for disposable local DB tests; name the target and destructive boundary. Never reuse a production URL as fallback. Keep privileged test credentials out of test output and fixtures.
- Exercise both fresh 001->002->new migrations and existing-schema upgrade with representative rows/votes. Do not edit historical migrations to make fresh tests pass while leaving upgrades broken. Record exact RPC signatures and grants after migration.
- Verify local storage policy/access if available; prepare owner-run staging readback and restore/rollback instructions. Rollback must not re-enable unsafe anon access or non-atomic votes; fail closed if an old app is incompatible.
- Document safe route-template/status/duration/error-code diagnostics; not request body/identity/query string. Provider log retention, spending cap, operational owner and dependency policy review are human release gates.
- Use measured own-staging API performance only. Define fixture, duration/cache/runner and hot-point workload; do not load-test public OSM/geocoding. Missing staging means an unverified target, not invented latency.

Exit: executable local migration/integration path and honest evidence, or explicit remaining environment blockers. A runbook is not proof a restore/staging deployment happened.

### WP-08 — Final verification and code review

Requirements: REQ-001..REQ-015. Depends on all implementation packages.

Commands discovered from this checkout (recheck package/CI after changes):

```text
npm test
npx tsc --noEmit
npx vitest run --coverage
npm run build
git diff --check
```

If installing from a clean dependency state, `npm ci` uses the lockfile; do not run it unnecessarily over working dependencies or add an invented `npm run lint` script. CI currently enforces **60%** coverage from `coverage/lcov.info`; preserve or improve the gate. Check reported coverage without shrinking include lists, adding blanket ignores, or suppressing errors to fake compliance. Coverage alone is not acceptance.

Run the new documented disposable-DB/storage integration command and manual browser checklist separately. Build can require public build-time environment/font access; if unavailable report exact cause without printing values, and do not mark a skipped build as pass. Do not use invented data/API responses as proof of deployed functionality.

Review the full diff against the spec using requesting-code-review skill when available. Review correctness, SQL privileges/concurrency, migration compatibility, privacy, projection, state races, UI accessibility and scope. Fix blockers and rerun affected checks; run full gates once more if fixes change integration risk.

Final report/progress matrix includes: requirement id; pass/fail/unverified; source of rule; evidence artifact/command + exit; skipped/failed constraints; migration applied where; modified paths; git state; and remaining public-release gates. Clearly distinguish complete code from unverified DB behavior or unpublished deployment. Do not summarize an unverified requirement as done.

## 6. Dependency graph and execution boundary

```text
WP-00
  -> WP-01 -> WP-02 -> WP-03
                   -> WP-04 -> WP-05
WP-03 + WP-04 + WP-05 -> WP-06
WP-02 + WP-03 + WP-04 -> WP-07
WP-06 + WP-07 -> WP-08
```

Parallel reasoning/read-only reviews are optional, but concurrent agents must not edit the same checkout files or run conflicting migrations. Small sequential packages are sufficient. Stop only the package truly blocked; continue independent safe work, then report partial acceptance precisely. If the next action is a protected edit, destructive operation, remote write, paid call or product-rule change, ask for approval instead of assuming it.

## 7. Unresolved decisions — not excuses to invent defaults

Human gates before public pilot: selected locality and licensed dataset; recruitment; budget/ops/privacy owners and retention; deployed role/storage/provider-policy verification; accepted performance/user-study thresholds; and whether approved-terminal correction limitations are acceptable. These do not justify fabricating records, adding admin tools or quietly changing the MVP.

No schedule is promised because implementation has not been authorized/executed and DB/storage/ops prerequisites are unknown. Use package exits and evidence, not made-up calendar dates.

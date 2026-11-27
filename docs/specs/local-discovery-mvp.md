# Specification — Local Discovery MVP

Status: implementation target for review; not implemented or deployed.
Date: 2026-10-20.
Baseline: `3835057`, which contains the existing CI changes ahead of `origin/main`. Revalidate the checkout before implementation.

Related: [plan](../plans/local-discovery-mvp.md), [GLM prompt](../prompts/glm-implementation.txt), [root SPEC](../../SPEC.md), [locked rules](../../CLAUDE.md).

## 1. Outcome and authority

Help a resident choose an area, find a cooperative, understand available information, and contact it or open its location. A useful result matters more than the number of pins. Start with one owner-selected pilot locality; do not claim nationwide completeness or verified user demand.

This document makes the proposed vault concept implementable. For this workstream it specifies the detailed behavior of changed features where the historical root SPEC is incomplete. It does not override `CLAUDE.md`, authorize editing that protected file, approve a product launch, or authorize execution of code merely by existing. The user's current request is for documents. The implementation prompt is intended for a later, explicit coding-agent run.

Source notes: `C:/src/alchemist/01_Transmutasi/Current-Projects/peta-koperasi/system-concept-20261020.md` and `prd-generator-20261020.md`. Treat these as historical/proposed context, not as proof that new code exists. Preserve REQ-001 through REQ-015 below. If sources conflict with a locked rule, report the exact conflict; do not silently change governance.

## 2. Scope

Implement locally: secure rendering/access, atomic voting and shared rate limits, honest error states, protected photos, bounded discovery/search/three-level region filters, synchronized list/map, opt-in nearby area, actionable detail/share, existing anonymous contribution and a discoverable pending/flagged queue. Include focused tests, additive SQL migrations, migration verification and an operations checklist.

Not included: accounts, sessions, admin/privileged override routes, cooperative categories, comments/social features, analytics/tracking, exports, transactions/loans, legal certification, paid tiles, AI product features, native apps, full-national nearest search, offline tile downloads, microservices, queues, Redis or general edit/versioning workflows.

`approved` and `removed` remain terminal. An approved record cannot be edited/reopened/removed through a new backdoor. Do not promise continuously current data. Structured source provenance, observed-at/last-verified timestamps and governance for corrections are deferred, not silently invented fields.

## 3. Locked invariants

- No login, user accounts, admin UI or route that changes status outside community voting.
- Dedup by `(point_id, hashed_ip, hashed_fingerprint)` is mandatory. Preserve `idx_votes_dedup`; never disable/drop it or allow duplicate test bypasses.
- SHA-256 via existing hashing utility before storing IP/fingerprint. Existing columns named `*_ip` and `*_fingerprint` contain hashes, not raw values. Never expose either hashes or raw identities in public projections/logs.
- Submit bounds: latitude -11 through 6; longitude 95 through 141, inclusive.
- Every map-point list is server-side viewport-bounded using PostGIS `ST_Within` and `ST_MakeEnvelope`, not `.gte/.lte`, download-all filtering, or unbounded search.
- Only removed points hide photos. `photo_url` is null for removed; pending/flagged/approved can display their available photo.
- OSM tiles only. Bahasa Indonesia UI. Fluid layout, all functions accessible without breakpoint-dependent hiding; targets >=44x44 CSS px. TypeScript strict, named exports except Next.js-required entrypoint defaults, kebab-case, Tailwind, no unjustified heavy packages.
- DB access through helpers in `src/lib/supabase/` or `src/lib/geo.ts`, not inline in route handlers/components. Use the current stack; prefer small pure helpers plus explicit effects over a framework/DSL.
- Vitest unit/API tests, focused disposable-DB integration tests and manual browser/deployment checks; no committed E2E suite in v1.

## 4. User-visible behavior

### 4.1 Find

Home shows product purpose, area selection, a labeled name search, **Gunakan lokasi saya**, results and map, and secondary contribution/verification actions. List and map share one response and selected ID. A result is accessible without interacting with Leaflet. Use a fluid grid/stack, not separate hidden mobile/desktop feature sets.

Search label explicitly says **Cari nama di area peta ini**. Filters are provinsi -> kabupaten -> kecamatan; changing a parent clears dependent selections. Pan/zoom preserves q/status/filters. Province selection requests the extent of existing matching approved data and then queries the new viewport. Extent is not a legal/administrative boundary. Single-point extents receive display padding; an empty extent returns a clear no-data state, not bogus coordinates.

The same current selection highlights card/pin without stealing keyboard focus. Search is debounced (300ms); moving the map is debounced (300ms). Abort obsolete requests and enforce a generation/latest-query check even if abort races. A slower prior response must never overwrite newer results.

### 4.2 Nearby

Request browser location only after the explicit button click. Center a display area around it, then run the usual viewport query. Do not claim the returned subset is the globally nearest cooperative. Denied/unsupported/timeout permits manual selection. Do not persist GPS or location in localStorage, a cookie, a DB, or application logs. Bounding boxes necessarily disclose approximate search area to the API and map providers; explain that honestly rather than claiming no location leaves the browser.

### 4.3 Detail and contribution

Use only real fields: name, address, administrative area, optional phone/email/photo, status/counters and `created_at` labeled **Ditambahkan**. No fabricated opening hours, services, legal verification, contact availability or freshness. Community approval means agreement about submitted location/data, not a financial/legal endorsement.

Phone/email actions only render when available; open location using an OSM destination URL with validated numeric coordinates. Sharing uses Web Share when supported, otherwise copy link with a usable fallback. No outbound call/message happens automatically.

Preserve anonymous submission, honeypot, validation and successful pending-detail link. Disable duplicate local clicks while a request is in flight. Submission POST is not promised idempotent: after an ambiguous network failure do not automatically replay it or assert that no record was saved.

### 4.4 Verification

`/pending` remains a working route; add explicit pending/flagged views and area filtering so recovery from flagged is discoverable. Use the same bounded spatial query helpers. If one area exceeds 500, label partial results and ask for a smaller area; never show a subset count as a global queue total. Empty filtered results do not mean all submissions nationally are verified.

## 5. Data and read contracts

Keep `koperasi_points` and `votes`; preserve deployed history. Use append-only numbered migrations after the current `001`/`002` rather than rewriting applied SQL. Re-discover numbering when implementation starts.

Public point summary: `id,name,latitude,longitude,kabupaten,provinsi,kecamatan,status,upvotes,downvotes`. Add `kecamatan` as nullable to existing summary types. Public detail adds existing address/kelurahan/contact/created_at fields and a status-aware application `photo_url`; never include `photo_path`, submitter/voter identities or arbitrary DB columns.

Keep existing response wrappers unless an additive field is documented. All handlers validate route/query/body input with Zod before effects; use finite numbers and explicit missing/empty handling rather than coercing an empty coordinate to zero.

### 5.1 Endpoint contracts

| Endpoint | Input | Successful response |
|---|---|---|
| `GET /api/points` | Required `north,south,east,west`; `status` defaults approved and accepts approved/pending/flagged; optional q/provinsi/kabupaten/kecamatan | `{data: PointSummary[], count: number, limited: boolean}`; count is number returned, <=500 |
| `GET /api/regions` | Optional province/kabupaten parents; status defaults approved, accepts approved/pending/flagged; validate hierarchy | `{data: RegionGroup[]}`; each group retains `provinsi:string,kabupaten_list:string[]` and adds `kecamatan_by_kabupaten:Record<string,string[]>`; sort/deduplicate choices and update consumers together |
| `GET /api/regions/extent` (new) | Province required; optional kabupaten and kecamatan under the parent; same status enum/default | `{data: {north,south,east,west} | null}`; null means no data for this region and status |
| `GET /api/points/[id]` (new) | UUID | `{data: PointDetail}`; detail HTML uses the same helper/projection |
| `POST /api/points` | Existing multipart form fields; optional `photo`; existing honeypot; identity from trusted server IP extraction and `x-fingerprint` header | 201 `{data:{id,status:'pending'},message,warnings?:string[]}`; never accept status/counters/identity overrides |
| `POST /api/points/[id]/vote` | UUID; JSON `{vote_type:'up'|'down'}`; retain `x-fingerprint` header, not a new JSON fingerprint field | `{data:{upvotes,downvotes,status},message}` from committed DB output |
| `GET /api/points/[id]/photo` (new) | UUID only; no arbitrary bucket/path/URL input | Validated image stream for non-removed record with stored photo; no-store; otherwise 404, or 503 on dependency failure |
| `GET /api/stats` | None | Existing `{data:{total_approved,total_pending,total_provinces}}` only if all required queries succeed |

Error shape stays `{error:string}`, optionally add a stable `code`. Use Indonesian user-facing messages. Status: 400 malformed/invalid input; 404 missing detail/photo; 409 duplicate vote; 422 terminal vote; 429 quota exhausted with `Retry-After`; 503 dependency unavailable. Do not misclassify DB failure as record-not-found or an empty result. Never send SQL/provider diagnostics or secrets to clients.

UUIDs must be validated before DB calls. Optional q is trimmed, maximum 100 characters. Region strings maximum 100; empty optional values normalize to absent; kabupaten requires provinsi and kecamatan requires both parents. Reject invalid hierarchy with 400, rather than searching unrelated names.

### 5.2 Spatial and text semantics

- Validate viewport world ranges (lat -90..90, lon -180..180), finite values, south<north and west<east; no antimeridian-wrapped query. Intersect with supported Indonesia bounds before PostGIS. A no-overlap area returns 400 `AREA_OUTSIDE_SUPPORTED_BOUNDS`; UI requests manual supported-area selection. Do not reuse the old padded ViewportSchema unchanged: the normal national map can produce a larger visible bbox.
- Bind all SQL parameters; q is a literal case-insensitive substring of name. Escape SQL LIKE wildcard characters `%`, `_` and the escape character. Never concatenate user SQL or treat q as regex.
- Query `ST_Within(location::geometry, ST_MakeEnvelope(...,4326))` with exact optional filters, status and q. Keep strict boundary semantics of ST_Within; tests distinguish interior, edge and outside instead of silently substituting a different predicate.
- Order deterministically by `name,id` (both ascending). Fetch 501 matches, trim to 500, set limited from the extra row. At exactly 500 set limited=false. Never expose the sentinel row.
- An additive/versioned RPC signature must not leave an ambiguous old overload or a weaker publicly executable function. Explicitly document grants for each exact signature and migrate callers with it.
- Region options and extent are SQL aggregates over the selected status (approved by default), not application-side grouping after an API row cap. The verification queue requests pending/flagged metadata too, so a region with no approved records remains discoverable. Null kecamatan is omitted from options. Preserve original display names; do not silently rewrite existing point data. Build keyed objects safely rather than mutating prototypes with user-derived region names.
- Preserve existing GiST index. Because the query casts geography to geometry, inspect the actual plan and add a matching expression index if needed; do not assume the existing geography index automatically optimizes the cast. Inspect plans on representative data; an index scan is not mandatory on tiny tables.

## 6. Writes, consistency and access

### 6.1 Atomic vote

Use a server-only DB RPC transaction. SELECT the point FOR UPDATE; validate eligibility; check/insert with mandatory unique tuple; increment current locked counters; compute the allowed transition; write and return committed state. A failure at any step rolls back vote/counters/status together. SQLSTATE/error mapping is explicit and tested. No blind success after an ignored update error.

| Current | Condition after vote | New |
|---|---|---|
| pending | upvotes >=3 | approved |
| pending | otherwise downvotes >=3 | flagged |
| flagged | downvotes >=6 | removed |
| flagged | otherwise upvotes >=5 | approved |
| approved/removed | any new vote | reject 422; unchanged |

For pending, approval has precedence if an inconsistent imported row already satisfies both thresholds. For flagged, removal has precedence. Do not create new transitions. A concurrently delayed vote rechecks eligibility under lock; it cannot overwrite a terminal state.

Concurrency oracles must account for terminal closure: three concurrent unique upvotes on fresh pending produce 3 votes, count=3, approved. Additional requests after closure are rejected, not expected to all insert. Same-tuple concurrency produces exactly one row and one increment; a retry receives 409. Test updates that fail after insert and verify rollback with a real disposable DB, not only mocks. Production domain tests import production logic; SQL integration verifies its parity, not a copied test-only state machine.

### 6.2 Rate limits and identities

Keep quotas 10 submission attempts and 30 vote attempts per hashed IP per one-hour window. Use an explicitly documented fixed UTC one-hour bucket for the new cross-instance limiter (not a claim of strict rolling-window behavior). Atomically consume a token in DB with action/hash/window unique key. Token accounting is separate from the business transaction: a syntactically valid attempt can consume quota even when later rejected as duplicate/terminal. Derive the key before storage; never persist raw IP/fingerprint. Return Retry-After until the bucket reset. Failure to check quota returns 503, not an in-memory fail-open bypass. Expired limiter buckets can be purged without touching votes/dedup.

Validate/bound `x-fingerprint` length at entry (<=512 characters); preserve the existing documented missing-header fallback unless a locked contract says otherwise. Do not trust arbitrary forwarded-IP headers outside the verified deployment proxy boundary; document the trusted ingress assumption and test existing extraction behavior. Fingerprint/IP hashing is not proof of one human and cannot solve Sybil attacks.

### 6.3 Database role boundary

Anonymous visitors use validated server APIs; no authentication is added. Deny anon/PUBLIC direct INSERT/UPDATE/DELETE and execution of internal write RPCs. Also prevent direct SELECT of base tables that expose identities/votes; route public reads through explicit backend projections. Check inherited PUBLIC grants, exact function signatures, sequence privileges where relevant and SECURITY DEFINER search_path. Backend service credentials stay server-only. There is no status override endpoint, generic privileged SQL endpoint or admin role accessible to users.

Test actual grants/RLS with anon, not just a SQL text search. Existing deployed policies are unknown; do not claim the migration is deployed merely because a file exists.

### 6.4 Submission and photo partial success

Keep record-first submission unless implementation justifies a simpler compatible approach. Once a pending record commits, do not respond as if nothing was stored merely because an optional photo failed. Return 201 with the same id and explicit warning; UI says the record was saved but photo failed, without automatically resubmitting a duplicate.

Use JPEG/PNG/WebP only, <=5,242,880 bytes; check content signature and dimensions via a suitable validated decoder/header parser, not only extension/MIME. Reject invalid or >4096px-side/>16,000,000-pixel images with 400 before insert. Any added parser dependency needs justification and declared direct dependency; do not import undocumented Next.js transitive internals.

Server generates the path and extension from validated type. If upload succeeds but attaching photo_path fails, remove only that request's new object; report the persisted-record warning and redact any cleanup failure. Never silently claim photo success. No general record-edit API is introduced.

Private storage; dynamic photo route checks point status before reading the validated internal object path. No raw public object URL, no signed URL handed to client, no cache/Next image optimizer serving photos after removal; set Cache-Control no-store and avoid static/CDN caching. If a new photo request sees removed it returns no image; requests already authorized/in-flight or files already downloaded cannot be revoked. Existing public URLs/caches require an owner-approved storage access migration, not a promise that all old copies disappear.

## 7. UI states, accessibility and privacy

State model: initial/loading, ready, empty, error, stale/refreshing, limited. Only a successful empty response is empty. Keep previous results during refresh if visibly marked stale; a failed refresh never relabels them as current. Retry retains q/filter/area. Stats query errors show unavailable, not zeros. HTTP non-2xx region responses are failures, not empty dropdown success.

No focus stealing on marker/list refresh; semantic headings/labels, visible focus, touch targets >=44x44, keyboard-accessible list and controls, readable contrast. Home map retains a bounded remaining-viewport region; other routes flow normally, without nested page-wrapper scrolling. Follow locked layout rules.

Use short 120–240ms opacity/transform feedback where useful; no endless marker bounce, decorative canvas or animation dependency. Reduced motion must also switch off Leaflet camera animation, not just CSS animation durations. No committed E2E suite is needed to perform a manual browser smoke check.

No visitor-location persistence and no analytics/tracking. Application logs contain route template/status/duration/safe error code/correlation only, not full URLs/query bbox/q/body/phone/email/photos/hash identities/keys. Provider access logs and retention must be reviewed before public pilot. Hash retention must not delete dedup records while a point remains votable. No claim of no infrastructure telemetry without checking providers.

## 8. Acceptance registry

Every ID needs pass/fail/unverified plus evidence. All are initially unimplemented; historical unit-test passes are not new feature evidence.

| ID | Observable acceptance | Required verification |
|---|---|---|
| REQ-001 | Popup and JSON-LD treat malicious user text as data; no identity/secret projection or anon base-table write/read bypass | Unit sink tests, manual local payload check, role/grant integration and bundle/environment handling review |
| REQ-002 | Dedup and transitions exactly follow section 6; concurrent votes cannot lose counts or overwrite terminal; failure rolls back | Production-helper unit tests + disposable-DB concurrency/rollback/terminal integration |
| REQ-003 | All map points viewport bounded; stable order; 499/500/501+ cases and strict spatial boundary semantics correct | Validation/API/DB tests, SQL plan inspection; list and map same subset |
| REQ-004 | q and three-level filters cascade, extent works, pan/zoom preserves filters, stale response cannot win | Query/controller unit tests, HTTP tests, manual rapid-change/zoom checks |
| REQ-005 | One selected id connects cards/pins; full discovery usable by keyboard and fluid layout without hidden feature sets | Focused controller tests and desktop/narrow-width/keyboard manual checklist |
| REQ-006 | GPS opt-in only; denied/timeout/manual flow works; no GPS persistence or misleading global nearest label | Manual permission matrix and request/storage/log review |
| REQ-007 | Detail/share/contact/location work with missing fields; added date/status wording is honest | Projection/link tests and manual missing-contact/share checks |
| REQ-008 | Anonymous validated submission always starts pending; honeypot/bounds/hash/photo constraints and partial success honest | Route/helper tests, DB pending/hash assertions and upload/attach cleanup failure tests |
| REQ-009 | Both pending and flagged are discoverable in bounded queue; no-data/partial counts honest; terminal votes unavailable | Query/vote tests and manual queue/detail check |
| REQ-010 | Non-removed photos available when present; removed photo_url null and new photo reads denied; bucket private | Four-status projection/route tests + disposable-storage ACL/direct-URL verification |
| REQ-011 | Distinct loading/empty/error/stale/limited; stats failures not zero; retry preserves query | State/stats/regions unit/API tests and manual failed/slow dependency smoke |
| REQ-012 | Targets >=44x44, labels/focus/keyboard/contrast and reduced CSS+camera motion verified | Manual accessibility and reduced-motion browser checklist |
| REQ-013 | No auth/admin/tracking/raw identity storage or sensitive log leakage; shared limiter atomic and dedup retention safe | Schema/role/log/bundle review, rate-window/concurrency tests; provider retention owner decision before release |
| REQ-014 | Performance workload/target documented and measured honestly; 10x failure cannot corrupt writes | Own-staging API measurements, query plans and hot-point integration; no load on public tile/geocoder |
| REQ-015 | Fresh-schema and upgrade migrations, storage/grants, rollback/restore and operational gates have evidence | Disposable integration, migration checklist, staging readback/restore and owner approvals; no automatic public deployment |

## 9. Performance and release boundary

Planning assumptions, not observed demand: 10,000 visits/day x 10 reads = 100,000 map reads/day, about 1.16 average RPS. Proposed baseline burst is 10 read RPS + 1 vote RPS; 10x stress is 100 reads + 10 votes RPS. Warm read target p95 <=750ms and server errors <1% on an agreed own-staging workload. Test report must state dataset, duration, cache/cold/warm conditions, runner location and failure categories. Do not fabricate a result or treat a tiny fixture as proof of national capacity. Do not hit third-party OSM/geocoding with a load test.

Technical code can be implemented with unresolved business pilot decisions, but public launch remains blocked on: pilot locality and licensed data; named budget/ops/privacy owner; retention/provider-policy review; actual deployed grants/storage verification; restore/rollback evidence; acceptance of user-study/performance targets; and the decision on terminal-approved correction limitations. No scraping/seed/outreach/paid service or production data/schema write is authorized by these documents.

Definition of done for code: implementation/tests for all local requirements; no blocking review findings; actual test/typecheck/coverage/build evidence; explicit unverified external gates, not a false claim that every REQ has passed. If a requirement needs missing DB/storage/browser tooling, preserve that as an unresolved acceptance item while completing independent local work. See plan for staged tasks and exact reporting.

# GMS Backend — NestJS Project Setup Prompt
**Prepared:** April 20, 2026
**Use this file as a paste-in prompt for a NestJS scaffolding conversation.**

---

## CONTEXT

You are setting up the **NestJS backend** for a logistics management platform called **GMS (General Messenger Service)**. The system manages courier/logistics operations including bookings, manifests, delivery, billing, and franchise management for a multi-branch, multi-portal organization.

---

## TECH STACK

- **Backend:** NestJS (TypeScript), PostgreSQL
- **ORM:** **Prisma** (preferred over TypeORM — stronger typing, safer migrations, better DX at this table count). If the team is locked into TypeORM, enforce: `synchronize: false` always, all changes via migrations only.
- **Queue / Async:** **BullMQ + Redis** — required from Phase 1 for SMS, notifications, SLA escalation jobs, and tracking update events. Do NOT rely on synchronous execution for any of these.
- **Auth:** JWT (access token) + session table for single-active-session enforcement
- **File Storage:** AWS S3 (pre-signed URL pattern — backend generates URL, client uploads directly)
- **SMS:** MSG91 (or configurable via env — provider abstracted behind an `ISmsService` interface, dispatched via BullMQ `notifications` queue)
- **Throttling:** `@nestjs/throttler` + per-role limits + API key usage tracking
- **Validation:** `class-validator` + `class-transformer` on all DTOs
- **API style:** RESTful with versioning (`/api/v1/`)
- **Portals served by this same backend:**
  - **GMS Tracker** — web portal for internal staff (HO / ZO / RO / Branch)
  - **GMS Infoway** — web portal for franchise partners (CF / OF / DC)
  - **GMS Worldwide** — customer-facing web portal (tracking, complaints, password reset)
  - **GMS POD** — React Native mobile app for delivery executives

---

## DATABASE — 89 TABLES (PHASED IMPLEMENTATION)

All tables are defined in `developer_docs/additionalfeatures_db_diagram_9april26.md`. **Do NOT scaffold all 89 tables upfront** — implement only the Phase 1 MVP set first. Remaining tables are stubbed as empty migration files but have no entities or services until their phase.

### Phase 1 MVP — 29 Tables (implement fully)

| Concern | Tables |
|---|---|
| **Auth** | `user_accounts`, `user_sessions`, `password_reset_tokens`, `roles`, `permissions`, `role_permissions`, `user_roles` |
| **Geography** | `countries`, `zones`, `states`, `cities`, `pincodes`, `pincode_tat_configs`, `cutoff_configs`, `holiday_calendars` |
| **Org / Branch** | `organizations`, `offices` |
| **People** | `employees`, `customers` |
| **Core Ops** | `cnno_configs`, `cnno_pool`, `consignments`, `tracking_statuses` |
| **Manifest** | `manifests`, `manifest_items`, `delivery_assignments`, `delivery_updates`, `pod_captures` |
| **Blocking** | `entity_block_configs` |

### Phase 2 — Add when Phase 1 is stable

`rate_cards`, `discount_rate_cards`, `slab_rate_configs`, `invoices`, `invoice_line_items`, `payments`, `consignment_complaints`, `complaint_sla_configs`, `franchise_partners`, `franchise_pincode_coverage`, `collection_centers`, `business_associates`, `customer_approvals`, `customer_documents`, `customer_pincodes`, `customer_branch_visibility`, `employee_documents`, `vendors`

### Phase 3 — Advanced ops and audit

`book_categories`, `book_category_ranges`, `purchase_orders`, `books_inward`, `book_issues`, `book_transfers`, `book_returns`, `book_releases`, `book_controls`, `manifests_item_scans`, `delivery_update_gps`, `delivery_otps`, `rto_records`, `epod_requests`, `pod_extracted_data`, `co_loader_entries`, `load_alerts`, `cnno_transfers`, `bag_tags`, `unbooked_cnno_holds`, `driver_routes`, `driver_route_stops`, `reverse_bookings`, `suspense_bookings`, `consignment_attachments`, `audit_logs`, `deletion_log`, `bulk_import_log`, `sms_logs`, `sms_notification_configs`, `label_print_configs`, `dashboard_configs`, `api_definitions`, `biz_segment_master`, `tax_types`, `gst_rates`, `fuel_charges`, `non_delivery_reasons`, `departments`, `designations`, `employee_types`, `customer_field_configs`, `pincode_tat_configs` (already Phase 1), `non_delivery_reasons`, `payments`

---

## PROJECT STRUCTURE TO GENERATE

Start with **4 merged modules** (not 16). Split modules only when a single module exceeds ~5 services or clear bounded-context reasons emerge.

```
src/
  main.ts
  app.module.ts
  common/
    decorators/
      current-user.decorator.ts
      roles.decorator.ts
      idempotency-key.decorator.ts
    guards/
      jwt-auth.guard.ts
      session.guard.ts            ← validates single-active-session in user_sessions
      roles.guard.ts              ← permission-based check
      scope.guard.ts              ← data-level scope enforcement (branch/region/global)
    interceptors/
      audit-log.interceptor.ts
      session-activity.interceptor.ts   ← updates last_active_at + query_count
    pipes/
      idempotency.pipe.ts         ← rejects duplicate requests by idempotency_key
    filters/
      global-exception.filter.ts
    dto/
    enums/                        ← all TS enums mirroring DB enums
    utils/
      scope-filter.util.ts        ← builds WHERE clause based on user scope
  config/
    database.config.ts
    jwt.config.ts
    s3.config.ts
    sms.config.ts
    redis.config.ts
    throttler.config.ts
  modules/
    core/                         ← Auth + Users + Roles + Sessions (Phase 1)
      auth/
      users/
      roles/
    masters/                      ← Geography + Org + Config tables (Phase 1)
      geography/
      organization/
      configs/
    operations/                   ← Consignment + Tracking + Manifest + Delivery (Phase 1)
      consignment/
      tracking/
      manifest/
    billing/                      ← Invoices + Payments + Complaints (Phase 2)
      invoices/
      payments/
      complaints/
    notifications/                ← BullMQ workers for SMS, push (Phase 1 infra, events added per phase)
    storage/                      ← S3 pre-signed URL service
  queues/
    notification.queue.ts         ← BullMQ queue definition
    workers/
      sms.worker.ts
      escalation.worker.ts        ← SLA breach checker (replaces cron scheduler)
  database/
    prisma/
      schema.prisma               ← single source of truth for all 89 tables
    migrations/
    seeds/
```

---

## AUTHENTICATION ARCHITECTURE

### Single-Active-Session Enforcement (SL 78)
- On every login: set all previous `user_sessions` rows for the same `user_account_id` to `status = 'force_expired'`, then insert a new row.
- Every protected route validates that the JWT token matches the **single active session row** in `user_sessions`.
- Implement as a `SessionGuard` extending `JwtAuthGuard`.

### Session Activity Tracking (SL 85, SL 31)
- A global interceptor updates `user_sessions.last_active_at = now()` and increments `user_sessions.query_count` on every authenticated API request.
- "Online" definition: `last_active_at > now() - 5 minutes` AND `status = 'active'`.

### OTP Password Reset (SL 7, SL 87)
- `password_reset_tokens` table handles both employee (mobile OTP) and customer (email OTP) resets.
- `user_type` column discriminates: `'employee'` vs `'customer'`.
- OTP stored as SHA-256 hash. Expires in 10 minutes (`expires_at`). Single-use (`used_at` stamped on success).
- Customer resets additionally require `captcha_verified = true` before OTP is generated.

### RBAC + Data-Level Scope Control

- Tables: `roles`, `permissions`, `role_permissions`, `user_roles`.
- Guard: `RolesGuard` reads user's roles from `user_roles`, checks required permissions from `role_permissions`.
- Built-in roles: `super_admin`, `ho_user`, `zonal_user`, `regional_user`, `branch_user`, `delivery_executive`, `customer`, `franchise_user`.

**Data-level scope (critical — implement from day 1):**

Every authenticated user carries a `scope` object in their JWT payload:
```typescript
interface UserScope {
  scope_type: 'global' | 'zone' | 'region' | 'branch';
  scope_id: string | null;  // zone_id / office_id — null for global
}
```
A `ScopeGuard` + `scope-filter.util.ts` injects a WHERE clause into every query based on this scope. Rules:
- `ho_user` → `scope_type = 'global'` (sees everything)
- `zonal_user` → `scope_type = 'zone'`, `scope_id = zone_id` (sees only their zone's offices/consignments)
- `regional_user` → `scope_type = 'region'`, `scope_id = office_id` (RO and its branches)
- `branch_user` → `scope_type = 'branch'`, `scope_id = office_id` (their branch only)
- `franchise_user` / `customer` → scoped to their own `franchise_partner_id` / `customer_id`

The utility builds reusable Prisma `where` clauses:
```typescript
// example
getScopeFilter(user: ScopedUser): Prisma.ConsignmentWhereInput {
  if (user.scope_type === 'branch') return { booking_office_id: user.scope_id };
  if (user.scope_type === 'region') return { office: { reporting_to_office_id: user.scope_id } };
  // etc.
}
```

**Scope enforcement mechanism — use Prisma middleware, NOT optional utility calls:**
```typescript
prisma.$use(async (params, next) => {
  const scopedModels = ['Consignment', 'Manifest', 'TrackingStatus', 'DeliveryUpdate'];
  if (params.action === 'findMany' && scopedModels.includes(params.model)) {
    const scopeFilter = getScopeFilter(requestContext.user);
    params.args.where = { ...params.args.where, ...scopeFilter };
  }
  return next(params);
});
```
- Register this middleware in `PrismaService.onModuleInit()`.
- Direct `prisma.consignment.findMany()` calls without a scope filter are **forbidden** — enforce via code review rule: all list/report queries must go through the scoped Prisma instance, not raw prisma.
- `super_admin` role bypasses scope middleware (explicit allowlist, not default).

**Never skip scope filtering on any list/report endpoint.**

---

## KEY BUSINESS RULES TO IMPLEMENT

### Geography
- Every booking must validate origin and destination pincodes against `pincodes.service_*` flags before accepting.
- TAT calculation: fetch `pincode_tat_configs` for the destination pincode + service mode. Skip `holiday_calendars` dates and add ODA buffer if `pincodes.is_oda = true`.
- Cutoff time check: `cutoff_configs` for `office_id` (branch) — if booking is after cutoff, same-day dispatch is not possible.

### CNNO (Consignment Note Number)
- CNNOs are pre-allocated from `cnno_pool`. At booking, one is popped from pool and assigned.
- Pool is replenished by processing `book_issues` (consignment books assigned to a branch).
- `cnno_configs` drives the format prefix and range.

### Rate Card Matching
- Rate lookup: filter `rate_cards` by `customer_id`, `product_type`, `service_mode`, `origin` (zone code), `destination` (zone code), and `WHERE now() BETWEEN effective_from AND effective_to` and `is_simulation = false`.
- Store `rate_card_id` FK on `consignments` at booking time (never recalculate from live rate).

### Manifest Flows
- **OPMF** (Outgoing Pickup Manifest): Branch dispatches CNNOs to hub.
- **IPMF** (Incoming at hub): `manifest_item_scans.actual_pincode` and `actual_pcs` may differ from booking — flag mismatch.
- **DRS** (Delivery Run Sheet): Assigned to delivery executive. GPS captured per update in `delivery_update_gps`.
- Colour tracking: `manifest_item_scans` scan presence = green; absence = red (queried, not stored as a column).
- DRS regeneration (SL 56): Set `delivery_updates.can_regenerate_drs = true` for undelivered items; new manifest is created.

### POD & EPOD
- `pod_captures`: photo URL stored; AI extraction result in `pod_extracted_data` (provider: Google Cloud Vision / AWS Textract — configurable).
- `epod_requests`: digital signature + timestamp.
- `delivery_otps`: OTP sent to consignee for OTP-based delivery verification (SL 71).

### Complaint SLA (Revamped)
- `complaint_sla_configs`: `resolution_hours`, `escalation_l1_hours`, `escalation_l2_hours` per complaint type.
- At complaint creation: compute and store `sla_deadline = opened_at + resolution_hours` — do NOT recalculate on read.
- **SLA escalation runs as a BullMQ repeatable job** (`escalation.worker.ts`, every 15 min) — NOT a NestJS `@Cron`. The worker queries complaints where `now() - opened_at > escalation_l1_hours` and updates `escalation_level`, `auto_escalated = true` in a single `UPDATE WHERE` to avoid races.
- Status flow: `open → in_progress → escalated → resolved → closed`.

### Async Event Flow (BullMQ)

The following must NEVER block the HTTP response. All are dispatched to BullMQ queues after the primary DB write succeeds:

| Event | Queue | Worker action |
|---|---|---|
| `consignment.created` | `notifications` | SMS to consignee (booking confirmation) |
| `delivery.completed` | `notifications` | SMS to consignee + sender |
| `drs.assigned` | `notifications` | SMS to delivery executive |
| `complaint.raised` | `notifications` | SMS acknowledgement |
| `complaint.escalated` | `notifications` | SMS to ops supervisor |
| `otp.requested` | `notifications` | SMS OTP send |
| `sla.breach.check` | `escalation` | Repeatable job, every 15 min |

Pattern: Controller calls service → service writes to DB → service **enqueues** event via `NotificationService` → returns response. Worker processes event independently.

**Producer abstraction — controllers and services must NEVER use BullMQ directly:**
```typescript
// CORRECT
await this.notificationService.enqueue('consignment.created', { cnno, mobile });

// FORBIDDEN
await this.notificationQueue.add('consignment.created', { cnno, mobile });
```
`NotificationService` is the single injection point for all event dispatching. This allows mocking in tests and swapping queue providers without touching business logic.

### API Keys & Throttling

- External partners (courier aggregators) call the tracking API via API key.
- **Header:** `x-api-key: <raw_key>` — backend hashes with SHA-256 and compares against `api_definitions.key_hash`. Never store or log the raw key.
- Store `key_hash` (SHA-256), `usage_count`, `last_used_at` in `api_definitions`. Increment `usage_count` on every authenticated call (async — do not block response).
- Throttling rules (configure via `throttler.config.ts`):
  - Authenticated web users: 300 req/min
  - API key clients: 100 req/min
  - OTP endpoints: 5 req/10 min per IP
  - Unauthenticated (public tracking): 60 req/min per IP
- Apply `@Throttle()` decorator overrides on sensitive endpoints.

### Billing
- Invoice generation uses `invoice_line_items` with a `bill_type` column to distinguish customer invoices from RO/ZO inter-office partner billing.
- `payments` table tracks payment against invoices.

### Blocking
- `entity_block_configs`: `block_scope` = `booking_only` | `all` | `login`. Checked at booking creation and login respectively.

### Audit & Deletion
- `audit_logs`: written by global interceptor on every mutating API call (POST/PUT/PATCH/DELETE).
- **Exclusions — the audit interceptor must NOT log the following** (to prevent credential leakage):
  - `POST /auth/login`
  - `POST /auth/reset-password`
  - `POST /auth/verify-otp`
  - Any request/response body field whose key matches: `password`, `otp`, `token`, `key_hash`, `captcha`. Strip these fields before writing to `audit_logs.request_body`.
- `deletion_log`: written before any hard delete — captures the full row as JSON.

### Soft Delete Strategy
- All business-critical tables use **soft delete**: add a `deleted_at DateTime?` column. Prisma middleware filters `WHERE deleted_at IS NULL` by default on all read operations for these models.
- Tables using soft delete: `consignments`, `customers`, `employees`, `offices`, `organizations`, `manifests`, `rate_cards`, `invoices`, `franchise_partners`, `user_accounts`.
- **Hard delete is permitted only on:** `audit_logs` (archived), `sms_logs`, `password_reset_tokens` (expired), `cnno_pool` (consumed rows), `user_sessions` (force-expired, after 30 days).
- Before any hard delete: write the full row as JSON to `deletion_log`, then delete.

### Standard API Response Shape

All endpoints must return responses in this shape. Implement via a global `ResponseInterceptor`:

```typescript
// Single item
{ "success": true, "data": { ... } }

// Paginated list
{
  "success": true,
  "data": [ ... ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "totalPages": 5
  }
}

// Error (from global exception filter)
{ "success": false, "error": { "code": "PINCODE_NOT_SERVICEABLE", "message": "..." } }
```

All list endpoints must accept `?page=1&limit=20` query params. Default limit: 20. Max limit: 100 (reject above 100 with 400). Use `PaginationDto` as a base DTO that all list query DTOs extend.

---

## EXTERNAL INTEGRATIONS — ABSTRACT BEHIND INTERFACES

Implement each as an injectable NestJS service behind an interface so provider can be swapped via config:

| Integration | Interface | Notes |
|---|---|---|
| SMS | `ISmsService` | Provider: MSG91 / Fast2SMS / Twilio. Required for OTP (SL 7, 71, 87) and booking/delivery notifications (SL 101). |
| Object Storage | `IStorageService` | AWS S3 pattern: `generatePresignedUploadUrl(key)` + `getFileUrl(key)`. Used for employee docs, customer KYC, POD photos, invoice PDFs, EPOD. |
| OCR/AI | `IOcrService` | Google Cloud Vision / AWS Textract. For POD data extraction (`pod_extracted_data`). Mark as optional — Phase 1 TBC. |
| Maps/GPS | `IMapsService` | Google Maps Directions API. For driver route planning (`driver_routes`, `driver_route_stops`). |
| Call Masking | `ICallMaskingService` | Exotel / Knowlarity. No DB table — pure telephony passthrough. Phase 1 TBC. |

All credentials via environment variables — never hardcoded.

---

## ENVIRONMENT VARIABLES TO SCAFFOLD (`.env.example`)

```env
# App
NODE_ENV=development
PORT=3000
API_PREFIX=api/v1

# Database (primary + read replica — use same URL in dev)
DATABASE_URL=postgresql://gms_user:@localhost:5432/gms_db
DATABASE_READ_URL=postgresql://gms_user:@localhost:5432/gms_db

# JWT
JWT_SECRET=
JWT_EXPIRES_IN=8h

# Redis (BullMQ + idempotency cache)
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# AWS S3
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
AWS_S3_BUCKET=

# SMS
SMS_PROVIDER=msg91
SMS_API_KEY=
SMS_SENDER_ID=
SMS_DLT_ENTITY_ID=

# Google Maps
GOOGLE_MAPS_API_KEY=

# OCR (optional — Phase 3)
OCR_PROVIDER=gcp
GCP_PROJECT_ID=
GCP_KEYFILE_PATH=

# Throttler defaults (req/min)
THROTTLE_AUTHENTICATED=300
THROTTLE_API_KEY=100
THROTTLE_OTP_MAX=5
THROTTLE_PUBLIC=60
```

---

## ENUMERATIONS (TypeScript — mirror DB enums)

```typescript
// geography
enum PincodeCategory { metro, tier1, tier2, oda, ns, remote }

// organization
enum OrgType { hq, subsidiary, franchise }
enum OfficeType { zonal_office, regional_office, branch_office }
enum PartnerType { city_franchise, super_franchise, outstation_franchise }

// employee / auth
enum EmployeeDocType { aadhaar, pan, photo, resume, offer_letter, certificate, other }
enum DocLifecycle { active, expired, replaced }

// customer
enum CustomerType { individual, direct_customer, city_franchise, outstation_franchise, collection_center }
enum CustomerLifecycle { pending, approved, active, suspended, closed }
enum ApprovalStatus { pending, approved, rejected }

// operations
enum ConsignmentStatus { booked, dispatched, in_transit, out_for_delivery, delivered, rto, lost }
enum ManifestType { opmf, ipmf, drs }
enum ScanType { opmf, ipmf, piece_scan }
enum ScanResult { ok, not_in_manifest, duplicate }
enum PodType { physical, epod }
enum ComplaintStatus { open, in_progress, escalated, resolved, closed }

// auth / session
enum SessionStatus { active, force_expired, logged_out }
enum UserType { employee, customer }       // for password_reset_tokens
enum BlockScope { booking_only, all, login }
enum BlockStatus { active, lifted }

// billing
enum PaymentStatus { pending, partial, paid, overdue }
enum BillType { customer_invoice, partner_bill }
```

---

## PHASED BUILD ORDER

### Phase 1 — Working System (target: fully usable core)

**Module: `core`**
1. `app.module.ts` — global validation pipe, exception filter, throttler, session-activity interceptor
2. Prisma setup — `schema.prisma` with Phase 1 tables only, `prismaReadReplica` client wired
3. BullMQ + Redis module — `notification.queue`, `sms.worker` (even if just logs for now)
4. `AuthModule` — login, JWT, `SessionGuard`, `ScopeGuard`, OTP reset endpoints
5. `RolesModule` — RBAC tables, `RolesGuard`, permission seeding

**Module: `masters`**
6. `GeographyModule` — full CRUD, pincode serviceability check, TAT calculation endpoint
7. `OrganizationModule` — offices hierarchy CRUD, reporting chain lookup

**Module: `operations`**
8. `ConsignmentModule` — booking creation with: pincode validation, CNNO pop (`FOR UPDATE SKIP LOCKED`), scope filter, idempotency key
9. `TrackingModule` — status update endpoint (varchar `updated_by` — no FK)
10. `ManifestModule` — OPMF/DRS creation, item scan, colour-status query
11. Delivery update + POD capture endpoints

**Result:** Bookable, trackable, deliverable system. Enough for UAT.

---

### Phase 2 — Billing & Franchise

12. Rate card matching + versioned insert
13. Invoice generation + line items
14. Payment recording
15. Complaint creation + SLA snapshotting + `escalation.worker` repeatable job
16. Franchise partner + collection center onboarding
17. Customer approval workflow
18. Full SMS event wiring (all BullMQ events connected to real MSG91 calls)

---

### Phase 3 — Advanced Ops & Reporting

19. Book inventory (purchase orders → issue → pool refill)
20. EPOD, OTP delivery, RTO workflows
21. Driver routes + GPS tracking
22. Bulk import
23. Audit log partitioning migration
24. OCR/AI POD extraction (if confirmed in scope)
25. Call masking integration (if confirmed in scope)
26. Read replica switching (change `DATABASE_READ_URL` to actual replica)

---

## TASK FOR THE AGENT

Using the above specification, please:

1. **Scaffold the NestJS project** with the folder structure above (4 merged modules).
2. **Prisma schema** — define only the 29 Phase 1 tables as full models. Add stub `// Phase 2` comments for remaining tables.
3. **Wire BullMQ** — `NotificationModule` with `notification` queue, `sms.worker` that logs the job payload (real SMS call added in Phase 2).
4. **`CoreModule` (Auth + RBAC)** — implement fully:
   - Local strategy (employee code + password)
   - JWT strategy with `scope` payload (`scope_type`, `scope_id`)
   - `SessionGuard` (single-active-session enforcement)
   - `ScopeGuard` + `scope-filter.util.ts`
   - `RolesGuard`
   - `idempotency.pipe.ts` with Redis cache
   - OTP reset endpoints (employee + customer flows)
5. **DTOs** with `class-validator` for all Phase 1 modules.
6. **Global wiring** — exception filter, audit-log interceptor, session-activity interceptor, throttler config.
7. **`.env.example`** and `database.config.ts` (Prisma datasource + read replica client).
8. **Fully implement `GeographyModule`** as the first working demo module: entities, service, controller, DTOs, CRUD, pincode serviceability check, TAT calculation endpoint — with scope filtering applied.

Do not implement business logic beyond what is described in this document. Do not add features not listed here. Do not scaffold Phase 2 or Phase 3 modules — leave them as empty folder placeholders with a `README.md` stub only.

---

## IMPORTANT ARCHITECTURAL NOTES

1. **`tracking_statuses.updated_by` is a plain varchar (no FK)** — intentional. Allows third-party API writes without requiring a GMS user account. Do not add a FK constraint here.

2. **Versioned rate cards** — never UPDATE a rate card row. INSERT a new row with incremented `version`. Store `rate_card_id` on `consignment` at booking time.

3. **`sla_deadline` stored at creation time** — compute once when complaint is created. Do not recalculate on read. Config changes must not retroactively affect open complaints.

4. **Single-active-session** — enforce in service layer and guard. Every new login force-expires all prior sessions for the same `user_account_id`.

5. **Pre-signed S3 uploads** — backend generates pre-signed URL → returns to client → client uploads directly to S3 → client sends back the final key/URL → backend stores URL in the relevant `_url` column. Never proxy file bytes through the NestJS server.

6. **ODA pincode surcharge** — applied automatically in rate calculation if `pincodes.is_oda = true` for destination pincode. Separate `fuel_charges` table drives the fuel surcharge percentage (configurable, not hardcoded).

7. **Multi-piece consignment scanning (SL 67)** — `manifest_item_scans` uses `scan_type = 'piece_scan'`, `piece_number`, and `piece_barcode` for individual piece tracking within a multi-piece booking.

8. **Actual pincode/pcs at IPMF (SL 44)** — `manifest_item_scans.actual_pincode` and `actual_pcs` may differ from booking values. Flag mismatch and route using `actual_pincode`.

9. **Dashboard online status** — "online" = `last_active_at > now() - interval '5 minutes'` AND `status = 'active'`. Computed at query time, not stored.

10. **Entity blocking check order** — check `entity_block_configs` BEFORE allowing booking creation or login. Block scope = `login` is checked at JWT validation; `booking_only` is checked at consignment creation.

11. **CNNO pool concurrency** — never do a plain SELECT + UPDATE to pop a CNNO. Use `SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1` inside a transaction, or use a Redis `LPOP` on a pre-loaded CNNO list. A plain read-then-update under concurrent load WILL produce duplicate CNNO assignments.

12. **Idempotency keys on critical mutations** — the following endpoints must accept an `Idempotency-Key` header:
    - `POST /consignments` (booking creation)
    - `POST /manifests` (manifest creation)
    - `POST /payments` (payment recording)
    Redis key structure: `idempotency:{user_id}:{endpoint_path}:{idempotency_key_value}` (e.g. `idempotency:usr_123:/api/v1/consignments:abc-uuid-456`). TTL: 24 hours.
    On duplicate request (key found in Redis): return the **stored response body with HTTP 200** — do not re-execute the handler, do not return 409.
    On first request: execute handler → store `{ status, body }` in Redis → return response.
    If `Idempotency-Key` header is missing on these endpoints: reject with HTTP 422 `IDEMPOTENCY_KEY_REQUIRED`.
    Implement via `idempotency.pipe.ts` applied at controller method level via decorator.

13. **Audit log — plan for volume** — `audit_logs` will grow fast. Partition by `created_at` (monthly range partitions in PostgreSQL). Add an archival strategy: move rows older than 90 days to a cold-storage table or export to S3 parquet. Define this in the migration, not as a future task.

14. **Reporting / transactional DB split (future-proof)** — do NOT implement a reporting DB in Phase 1. But design all report queries to work against a read replica from day 1: use a separate Prisma client instance (`prismaReadReplica`) pointing to `DATABASE_READ_URL`. This way switching to a real replica is a one-line config change. Add `DATABASE_READ_URL` to `.env.example` now (can equal `DATABASE_URL` in dev).

15. **Prisma migration discipline** — `prisma migrate dev` in development only. `prisma migrate deploy` in CI/CD. Never use `db push` in any shared environment. All schema changes must go through a migration file with a descriptive name.

---

## REFERENCE FILES IN THIS WORKSPACE

| File | Contains |
|---|---|
| `developer_docs/additionalfeatures_db_diagram_9april26.md` | Full dbdiagram.io schema (89 tables, all enums, all FKs) |
| `prepareddocs/additionalfeatures/additionalfeatures_solution_details.md` | Per-feature explanation with DB table mapping and examples |
| `prepareddocs/additionalfeatures/gms_db_design_reference.md` | Table-by-table design decisions and examples |
| `prepareddocs/additionalfeatures/gms_db_flowwise_reference.md` | 22 business flows with table sequences |
| `prepareddocs/additionalfeatures/tableslist.md` | Master list of all 89 tables |
| `prepareddocs/additionalfeatures/client_credentials_required.md` | External service credentials list |
| `prepareddocs/revamped/revamped_solution_details.md` | Revamp design decisions (rate card versioning, SLA storage, RBAC, etc.) |

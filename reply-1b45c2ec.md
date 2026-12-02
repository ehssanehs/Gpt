# M1.10.1-B3 — Services, Sessions & Photos Discovery Audit

**Status: READ-ONLY audit. No files were created, modified, staged, committed, or pushed. No branch was switched.**

Labels used below: `[Verified]` from source/tests, `[Conclusion]` from the code path, `[Unknown]` needs product or runtime confirmation.

---

## 1. Git preflight and baseline

`[Verified]`

```text
git fetch origin --prune                         exit 0
current branch                                  feat/m1.10.1-b2-customer-management
current HEAD                                    183344a83ede71ca361b6c966d4b93d4ad38e701
origin/main                                     cdb68d4559ce7baa0ba291282f6aaa813d681ca7
expected commit                                 cdb68d4559ce7baa0ba291282f6aaa813d681ca7
expected ancestor of origin/main                YES (merge-base exit 0)
git diff HEAD origin/main                       empty
staged changes                                  0
working tree                                    only the two harness JSON files, unstaged
```

PR #17:

```text
PR           #17
state        MERGED
mergeCommit  cdb68d4559ce7baa0ba291282f6aaa813d681ca7
mergedAt     2026-12-02T18:19:07Z
base         main
head         feat/m1.10.1-b2-customer-management
```

The local checkout is the B2 feature branch, but its tree is identical to `origin/main`. The two pre-existing harness modifications remain:

```text
M tests/architecture/postgresql-privileges/results-audit-correlation.json
M tests/architecture/postgresql-privileges/results-enforce-correlation.json
```

They were not reset, restored, stashed, renamed, deleted, staged, or committed.

---

## 2. Services API contracts

### 2.1 List services

`GET /api/v1/services`

`[Verified]`

- Permission: `service:read`
- Controller: `apps/api/src/tenant/business/services.controller.ts:27-50`
- Service: `apps/api/src/tenant/business/services.service.ts:120-179`

Query parameters:

```text
q                       string, max 120, name-only ILIKE search
filter[categoryId]      UUID, optional
filter[isActive]        "true" | "false", optional
sort                    name | -name | price | -price |
                        durationMin | -durationMin |
                        createdAt | -createdAt
page                    default 1
pageSize                default 20, max 100
```

Defaults and behavior:

- Default sort: `name`
- No default `isActive` filter. Active and inactive live services are both returned unless filtered.
- Soft-deleted services are always excluded.
- Search is backend-side and matches the service name only.
- Invalid `sort`, `filter[categoryId]`, `filter[isActive]`, or overlong `q` returns `400 VALIDATION_FAILED` with `meta.fields`.

Response:

```json
{
  "data": [
    {
      "id": "...",
      "categoryId": null,
      "name": "...",
      "description": null,
      "imageKey": null,
      "durationMin": 60,
      "bufferBeforeMin": 0,
      "bufferAfterMin": 0,
      "price": "1500000",
      "taxRate": "0",
      "isActive": true,
      "createdAt": "...",
      "updatedAt": "..."
    }
  ],
  "meta": { "page": 1, "pageSize": 20, "total": 12, "totalPages": 1 }
}
```

Header: `X-Tenant-Id`.

`[Verified]` `price` and `taxRate` are serialized as strings (`services.service.ts:670-686`), although the request uses numbers. The frontend must parse them.

Empty-list pagination detail: `totalPages` is `0`, not `1` (`services.service.ts:176`).

### 2.2 Get service

`GET /api/v1/services/:id`

- Permission: `service:read`
- `200 { data: ServiceView }`
- `ETag: "<updatedAt epoch ms>"` (`services.service.ts:698-700`)
- `404 SERVICE_NOT_FOUND` for unknown UUID or soft-deleted service (`services.service.ts:715-720`)

### 2.3 Create service

`POST /api/v1/services`

- Permission: `service:write`
- `201 { data: ServiceView }`
- `ETag` returned
- Controller: `services.controller.ts:52-69`
- Validation: `services.service.ts:540-604`

Writable fields and rules:

```text
name              required, 1..120 after trim
description       optional, max 2000, nullable
categoryId        UUID or null; live category required
durationMin       required, integer 1..1440
bufferBeforeMin   optional integer 0..1440, default 0
bufferAfterMin    optional integer 0..1440, default 0
price             required, integer 0..1,000,000,000,000
taxRate           optional number 0..100, default 0
isActive          optional boolean, default true
```

Unknown fields and out-of-range values return `400 VALIDATION_FAILED`.

`[Verified]` `price` is integer-only, not decimal. Money is `numeric(14,0)` IRR (`docs/architecture/database-design.md:25`, `schema.prisma:556`).

### 2.4 Update service

`PATCH /api/v1/services/:id`

- Permission: `service:write`
- Same writable fields as create, no required field on update, but at least one field must be supplied.
- `If-Match` is optional. If supplied and stale: `412 PRECONDITION_FAILED` (`services.service.ts:218-252, 741-748`).
- `ETag` returned.
- `404 SERVICE_NOT_FOUND` for missing/deleted service.
- A referenced category must be live; otherwise `404 SERVICE_CATEGORY_NOT_FOUND`.

### 2.5 Delete service

`DELETE /api/v1/services/:id`

- Permission: `service:write`
- `200 { data: { id, deletedAt } }`
- Soft delete: sets `deletedAt`, `isActive = false`, and updates `updatedAt` (`services.service.ts:254-279`).
- No restore endpoint.
- `404 SERVICE_NOT_FOUND` if already deleted.
- There is no `service:delete` permission. The operation intentionally uses `service:write`.

### 2.6 Service categories

`[Verified]` Categories exist, but are separate from services.

```text
GET    /api/v1/service-categories       service:read
POST   /api/v1/service-categories       service:write     201
PATCH  /api/v1/service-categories/:id   service:write
DELETE /api/v1/service-categories/:id   service:write     200
```

Details:

- `GET` returns bare `{ data: [...] }`; no pagination (`services.service.ts:442-451`).
- Category view: `id`, `name`, `sortOrder`, `createdAt`, `updatedAt` (`services.service.ts:688-695`).
- `name`: 1..120; `sortOrder`: integer 0..10000 (`services.service.ts:606-631`).
- No category ETag, no `If-Match`, no category detail endpoint.
- Deleting a category detaches live services by setting `category_id = NULL`, then soft-deletes the category (`services.service.ts:504-536`).
- `isActive` exists on the Prisma model but is not exposed in the category view and is not writable through the category API.
- Recommended B3 use: category list for the service form's select. Category CRUD is ready but is extra scope.

### 2.7 Service image

`POST /api/v1/services/:id/image`

- Permission: `service:write`
- Body: `{ imageKey }`
- `imageKey` must belong to this tenant and start with `tenants/<tid>/services/`.
- Server reads the object, validates JPEG/PNG/WebP magic bytes, re-encodes to JPEG with EXIF stripping, stores a new canonical key, and returns the service with `ETag`.
- `404 SERVICE_IMAGE_NOT_FOUND` if the object does not exist.
- `400 VALIDATION_FAILED` for wrong key namespace, non-image bytes, or failed processing.
- Implementation: `services.service.ts:375-438`.

**Critical gap:** there is no service-image presign endpoint and no service-image read/URL endpoint. The only way to populate `imageKey` is for a client to already know an object key in the tenant's service namespace. The current service view also exposes `imageKey` directly (`services.service.ts:676`). A browser cannot upload a service image or display one with the existing service API.

`[Conclusion]` Service images are outside a safe B3 scope unless backend endpoints are added.

### 2.8 Employee-service assignments

Available but not required for the core B3 screens:

```text
GET /api/v1/services/:id/employees        service:read
PUT /api/v1/services/:id/employees        service:write
```

- `PUT` replaces the entire set with `{ employeeIds: UUID[] }`; max 200; duplicates and unknown/deleted employees rejected (`services.service.ts:283-365`).
- `GET` returns `{ data: [{ employeeId, priceOverride, durationOverrideMin }] }`; no employee names, no pagination.
- These assignments are not used to filter the service list.
- Service list has no employee-specific visibility rule. `service:read` is granted to employees, so employees see all live services. `service:write` is denied to employees and also denied to managers in the default matrix; only owners have it.

### 2.9 Services summary

- Searchable: name only.
- Filterable: category and active/inactive.
- Sortable: name, price, duration, creation date.
- Paginated server-side.
- No service status beyond `isActive`.
- No service image upload/display path.
- No employee-scoped service visibility.
- No category name embedded in service responses; fetch the category list once and map `categoryId`.

---

## 3. Sessions API contracts

### 3.1 List sessions

`GET /api/v1/sessions`

`[Verified]`

- Permission: `session:read`
- Controller: `apps/api/src/tenant/business/sessions.controller.ts:26-46`
- Service: `apps/api/src/tenant/business/sessions.service.ts:112-183`

Query parameters:

```text
filter[status]       scheduled | in_progress | completed | canceled | no_show
filter[customerId]   UUID; customer must exist and be live
sort                 startedAt | -startedAt | createdAt | -createdAt
page                 default 1
pageSize             default 20, max 100
```

Defaults:

- Default sort: `-startedAt`.
- No default status filter: all statuses are returned.
- There is **no text search** (`q` is not accepted), no date range, no service filter, and no `filter[employeeId]`.
- For `role === "employee"`, the service automatically adds `employee_id = resolved employee`; an employee with no live employees row gets `1 = 0`, i.e. an empty result, not an error (`sessions.service.ts:160-168`).
- A `filter[customerId]` lookup validates that the customer is live, but does not by itself restrict employees to their linked customers; the employee own-session filter then applies.

Response:

```json
{
  "data": [
    {
      "id": "...",
      "customerId": "...",
      "employeeId": null,
      "status": "completed",
      "startedAt": "2026-12-01T10:00:00.000Z",
      "endedAt": "2026-12-01T11:00:00.000Z",
      "durationMin": 60,
      "nextVisitAt": null,
      "notes": "...",
      "paymentStatus": "unpaid",
      "totals": {
        "subtotal": "0",
        "discount": "0",
        "tax": "0",
        "total": "0"
      },
      "createdAt": "...",
      "updatedAt": "..."
    }
  ],
  "meta": { "page": 1, "pageSize": 20, "total": 3, "totalPages": 1 }
}
```

Important omissions in the view:

- No `customerName`
- No `employeeName`
- No `appointmentId`
- No service lines
- No `branchId`
- No customer or service details

`[Conclusion]` A polished session list needs either customer lookups per row or a small backend projection addition. `SessionView` is defined at `sessions.service.ts:606-622`.

Pagination detail: `totalPages` is `Math.max(1, ceil(...))` (`sessions.service.ts:180`), unlike services where an empty result has `totalPages: 0`.

### 3.2 Get session

`GET /api/v1/sessions/:id`

- Permission: `session:read`
- `200 { data: SessionView }`
- `ETag` returned
- `404 SESSION_NOT_FOUND` for missing, deleted, or out-of-employee-scope rows (`sessions.service.ts:95-105, 510-515`; scope check `452-463`)
- The `X-Tenant-Id` and `ETag` headers are set by the controller.

### 3.3 Create session

`POST /api/v1/sessions`

- Permission: `session:write`
- `201 { data: SessionView }`
- `ETag` returned
- Controller: `sessions.controller.ts:48-63`
- Service: `sessions.service.ts:188-279`

Allowed input:

```text
customerId     required UUID
employeeId     optional UUID; employees may only set themselves
startedAt      required ISO-8601 timestamp with seconds
nextVisitAt    optional ISO-8601 timestamp
notes          optional string, max 5000
status         optional; only "scheduled" or "in_progress"
```

Defaults and constraints:

- `status` defaults to `in_progress`.
- `completed` is **not creatable**.
- `endedAt`, `durationMin`, `subtotal`, `discount`, `tax`, `total`, `paymentStatus`, `appointmentId`, and `branchId` are not accepted.
- An employee user without `employeeId` is assigned themselves; an employee with no linked employees row gets `employeeId = null`.
- `customerId` must be a live customer; `employeeId`, if supplied, must be a live employee.
- `customerId` is **not checked against the employee's linked-customer set**. An employee with `session:write` can create a session for any live customer UUID they know (`sessions.service.ts:257-258`).

There is no `Idempotency-Key` handling in this endpoint.

### 3.4 Update session

`PATCH /api/v1/sessions/:id`

- Permission: `session:write`
- Allowed fields: `notes`, `nextVisitAt`, `employeeId`, `startedAt`
- `If-Match` is optional; `*` is accepted; stale value returns `412 PRECONDITION_FAILED`.
- `200 { data: SessionView }` and `ETag`.
- Unknown fields, including `status`, services, totals, and `appointmentId`, return `400 VALIDATION_FAILED`.
- An empty/no-op patch returns the current session.
- `status` cannot be changed through PATCH. Only complete/cancel transitions change status.
- **There is no status guard in update.** A `completed` or `canceled` session can still have `notes`, `startedAt`, or `employeeId` updated (`sessions.service.ts:283-371`). The UI must lock completed sessions; the backend does not.
- Employee scope is enforced before mutation; employees may only assign sessions to themselves.

### 3.5 Complete session

`POST /api/v1/sessions/:id/complete`

- Permission: `session:write`
- Only `in_progress` may complete; otherwise `409 SESSION_INVALID_TRANSITION`.
- Sets `endedAt = now()`, computes `durationMin` by rounding the elapsed minutes, and keeps totals untouched (`sessions.service.ts:375-408`).
- **Response anomaly:** returns the bare session object, not `{ data: session }`, and does not set `X-Tenant-Id` or `ETag` (`sessions.controller.ts:97-106`).
- `404` for missing/deleted/out-of-scope session.

### 3.6 Cancel session

`POST /api/v1/sessions/:id/cancel`

- Permission: `session:write`
- Allowed from `scheduled` and `in_progress`; otherwise `409 SESSION_INVALID_TRANSITION`.
- Sets `status = canceled`; does not delete the row.
- **Same response anomaly:** bare session object, no ETag.
- `404` for missing/deleted/out-of-scope session.

### 3.7 Missing session capabilities

`[Verified]` There is no DELETE endpoint for sessions. There is no `no_show` transition endpoint, even though `no_show` exists in the enum. There is no endpoint for session service lines, product lines, discounts, totals editing, or appointment linking.

### 3.8 Are sessions sufficient for customer service history?

`[Conclusion]`

- For a **visit log**: yes. You can show date, status, duration, notes, next visit, payment status, and employee/customer IDs.
- For a **service history**: no. There is no API that returns what services were performed, their prices, quantities, discounts, or line totals.
- Totals are present in the response but default to zero and have no write path through the sessions API.
- Customer visit statistics are not updated by session creation or completion. `customers.totalVisits`, `firstVisitAt`, and `lastVisitAt` are read at `customers.service.ts:803-805`; no writer exists outside seed/test code. Payments update `total_spent` (`payments.service.ts:554`), but not visit counts.
- Appointments are not interchangeable with sessions. Appointment service lines are snapshots written at appointment creation (`appointments.service.ts:848-900`); completing an appointment does not create a `customer_session`. `CustomerSession.appointmentId` exists, but the sessions API never writes or exposes it.

---

## 4. Photo / attachment API contracts

### 4.1 Presign upload

`POST /api/v1/photos/presign`

`[Verified]`

- Permission: `photo:write`
- Controller: `apps/api/src/tenant/business/photos.controller.ts:24-35`
- Service: `apps/api/src/tenant/business/photos.service.ts:109-178`

Body:

```text
customerId      required UUID
sessionId       optional UUID
kind            optional: before | after | process | other; default other
contentType     required: image/jpeg | image/png | image/webp
sizeBytes       required positive integer, <= 15,728,640
```

Behavior:

- Customer must exist and be live.
- Employees must have the customer in their linked-customer set.
- If `sessionId` is supplied, it must be live and, for employees, belong to the acting employee.
- There is **no check that the supplied session belongs to the supplied customer** (`photos.service.ts:151-154`).
- Storage quota is checked against live photo rows; over quota returns `402 STORAGE_QUOTA_EXCEEDED`.
- Key is server-generated under `tenants/<tid>/customers/<cid>[/sessions/<sid>]/<kind>-<uuid>.<ext>` (`media-keys.ts:30-36`).
- Returns `200`:

```json
{
  "data": {
    "uploadUrl": "presigned PUT URL",
    "key": "tenants/...",
    "expiresIn": 300,
    "maxSizeBytes": 15728640
  }
}
```

- The browser uploads directly to S3-compatible storage with an HTTP PUT. No storage credentials enter the browser.
- The presigned PUT expires in 300 seconds (`packages/config/src/storage.ts:43`).
- The API returns the internal object `key` to the browser. This is required by the current confirm endpoint, but it conflicts with the mission's "do not expose internal object keys" constraint.

Errors:

```text
400 VALIDATION_FAILED
402 STORAGE_QUOTA_EXCEEDED
404 CUSTOMER_NOT_FOUND / SESSION_NOT_FOUND
413 FILE_TOO_LARGE
415 UNSUPPORTED_MEDIA_TYPE
```

### 4.2 Confirm upload

`POST /api/v1/photos/confirm`

- Permission: `photo:write`
- `201 { data: { photo: { id, scanStatus, s3Key } } }`
- Body: `{ key, sizeBytes, contentType? }`
- `400` for invalid key/size/contentType; `409 UPLOAD_NOT_COMPLETED` when the object does not exist; `413` when stored size exceeds the limit; `415` on content-type mismatch.
- The server performs `HeadObject`, requires exact size equality and allowed content type (`photos.service.ts:197-220`).
- It parses customer/session IDs from the key path and inserts a `photos` row with `scanStatus = pending` (`photos.service.ts:222-250`).
- **The row does not set `kind`.** Prisma defaults it to `other` (`schema.prisma:369`), so the `kind` chosen at presign is lost in the persisted row.
- **Confirm does not re-check customer visibility or employee session scope.** It only validates the tenant key prefix and object metadata. A known key could be confirmed without the same scope checks used by presign.
- `s3Key` is returned to the browser. It is an internal object key.
- The database has a unique index on `s3_key` (`schema.prisma:370`; migration line 599). A repeated confirm of the same key has no idempotent handling; the unique violation is not mapped to a stable success response.

### 4.3 List photos

`GET /api/v1/photos`

- Permission: `photo:read`
- Query names are **not** `filter[...]`:

```text
customerId     optional UUID
sessionId      optional UUID
cursor         optional UUID
limit          default 20, max 100
```

- Only `deleted_at IS NULL AND scan_status = 'clean'` rows are returned (`photos.service.ts:268-269`).
- Employee scope: photos uploaded by the employee OR photos of the employee's own sessions (`photos.service.ts:280-290`).
- Response: `{ data: [...], meta: { nextCursor } }`.
- View fields: `id`, `customerId`, `sessionId`, `kind`, `scanStatus`, `caption`, `width`, `height`, `sizeBytes`, `mimeType`, `createdAt` (`photos.service.ts:553-567`).
- No thumbnail URL, no signed URL, no `s3Key`, no `thumbKey` in the list response.
- To display each image, the client must call `GET /photos/:id/url` individually. This is an N+1 signed-URL pattern and there is no thumbnail endpoint even though thumbnails are generated.

### 4.4 Signed read URL

`GET /api/v1/photos/:id/url`

- Permission: `photo:read`
- Only `scan_status = 'clean'` rows are served.
- Returns `{ data: { url, expiresIn } }`; expiry is 300 seconds.
- Pending photos return `404 PHOTO_NOT_READY`; failed photos also do not get a URL.
- Employee visibility is checked through uploaded_by or own-session ownership.

### 4.5 Caption update

`PATCH /api/v1/photos/:id`

- Permission: `photo:write`
- Only `caption` is writable; max 500 characters.
- Returns `{ data: PhotoView }`.
- No ETag or `If-Match`.
- Employee must see the photo through the normal scope predicate.

### 4.6 Delete photo

`DELETE /api/v1/photos/:id`

- Permission: `photo:delete`
- `204` with empty body.
- Soft delete: sets `deletedAt`; the stored object is not deleted immediately (`photos.service.ts:364-383`).
- No restore endpoint. The object can later be removed by the orphan reconciler after 24 hours if it is no longer referenced (`photo-orphan-reconciler.ts:12,65-90`).
- Deletion is effectively irreversible through the API.
- `photo:delete` is denied to employees and managers by the default matrix; owner has it.

### 4.7 Processing, validation, and cleanup

`[Verified]`

- Processor tick: every 10 seconds (`photo-post-processor.ts:16`).
- Pending horizon: rows younger than 10 seconds are not picked up, so a just-confirmed photo will not be cleaned immediately (`photo-post-processor.ts:17,114-118`).
- Processing: object GET, magic-byte sniff, `sharp` rotate and re-encode, EXIF stripped, 256-pixel thumbnail generated, row set to `clean` with width/height/thumb key (`photo-post-processor.ts:157-183`).
- Wrong magic bytes: row set to `failed`.
- Processing errors: row stays `pending` for retry.
- Pending older than 30 minutes: row set to `failed` (`photo-post-processor.ts:134-140`).
- There is no API endpoint that exposes pending/failed status to the client. The confirm response is the only immediate status. The list only shows clean photos.
- If some files in a multi-file upload fail, the client gets per-file presign/confirm failures but no central batch status.
- Orphan reconciler deletes unreferenced objects older than 24 hours; it never touches another tenant prefix.
- Deleted photo rows free quota because quota sums live rows only.

### 4.8 Photo enum mismatch

`[Verified]`

- Photos service accepts `before`, `after`, `process`, `other` (`photos.service.ts:49-51`).
- Prisma `PhotoKind` has `before`, `after`, `detail`, `reference`, `other`; there is no `process` (`schema.prisma:84-90`).
- Because confirm does not set `kind`, every confirmed row becomes `other`.
- Therefore:
  - A client cannot persist before/after labels.
  - A client cannot use `detail` or `reference` despite the DB accepting them.
  - `process` is accepted at presign but has no matching enum value.

### 4.9 Can the frontend upload and display photos with existing APIs?

`[Conclusion]`

- **Upload:** yes, with direct presigned PUT. No API proxy and no storage credentials in the browser.
- **Display:** yes, clean photos only, via one signed URL request per photo.
- **Metadata:** partial. Caption, dimensions, MIME, size, created time work; kind does not persist; pending/failed are not queryable.
- **Strict internal-key requirement:** no. The current API returns `key` and `s3Key`. A backend contract change is needed if internal object keys must never reach browser code.

---

## 5. Data model and relationships

`[Verified]` Prisma models:

```text
Customer            schema.prisma:204-243
CustomerSession     schema.prisma:291-327
SessionService      schema.prisma:329-347
SessionProduct      schema.prisma:349-363
Photo               schema.prisma:365-391
ServiceCategory     schema.prisma:533-545
Service             schema.prisma:547-570
Appointment         schema.prisma:585-615
AppointmentService  schema.prisma:720-742
EmployeeService     schema.prisma:745-759
Employee            schema.prisma:171-202
```

Relationships:

- Customer 1:N CustomerSession. `CustomerSession.customer` uses `onDelete: Restrict` (`schema.prisma:313`).
- CustomerSession 1:N SessionService; `session_id` cascades on delete (`schema.prisma:341`).
- CustomerSession 1:N SessionProduct; cascade.
- CustomerSession 1:N Photo; `photos.session_id` cascades (`schema.prisma:384`).
- CustomerSession 1:N Payment.
- CustomerSession N:1 Appointment, optional; `appointment_id` uses `onDelete: SetNull` (`schema.prisma:314`).
- CustomerSession N:1 Employee, optional; `onDelete: SetNull`.
- SessionService N:1 Service, optional; deleting a service sets `service_id = NULL` but preserves snapshot `service_name`, `unit_price`, and `line_total` (`schema.prisma:332-337,342`).
- Customer 1:N Photo; `photos.customer_id` cascades (`schema.prisma:383`).
- Photo N:1 Employee uploader; `onDelete: SetNull`.
- Appointment 1:N AppointmentService; service lines carry snapshots `service_name`, `duration_min`, buffers, `price`, `tax_rate`, `sort_order` (`schema.prisma:720-731`).
- Service N:1 ServiceCategory; category deletion sets `category_id = NULL`.
- Service 1:N EmployeeService; employee assignment is a composite key (`schema.prisma:745-758`).

Soft delete and constraints:

- `CustomerSession.deletedAt` exists, but no session DELETE endpoint exists.
- `Service.deletedAt` soft delete; no restore.
- `Photo.deletedAt` soft delete; no restore.
- `CustomerSession` constraints:
  - `ended_at IS NULL OR ended_at >= started_at` (`migration.sql:881-883`)
  - `total = subtotal - discount + tax` (`migration.sql:885-887`)
- `SessionService.quantity > 0` (`migration.sql:878-879`)
- `Photo` context requires customer or session (`migration.sql:915-918`) and `size_bytes > 0` (`migration.sql:920-921`).
- `Photo.s3_key` is unique (`schema.prisma:370`; `migration.sql:599`).

Money and time:

- Money is `numeric(14,0)` in IRR (`database-design.md:25`; `schema.prisma:556,301-304`).
- No currency field exists on `Service` or `CustomerSession`.
- Business settings has `currency` default `IRR` and `timezone` default `Asia/Tehran` (`schema.prisma` BusinessSetting, lines around 130; `business-settings.service.ts:47,97-100`).
- All timestamps are `timestamptz(3)`; the API returns ISO strings. Session creation accepts ISO timestamps with seconds and no offset requirement (`sessions.service.ts:441-450`). The browser will normally convert to local time.
- `GET /api/v1/tenant/settings` exists but requires `settings:read`, which employees do not have. An employee-facing price display cannot rely on the tenant currency endpoint.

Historical snapshots:

- Appointment service lines are written once at appointment creation and are authoritative for the appointment. Editing a service later does not rewrite them (`appointments.service.ts:848-900`).
- Session service lines are designed as snapshots (`schema.prisma:329-347`), but nothing writes or reads them through the API. The design intent is clear; implementation is missing.
- Current session views show no service names or prices. There is therefore no current UI risk of live-service joins altering history, but also no service history to show.

Can service price/name changes alter historical session display?

- `[Conclusion]` For appointments: no, because lines are snapshotted.
- For sessions: the table is designed to protect history, but no session-line API exists, so there is no historical display yet. Any future implementation must use `session_services` snapshots, not join live `services`.

---

## 6. Permissions and tenant-isolation findings

Canonical vocabulary: `packages/shared/src/permissions.ts:25-57`.

Relevant permissions:

```text
customer:read
session:read
session:write
service:read
service:write
photo:read
photo:write
photo:delete
employee:read
settings:read
```

Default role matrix, employee block (`permissions.ts:153-185`):

```text
customer:read    own
session:read     own
session:write    own
service:read     granted
service:write    denied
photo:read       own
photo:write      own
photo:delete     denied
employee:read    granted
settings:read    denied
```

Manager and owner:

- `service:write`: owner granted, manager denied, employee denied.
- `photo:delete`: owner granted, manager denied, employee denied.
- `session:write`: owner and manager granted, employee own.
- `photo:write`: owner and manager granted, employee own.

Route authorization is deny-by-default and permission-based: `apps/api/src/auth/authorization.guard.ts`; route contract is enumerated in `apps/api/src/auth/route-authorization.matrix.spec.ts:42-128`.

Tenant isolation:

- `[Verified]` Tenant identity comes exclusively from the verified principal: `apps/api/src/auth/tenant-context.decorator.ts:27-55`.
- No endpoint accepts a tenant ID from query, body, header, URL, local storage, or form input. `X-Tenant-Id` is a response echo, not an input.
- All business services execute through the tenant schema gate; services/sessions/photos use `withGatedClient` or `withGatedTransaction`.
- Photo keys are server-generated under the acting tenant prefix and revalidated with `keyBelongsToTenant` (`media-keys.ts:67`).

Employee-scope gaps and limitations:

1. **Session creation accepts any live customer.**
   `createSession` checks only that the customer is live (`sessions.service.ts:257-258`). It does not call `linkedCustomerIds`. An employee with `session:write` can create a session for any customer UUID they know, which then links that customer to them. This is a real scope gap.

2. **Photo confirm skips presign scope checks.**
   `confirmPhoto` validates the tenant key prefix and object metadata, but does not call `requireVisibleCustomer` or `requireOwnSession` (`photos.service.ts:181-250`). A known key can be confirmed outside the employee's customer/session scope.

3. **Presign does not verify session-customer consistency.**
   It validates `customerId` and `sessionId` independently (`photos.service.ts:151-154`). A caller with both IDs can create a photo row whose `customer_id` and `session_id` belong to different customers. The DB has no composite constraint for this.

4. **Employee customer linkage is session-only.**
   `linkedCustomerIds` selects distinct customers from live `customer_sessions` (`employee-scope.ts:35-41`). The comment mentions appointments, but the implementation does not include appointment-linked customers. An employee with only an appointment and no session cannot presign a photo for that customer.

5. **Employee update fast guard can reject a valid self-assignment.**
   `updateSession` compares `input.employeeId` to `ctx.employeeId` before the resolved live-employee check (`sessions.service.ts:314-321`). If the principal has no `employeeId` claim but has a live employees row, explicitly sending the resolved self ID can produce a 403. Creating without `employeeId` is the safe path.

6. **Completed/canceled sessions remain PATCHable.**
   `updateSession` has no status guard (`sessions.service.ts:283-371`). UI must treat completed sessions as read-only; the backend does not.

7. **UI permission filtering is not authorization.**
   `hasPermission` and navigation filtering (`apps/web/lib/ui.ts:6`, `components/layout/navigation.ts:37-41`) only hide controls. Backend guards and service scope remain authoritative.

No endpoint was found that accepts a tenant ID from browser-controlled data. The two scope gaps above are employee data-scope gaps, not tenant-isolation bypasses.

---

## 7. Existing frontend reusable components

### Auth and transport

- `[Verified]` One shared `ApiClient` instance: `apps/web/lib/auth-client.ts:9-10`.
- `AuthClient` is constructed on that same instance, so customer/service/session/photo calls consume the same in-memory access token.
- `ApiClient` already supports:
  - `get/post/put/patch/delete`
  - `AbortSignal`
  - `onResponse` for ETag capture
  - 204 responses
  - normalized problem details via `lib/api/errors.ts`
- `ApiClient` implementation: `apps/web/lib/api/client.ts:53-176`.
- Customer API wrapper: `apps/web/lib/api/customers.ts:131-176`; instance: `apps/web/lib/customers-api.ts:1-5`.

B3 must create another `create...Api(apiClient)` factory, not another HTTP client.

### Existing UI primitives

Reusable as-is:

```text
apps/web/components/ui/button.tsx
apps/web/components/ui/card.tsx
apps/web/components/ui/badge.tsx
apps/web/components/ui/page-header.tsx
apps/web/components/ui/pagination.tsx
apps/web/components/ui/confirm-dialog.tsx
apps/web/components/ui/form-controls.tsx
apps/web/components/ui/text-field.tsx
apps/web/components/ui/skeleton.tsx
apps/web/components/ui/states.tsx
```

Existing layout/auth:

```text
components/auth/auth-provider.tsx
components/auth/auth-gate.tsx
components/auth/auth-splash.tsx
components/layout/app-shell.tsx
components/layout/navigation.ts
app/(app)/layout.tsx
```

Existing customer patterns to copy:

- `components/customers/customer-list.tsx`: 300ms search debounce and abortable request (`:55-86`).
- `components/customers/customer-form.tsx`: submit lock, field errors, server error mapping.
- `components/customers/customer-profile.tsx`: detail loading/error/empty/delete states.
- `components/customers/customer-toolbar.tsx`: filter layout.
- `components/customers/customer-table.tsx` and `customer-card.tsx`: desktop table/mobile cards.

Formatting helpers:

```text
apps/web/lib/customer-format.ts:56-75
formatNumber, formatDate, formatDateTime, formatLastVisit
```

There is no currency, duration, session-status, or service-status helper. B3 should add small helpers, not a new formatting library.

### Navigation and permissions

- `/services` and `/sessions` already exist in navigation with `service:read` and `session:read` (`navigation.ts:29-30`).
- The current routes are placeholders (`app/(app)/services/page.tsx`, `app/(app)/sessions/page.tsx`).
- B3 should replace those placeholders and preserve the existing visual identity: Vazirmatn, RTL, warm cream/plum/rose/gold, Lucide icons, reduced-motion support, mobile-first cards.

### Tests and fixtures

Existing frontend tests are B1/B2 only:

```text
apps/web/lib/api/client.test.ts
apps/web/lib/api/customers.test.ts
apps/web/lib/customer-format.test.ts
apps/web/lib/auth-client.test.ts
apps/web/components/customers/*.test.tsx
apps/web/components/layout/app-shell.test.tsx
apps/web/app/login/login-page.test.tsx
```

Fixtures: `apps/web/test/fixtures/customers.ts`; setup/helpers: `apps/web/test/setup.ts`, `test/helpers.ts`.

There are no service, session, or photo frontend clients/tests yet.

---

## 8. Screen-by-screen readiness matrix

### Services list: **READY**

- Server search, category and active filters, 8 sorts, pagination.
- Desktop table + mobile cards can reuse B2 patterns.
- Category names require one category-list request.
- Service images cannot be displayed.

### Create service: **READY**

- All non-image fields support full create flow.
- Needs numeric validation for integer price, integer duration, buffers, tax.
- Category select uses the category list endpoint.
- No image upload.

### Edit service: **READY**

- ETag/If-Match supported.
- Same form as create.
- No image upload.
- Price/duration changes do not rewrite appointment history.

### Service detail: **READY**

- All exposed fields available.
- No category name or image URL embedded; resolve via category list, omit image.
- Employee assignments available separately but are extra scope.

### Customer session history: **PARTIAL**

- `GET /sessions?filter[customerId]` exists and is server-side.
- Can show a visit timeline: date, status, duration, notes, next visit, payment status.
- No service names, prices, discounts, or line totals.
- Customer `totalVisits` and `lastVisitAt` are stale because no session writer updates them.
- Employee scope returns only the employee's own sessions.

### Session list: **PARTIAL**

- List, status/customer filters, sort, pagination work.
- No text search, date range, service filter, or employee filter.
- Customer and employee names are absent from the response. A polished global list needs a backend projection or N+1 lookups.
- Read-only is safe. Write actions are not included in the minimal scope.

### Session detail: **PARTIAL**

- Core metadata, notes, status, timing, totals envelope available.
- No service line items, customer name, employee name, appointment link, or photo summary.
- Totals are zero unless rows were seeded or written outside the sessions API.
- Photos require separate `/photos?sessionId=...` and `/photos/:id/url` calls.

### Create/edit completed session: **BLOCKED**

Blocked by API, not by frontend effort:

- `completed` is not an allowed create status.
- No `endedAt`, `durationMin`, service array, prices, discounts, or totals input.
- No service-line endpoint.
- No session DELETE.
- Customer statistics are not updated.

A "start a shell session and complete it now" flow is technically possible, but it records no services and no money. It is not a completed service record.

### Session photo upload and gallery: **PARTIAL**

- Upload works through presign + direct PUT + confirm.
- Gallery works for clean photos through list + per-photo signed URL.
- `kind` is lost on confirm; before/after grouping is impossible.
- Pending/failed photos are not queryable; at least 10 seconds of processing.
- No thumbnail URL; full-resolution signed URLs only.
- Internal object keys are returned to the browser.
- Confirm lacks the presign scope checks.

### Service image upload/display: **BLOCKED**

- No presign endpoint.
- No read/signed URL endpoint.
- Only `imageKey` is exposed, and it cannot be rendered without storage access.

---

## 9. Recommended B3 scope

### Recommended B3-A: deliverable with existing APIs

Include:

1. **Services list**
   - Backend search `q`, category filter, active filter, sort, pagination.
   - Reset page to 1 when search, filter, sort, or page size changes.
   - Abort or ignore superseded list requests.
   - Desktop table and mobile cards.
2. **Create service**
   - Name, description, category, duration, buffers, price, tax, active.
   - Persian RTL form and field-level validation.
   - No image.
3. **Edit service**
   - ETag capture, `If-Match`, `412` conflict handling and reload action.
4. **Service detail**
   - All exposed metadata, category name resolved from category list.
   - Edit/deactivate/delete controls only with `service:write`.
5. **Service category read**
   - Fetch category list once for selects and labels.
   - Optional category CRUD only if explicitly in acceptance criteria.
6. **Customer session history**
   - Read-only timeline on the customer profile or a customer-filtered sessions route.
   - Show date, status, duration, notes, next visit.
   - Clearly label the absence of service lines if the product needs them.
7. **Session list and detail, read-only**
   - Status/customer filters, sort, pagination.
   - Use customer/employee lookups only if the product accepts the extra requests; otherwise add the backend name projection first.
   - Lock edit/complete/cancel UI for completed/canceled sessions.
8. **Photo gallery for a session**
   - List clean photos, fetch signed URLs, show image/caption/dimensions.
   - Poll after upload until the photo appears.
9. **Optional basic photo upload**
   - Presign, direct PUT, confirm, poll.
   - Use only `kind` labels that the backend actually persists; given the current behaviour, do not offer before/after grouping.

Exclude from B3-A:

- Creating or editing completed sessions with services/prices.
- Session service lines, discounts, totals editing.
- Customer visit-stat updates.
- Before/after photo grouping.
- Service images.
- Session deletion.
- Employee-service assignment UI.
- Any client-side filtering of a paginated session/service dataset.
- Any second API client, state manager, date library, or Playwright suite.

### Recommended B3-B: after backend prerequisite

Only after the session write contract exists:

- Completed-session create/edit.
- Multiple service lines per session.
- Server-calculated subtotal, discount, tax, total.
- Customer visit statistics.
- Before/after photo kinds and processing status.
- Session list enriched with customer/employee names.

`[Conclusion]` B3-A is practical. The full B3 as written is not achievable with the existing backend.

---

## 10. Backend changes genuinely required

No schema migration is required for the first four items. The tables and columns already exist.

### P0: Session service-line contract

Without this, a "completed session with services" cannot be implemented.

Minimum change:

- `POST /api/v1/sessions` accepts `services: [{ serviceId, quantity, discount? }]`.
- Server loads live services and snapshots `serviceName`, `unitPrice`, `taxRate`.
- Creates `session_services` rows in the same transaction.
- Computes `subtotal`, `discount`, `tax`, `total` server-side.
- `GET /sessions` and `GET /sessions/:id` include service lines.
- Either allow `status = completed` with a valid `endedAt`, or define a separate completed-record workflow.
- `SessionView` includes `services` and totals.

Tables already exist: `customer_sessions`, `session_services`, `ck_cs_total`, `ck_ss_quantity`.

### P0: Customer visit statistics

- On session completion (or completed-session creation), update `customers.totalVisits`, `firstVisitAt`, and `lastVisitAt`.
- Backfill existing data or compute stats on read.
- `totalVisits` currently has no writer; this affects the B2 customer profile (`customer-profile.tsx:307-311`).

### P1: Session display projection

- Add `customerName` and optionally `employeeName` to session list/detail responses.
- This avoids N+1 customer lookups for every session row.
- One join in `listSessions`/`getSession` is sufficient. No migration.

### P1: Photo kind and status

- Persist `kind` in `confirmPhoto`, either by parsing the key or accepting a validated `kind`.
- Align `PHOTO_KINDS` with the actual `PhotoKind` enum.
- Add a way to query pending/failed status for the uploader.
- Handle duplicate confirm idempotently.
- Add an optional thumbnail URL endpoint.

### P1: Photo scope hardenings

- Confirm must re-run customer visibility and employee session scope.
- Presign must verify that `sessionId` belongs to `customerId`.
- Consider a composite constraint or service-level check.
- These are not needed to render a gallery, but they close the scope gaps found in section 6.

### P2: Service images

If service images are required:

- Add `POST /services/:id/image/presign`.
- Add `GET /services/:id/image/url` or a signed URL in the service view.
- Stop returning raw `imageKey` publicly.
- Current API has neither path.

### P2: Internal key exposure

To fully satisfy the "never expose internal object keys" requirement:

- Replace the public presign `key`/confirm `s3Key` contract with an opaque upload token.
- This is a storage/API contract change, not a database migration.
- Until then, the frontend can avoid displaying keys, but the network response still contains them.

### Not required

- Session text search, date-range filters, employee filters: useful but not needed for a first B3.
- Session DELETE: cancellation already preserves history.
- Service categories CRUD: the list is enough for the service form; CRUD can wait.
- Employee-service assignment UI: APIs exist but are outside the requested screens.

---

## 11. Test plan

### Existing backend coverage

`[Verified]` test declarations, not executed in this audit:

```text
services.service.spec.ts                     7 tests
sessions.service.spec.ts                    13 tests
sessions.integration.spec.ts                 8 tests
photos.service.spec.ts                       7 tests
photos.integration.spec.ts                   6 tests
photo-post-processor.spec.ts                 7 tests
media-keys.spec.ts                           4 tests
isolation.integration.spec.ts                9 tests
```

Covered areas include service validation and tenant key rejection, session transitions/audit/scope/pagination, photo presign/confirm/quota/processing, employee photo scope, and cross-tenant isolation.

Coverage gaps relevant to B3:

- No service controller/API integration suite.
- No session controller response-shape test for complete/cancel.
- No test for session creation against an out-of-scope customer.
- No test for photo confirm bypassing customer/session scope.
- No test that photo `kind` survives confirm.
- No test for duplicate confirm/idempotency.
- No test for customer visit-stat updates.
- No test for service-line totals or session service history.

### Minimum frontend test set

API clients:

- `lib/api/services.test.ts`
  - exact query encoding for `q`, `filter[categoryId]`, `filter[isActive]`, `sort`, `page`, `pageSize`
  - parsing string price/tax
  - ETag capture on detail/create/update
  - 400 field errors, 404, 412
- `lib/api/sessions.test.ts`
  - query encoding for status/customer/sort/page/pageSize
  - bare complete/cancel response normalization
  - 404/409/412 mapping
  - totalPages edge cases
- `lib/api/photos.test.ts`
  - presign body
  - direct PUT without Authorization header
  - confirm body/response
  - list cursor and `meta.nextCursor`
  - signed URL expiry and 404 `PHOTO_NOT_READY`
  - 402/413/415 handling

Components:

- Services list: loading, empty tenant, no results, error, search/filter/sort/page reset, mobile cards.
- Service form: required fields, integer validation, category select, submit lock, server field errors.
- Service detail: ETag conflict, deactivate vs delete copy, permission-hidden controls.
- Sessions list: filters, pagination, empty/error, employee empty scope, no client-side search.
- Session detail: read-only completed state, missing service-lines explanation, photo gallery states.
- Photo gallery/upload: pending polling, clean photo rendering, signed URL refresh, file size/type validation, partial upload failure.
- Customer history: empty state, status labels, Persian dates, mobile layout.
- Accessibility/RTL: keyboard-only controls, dialog focus, 360/390px no horizontal overflow.

Do not add Playwright or a new test framework for B3. Reuse Vitest and Testing Library.

---

## 12. Risks, limitations, and unresolved questions

### High-impact functional limitations

- No session service lines, prices, discounts, or totals write path.
- `completed` sessions cannot be created; only an `in_progress` shell can be created and later completed with server time.
- Customer visit statistics are not updated by sessions.
- Session list/detail lacks customer and employee names.
- Photo `kind` does not persist.
- Pending/failed photo status is invisible.
- No thumbnail URL; gallery uses full-resolution signed URLs.
- Service images cannot be uploaded or displayed.

### API consistency risks

- `POST /sessions/:id/complete` and `/cancel` return a bare session object, unlike every other session endpoint.
- Those two responses lack `X-Tenant-Id` and `ETag`.
- Empty-page behavior differs: services `totalPages: 0`, sessions `totalPages: 1`.
- `count(*) OVER()` is evaluated only over returned rows, so requesting a page past the end can report `total: 0` instead of the real total. The UI should clamp/reset page after a filter change.

### Data-integrity and scope risks

- Employee session creation is not restricted to linked customers.
- Photo confirm does not repeat presign scope checks.
- Photo presign accepts a customer and session without proving they belong together.
- Completed sessions remain editable through PATCH.
- No session idempotency; a retried POST can create duplicates. Client submit locks help but are not a server guarantee.
- No photo confirm idempotency; a retry on a successfully confirmed key can hit the unique index.
- Service deletion is soft and irreversible through the API. Deactivation (`isActive = false`) is the reversible operation and should be presented separately.
- Photo deletion is soft, but the object may be purged after 24 hours and there is no restore endpoint.

### Security/key exposure

- `POST /photos/presign` returns `key`.
- `POST /photos/confirm` returns `s3Key`.
- `ServiceView` returns `imageKey`.
- No storage credentials are exposed; uploads use presigned URLs.
- If the internal-key constraint is strict, the current photo/service contracts need backend changes before B3 upload ships.

### Currency and timezone

- Money is IRR with no per-service currency. The settings endpoint has currency but is not readable by employees.
- B3 should either display the documented IRR unit or add currency to the service/session contract; do not invent Toman conversion.
- Session timestamps are UTC. B2 formatting uses the browser timezone; the tenant timezone is available only through settings and is not readable by employees. Decide explicitly whether B3 displays browser-local or tenant time.

### Unknowns

- `[Unknown]` Whether production S3 CORS accepts browser PUTs from the deployed Next origin. Local S3Mock configuration is not proof of production behaviour.
- `[Unknown]` Whether customer visit-stat updates were intentionally deferred to a later milestone.
- `[Unknown]` Whether the `process` photo kind was intended to exist in the DB enum.
- `[Unknown]` Whether service images are part of B3 acceptance criteria; if yes, backend work is mandatory.
- `[Unknown]` Whether a global session list is required or customer-scoped history is sufficient. The former needs name projection or N+1 lookups.
- `[Unknown]` Whether managers/owners expect to create historical completed sessions with custom dates; current API only records "now" completion.

---

## 13. Exact suggested frontend files

### New API/domain files

```text
apps/web/lib/api/services.ts
apps/web/lib/api/services.test.ts
apps/web/lib/services-api.ts

apps/web/lib/api/sessions.ts
apps/web/lib/api/sessions.test.ts
apps/web/lib/sessions-api.ts

apps/web/lib/api/photos.ts
apps/web/lib/api/photos.test.ts
apps/web/lib/photos-api.ts

apps/web/lib/service-format.ts
apps/web/lib/session-format.ts
apps/web/lib/service-errors.ts

apps/web/test/fixtures/services.ts
apps/web/test/fixtures/sessions.ts
apps/web/test/fixtures/photos.ts
```

All three API factories should receive the existing `apiClient` from `lib/auth-client.ts`. Do not create a second transport.

### Service components

```text
apps/web/components/services/service-list.tsx
apps/web/components/services/service-toolbar.tsx
apps/web/components/services/service-table.tsx
apps/web/components/services/service-card.tsx
apps/web/components/services/service-status.tsx
apps/web/components/services/service-form.tsx
apps/web/components/services/service-detail.tsx
apps/web/components/services/service-access.tsx
```

### Session and photo components

```text
apps/web/components/sessions/session-list.tsx
apps/web/components/sessions/session-toolbar.tsx
apps/web/components/sessions/session-table.tsx
apps/web/components/sessions/session-card.tsx
apps/web/components/sessions/session-status.tsx
apps/web/components/sessions/session-detail.tsx
apps/web/components/sessions/session-photo-gallery.tsx
apps/web/components/sessions/session-photo-upload.tsx
apps/web/components/customers/customer-session-history.tsx
```

### Routes to modify

```text
apps/web/app/(app)/services/page.tsx        replace ComingSoon
apps/web/app/(app)/sessions/page.tsx        replace ComingSoon
apps/web/app/(app)/customers/[id]/page.tsx  add session history section
```

### Routes to add

```text
apps/web/app/(app)/services/new/page.tsx
apps/web/app/(app)/services/[id]/page.tsx
apps/web/app/(app)/services/[id]/edit/page.tsx
apps/web/app/(app)/sessions/[id]/page.tsx
```

Do not add `sessions/new` until the backend can create a meaningful session. A shell session with no services is not a completed service record.

### Styles

```text
apps/web/app/globals.css
```

Add `.service-*`, `.session-*`, and `.photo-*` rules using the B1/B2 tokens. Reuse existing breakpoints at 900px and 480px. Do not introduce a new visual system or a new component library.

---

## 14. Recommended implementation sequence

1. **Create the B3 branch from `origin/main`** after this audit. Do not branch from the B2 feature branch.
2. **Add the three API clients and types** with unit tests. Include ETag capture, bare session mutation normalization, and photo presign/confirm handling.
3. **Build the services list** using backend search/filter/sort/pagination, page reset, abort handling, and desktop/mobile layouts.
4. **Build service create/edit/detail** with integer price/duration validation, category select, ETag conflict handling, and permission-aware deactivate/delete.
5. **Add category read mapping** for labels and selects. Defer category CRUD unless acceptance requires it.
6. **Build read-only session history** on the customer profile and a customer-filtered session route.
7. **Build session detail read-only** with status/timing/notes and explicit "no service-line data" state.
8. **Build photo gallery** for clean photos and, if accepted, basic upload with polling. Do not offer before/after labels until kind persistence is fixed.
9. **Run the full test/build/lint gates**, then browser verification against a mock API. For photo upload, use the local S3Mock and verify the real presigned PUT path.
10. **Open the B3 PR** only after the readiness caveats are reflected in the scope.

If the B3 acceptance criteria include completed sessions with service lines, prices, and customer statistics, stop before step 7 and implement the P0 backend contract first. The frontend cannot invent that data.

---

## Final recommendation

**B3 can proceed now as a reduced B3-A:** Services CRUD/detail, category read, read-only customer session history, read-only session list/detail, and a basic photo gallery with optional plain upload. These use existing APIs and require no backend changes.

**Full B3 cannot proceed with existing APIs.** The blocking prerequisite is the session service-line contract: create/read multiple services per session, snapshot service names/prices, compute subtotal/discount/tax/total, support completed-session creation, and update customer visit statistics. Photo kind persistence and photo scope hardening are the next required fixes; service-image endpoints are required only if service images are in scope.

No files were changed during this audit.
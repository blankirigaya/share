# LOMOQO Events — Backend Build Specification

Status: implementation-ready reference for the current React web app and the shared mobile client.
Canonical frontend types: `src/shared/types/domain.ts`.
Reference Prisma schema: `docs/backend/schema.prisma`.
Machine-readable endpoint inventory: `docs/backend/endpoints.json`.
Frontend API calls: `src/modules/**/api.ts`, `src/shared/auth/access.ts`, `web/src/api/auth.ts`.

---

## 1. Scope

Build a REST/JSON backend that supports:

- Public event discovery and event pages
- Guest and account registration
- Attendee wallet, tickets, notifications, certificates
- Organiser onboarding, event management, and access-controlled event operations
- Ticket types, orders, refunds, discounts, waitlists
- Attendee approval, check-in, and offline manifests
- Agenda, speakers, workshops, sponsors, volunteers
- Communications, certificates, badge jobs, analytics
- Organisation team, templates, domains, localisation, API keys, audit log

The existing frontend expects the paths, payloads, status codes, and error shape in this document. Keep them stable or version the API.

---

## 2. Recommended reference stack

Any stack is acceptable if the contract matches. A low-friction implementation:

| Concern | Reference |
|---|---|
| API | Node 22 + NestJS or Fastify, REST/JSON |
| Database | PostgreSQL 16 |
| ORM | Prisma |
| Cache / rate limit / idempotency | Redis 7 |
| Jobs | BullMQ (or equivalent) |
| Files | S3-compatible object storage + signed URLs |
| Email | Resend / SES / Postmark |
| Push | Expo Push / FCM |
| Payments | Razorpay for INR; Stripe optional |
| Observability | Structured JSON logs, request IDs, Sentry, OpenTelemetry |
| Deploy | Separate API and worker processes, managed Postgres/Redis |

Suggested repository layout:

```text
backend/
  src/
    main.ts
    app.module.ts
    common/          # guards, interceptors, filters, idempotency, pagination
    config/
    auth/
    users/
    organisations/
    events/
    registrations/
    tickets/
    payments/
    check-in/
    waitlist/
    programme/       # agenda, speakers, workshops
    sponsors/
    volunteers/
    communications/
    certificates/
    badges/
    analytics/
    exports/
    files/
    audit/
    webhooks/
    jobs/
  prisma/
    schema.prisma
  test/
```

---

## 3. API transport contract

### 3.1 Base URL

The shared client default is:

```text
https://api.staging.lomoqo.dev/api/v1
```

Mount the API under `/api/v1`. All paths below are relative to that base.

### 3.2 Format

- JSON only; `Content-Type: application/json`
- camelCase field names
- ISO-8601 timestamps with timezone, e.g. `2027-02-12T09:00:00+05:30`
- IANA timezone identifiers on events/settings, e.g. `Asia/Kolkata`
- money as integer minor units (`priceMinor`, `totalMinor`) plus `currency`
- IDs are opaque strings; use UUID/ULID/CUID internally
- successful single-resource responses return the resource directly, not `{ "data": ... }`
- successful list responses use `{ items, total, nextCursor }`
- DELETE of an API key returns the revoked key resource (the client expects `ApiKey`)

### 3.3 Headers

| Header | Required | Purpose |
|---|---|---|
| `Authorization: Bearer <accessToken>` | authenticated routes | user or guest session |
| `Content-Type: application/json` | mutations | JSON body |
| `Accept: application/json` | all | response format |
| `X-Request-Id` | recommended | client-generated correlation ID; echo in error body |
| `Idempotency-Key` | required on marked mutations | safe retries |

### 3.4 Idempotency

Required for:

- public registration
- workshop reservation
- waitlist join/promotion
- check-in and manual check-in
- bulk attendee action
- CSV export
- certificate generation
- communication send
- volunteer task / registration actions where marked

Behaviour:

1. Scope key to `userId + method + path + key`.
2. Store request hash and response for 24 hours.
3. Same key + same body → return the stored response.
4. Same key + different body → `409 IDEMPOTENCY_KEY_REUSED`.
5. Use a DB transaction so duplicate requests cannot double-issue tickets or check-ins.

### 3.5 Pagination and filtering

Query parameters used by the current frontend:

- `limit` (default 50, max 200)
- `cursor` (opaque; returns `nextCursor`)
- events: `search`, `category`, `featured`
- attendees: `search`, `status`, `checkInStatus`, `category`, `limit`

List response:

```json
{
  "items": [],
  "total": 0,
  "nextCursor": null
}
```

`total` is the total matching rows, not the page size. Current clients request `limit=100` for attendees.

### 3.6 Errors

Error body:

```json
{
  "code": "VALIDATION_FAILED",
  "message": "Check the highlighted fields and try again.",
  "fieldErrors": {
    "email": ["Enter a valid email address."]
  },
  "requestId": "req_..."
}
```

| Status | Code examples | Meaning |
|---|---|---|
| 400 | `BAD_REQUEST` | malformed request |
| 401 | `UNAUTHENTICATED`, `SESSION_EXPIRED`, `INVALID_CREDENTIALS` | missing/expired credentials |
| 403 | `PERMISSION_DENIED`, `ACCOUNT_REQUIRED`, `REGISTRATION_REQUIRED`, `GUEST_REGISTRATION_NOT_ALLOWED` | authenticated but not allowed |
| 404 | `NOT_FOUND` | missing resource |
| 409 | `EMAIL_IN_USE`, `DUPLICATE_REGISTRATION`, `EVENT_CAPACITY_REACHED`, `REGISTRATION_CLOSED`, `WORKSHOP_FULL`, `IDEMPOTENCY_KEY_REUSED` | state conflict |
| 422 | `VALIDATION_FAILED` | field validation; include `fieldErrors` |
| 429 | `RATE_LIMITED` | include `Retry-After` |
| 5xx | `INTERNAL_ERROR` | retryable; include `requestId` |

The frontend maps 422 `fieldErrors` to form fields and treats 5xx/429 as retryable.

---

## 4. Authentication and sessions

### 4.1 Session kinds

- `anonymous` — no token
- `guest` — temporary attendee session, can register, view tickets, and claim an account
- `authenticated` — registered account

### 4.2 Tokens

Return in the auth response:

```json
{
  "user": {
    "id": "usr_...",
    "name": "Dev Patel",
    "email": "dev@example.com",
    "avatarColor": "#1A1A1A",
    "isGuest": false,
    "createdAt": "2026-12-01T10:00:00.000Z"
  },
  "accessToken": "<jwt>",
  "refreshToken": "<opaque rotating token>",
  "kind": "authenticated"
}
```

Recommended:

- access token: JWT, 15 minutes
- refresh token: opaque, 30 days, rotated on every refresh, stored hashed
- revoke refresh token on logout
- password hash: Argon2id
- email verification required before issuing an organiser console session (decision for product)
- web currently stores tokens in `localStorage`; if you move the refresh token to an HttpOnly cookie, update the web transport together with this contract

### 4.3 Guest claim

`POST /auth/guest/claim` converts a guest into a real user and reassigns registrations, tickets, notifications, and certificates.

Rules:

- guest only
- email must not already belong to another account
- run in one transaction
- mark the guest session claimed
- invalidate old guest refresh tokens
- return a normal `AuthResponse`

### 4.4 Auth endpoints

| Method | Path | Auth | Request | Response |
|---|---|---|---|---|
| POST | `/auth/login` | public | `{ email, password }` | `AuthResponse` |
| POST | `/auth/register` | public | `{ name, email, password }` | `AuthResponse` |
| POST | `/auth/oauth/:provider` | public | `{ code }` (Google/GitHub); current web demo sends `{ mock: true }` | `AuthResponse` |
| POST | `/auth/guest` | public | `{ name?, email? }` | `AuthResponse` (`kind: guest`) |
| POST | `/auth/guest/claim` | guest | `{ name, email, password }` | `AuthResponse` |
| POST | `/auth/refresh` | public (refresh token) | `{ refreshToken }` | `AuthResponse` |
| POST | `/auth/logout` | user/guest | `{}` | `{ ok: true }` |
| GET | `/me` | user/guest | — | `AppUser` |
| PATCH | `/me` | user | `{ name?, email? }` | `AppUser` |
| GET | `/me/access-context` | user/guest | — | `AccessContext` |
| GET | `/config` | public | — | `AppConfig` |

Additional production-only auth endpoints recommended:

| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/verify-email` | verify email token |
| POST | `/auth/forgot-password` | send reset email |
| POST | `/auth/reset-password` | consume reset token |
| POST | `/auth/oauth/:provider/callback` | server-side OAuth callback if not using PKCE from client |

---

## 5. Permissions

Capabilities are additive. The backend must compute them from organisation memberships, roles, and event-specific roles; never trust capabilities sent by the client.

### 5.1 Capability list

Organisation:

```text
organisation.view
organisation.manage
member.manage
event.manage
event.publish
registration.view
registration.manage
attendee.view
attendee.export
attendee.note
ticket.view
ticket.revoke
ticket.reissue
checkin.scan
checkin.manage
agenda.manage
speaker.manage
analytics.view
certificate.issue
communication.send
```

Event:

```text
event.view
event.manage
event.publish
registration.view
registration.manage
attendee.view
attendee.export
attendee.note
ticket.view
ticket.revoke
ticket.reissue
checkin.scan
checkin.manage
agenda.manage
speaker.manage
analytics.view
certificate.issue
communication.send
```

Add these when the corresponding feature ships:

```text
payment.refund
volunteer.manage
sponsor.manage
export.create
```

### 5.2 Reference role matrix

| System role | Capabilities |
|---|---|
| Organisation Owner | all organisation + event capabilities |
| Organisation Admin | all organisation + event capabilities |
| Event Manager | `event.view/event.manage/event.publish`, all `registration.*`, `attendee.*`, `ticket.*`, `checkin.manage`, `checkin.scan`, `agenda.manage`, `speaker.manage`, `analytics.view`, `certificate.issue`, `communication.send` |
| Registration Reviewer | `event.view`, `registration.view`, `registration.manage`, `attendee.view`, `attendee.note` |
| Check-in Staff | `event.view`, `checkin.scan` (optionally `checkin.manage` for manual check-in) |
| Analyst | `event.view`, `analytics.view`, `attendee.view` (read-only, no export) |
| Speaker Manager | `event.view`, `agenda.manage`, `speaker.manage` |
| Finance | `event.view`, `ticket.view`, `analytics.view`, `payment.refund` |
| Volunteer Coordinator | `event.view`, `event.manage` or a future `volunteer.manage` |
| Sponsor Manager | `event.view`, `event.manage` or a future `sponsor.manage` |

`GET /me/access-context` must return exactly the effective capabilities for each organisation and event. The web sidebar, guards, and buttons depend on this shape.

---

## 6. Endpoint catalog

All paths below are relative to `/api/v1`.
`Idem` means `Idempotency-Key` is required.
`event:<cap>` means the user must hold that capability on the event.
`org:<cap>` means the user must hold it on the organisation.

### 6.1 Public discovery and registration

| Method | Path | Auth | Request / notes | Response |
|---|---|---|---|---|
| GET | `/public/events` | public | `search?`, `category?`, `featured?`; hide `DRAFT`, `CANCELLED`, `COMPLETED`; sort featured then startsAt | `Paginated<EventSummary>` |
| GET | `/public/events/:slug` | public | hide `DRAFT`/`CANCELLED`; 404 otherwise | `EventDetail` |
| GET | `/public/events/:slug/registration-form` | public | current fields, consent, mode, guest policy | `RegistrationForm` |
| POST | `/public/events/:slug/registrations` | guest/user, Idem | `{ answers: Record<string, string \| boolean>, promoCode?: string }` | `RegistrationResult` |
| GET | `/public/events/:slug/workshops` | public | published workshops | `Workshop[]` |
| POST | `/public/events/:slug/workshops/:workshopId/register` | guest/user, Idem | must already have a confirmed event registration | `SessionRegistration` |
| POST | `/public/events/:slug/waitlist` | guest/user, Idem | `{ name, email }` | `WaitlistEntry` |
| GET | `/public/events/:slug/speaker-form` | public | speaker application form config | `SpeakerFormConfig` |
| POST | `/public/events/:slug/speaker-applications` | public | `{ name, email, phone?, company?, role?, topic, format, bio?, website?, linkedin? }` | `SpeakerApplication` |
| GET | `/public/events/:slug/sponsors` | public | confirmed/active partners | `Sponsor[]` |
| GET | `/public/events/:slug/sponsor-form` | public | sponsorship form config | `SponsorFormConfig` |
| POST | `/public/events/:slug/sponsor-applications` | public | `{ company, contactName, email, phone?, website?, description?, budget? }` | `SponsorApplication` |
| GET | `/public/certificates/verify/:token` | public | verification token | `Certificate` |

Registration rules:

- guest registration only if `guestRegistrationAllowed` and mode is not `CLOSED`
- reject `DRAFT`, `CANCELLED`, `SOLD_OUT`, `CLOSED`
- validate against the event's `RegistrationForm`
- reject a duplicate email for a non-cancelled registration
- `APPROVAL_REQUIRED` → `PENDING`; otherwise `CONFIRMED`
- confirmed free registration → issue ticket immediately
- confirmed paid registration → create order/payment; issue ticket only after payment succeeds
- increment capacity atomically; never oversell
- status `SOLD_OUT` when capacity is reached
- send confirmation and create an in-app notification

Paid-event note: the current web UI has no checkout step. Until that flow is built, either keep paid public registration disabled or return a `PENDING` registration with a payment intent and add the checkout UI. Do not silently mark a paid order as paid.

### 6.2 Attendee self-service

| Method | Path | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/me/registrations` | guest/user | — | `Paginated<Registration>` |
| GET | `/me/registrations/:registrationId` | guest/user | — | `Registration` |
| POST | `/me/registrations/:registrationId/cancel` | guest/user | `{}`; release capacity; void ticket; refund if paid | `Registration` |
| GET | `/me/tickets` | guest/user | — | `Paginated<Ticket>` |
| GET | `/me/tickets/:ticketId` | guest/user | owner only | `Ticket` |
| GET | `/me/notifications` | guest/user | — | `Paginated<NotificationItem>` |
| PATCH | `/me/notifications/:notificationId/read` | guest/user | `{}` | `NotificationItem` |
| GET | `/me/certificates` | user | — | `Paginated<Certificate>` |

### 6.3 Organisations and team

| Method | Path | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/organisations` | user | organisations the user can access | `OrganisationSummary[]` |
| POST | `/organisations` | user | `{ name, description }`; creator becomes owner | `OrganisationSummary` |
| GET | `/organisations/:organisationId` | org:`organisation.view` or `organisation.manage` | — | `OrganisationDetail` |
| GET | `/organisations/:organisationId/members` | org:`organisation.view` or `member.manage` | — | `Paginated<Member>` |
| POST | `/organisations/:organisationId/members` | org:`member.manage` or `organisation.manage` | `{ name, email, role }`; send invitation | `{ id }` |
| GET | `/organisations/:organisationId/events` | org:`organisation.view` or `organisation.manage` | — | `Paginated<EventSummary>` |
| POST | `/organisations/:organisationId/events` | org:`organisation.manage` or `event.manage` | event draft fields | `EventDetail` |
| GET | `/organisations/:organisationId/event-templates` | org:`organisation.manage` or `event.manage` | — | `EventTemplate[]` |
| POST | `/organisations/:organisationId/event-templates` | org:`organisation.manage` or `event.manage` | `{ name, description }` | `EventTemplate` |
| GET | `/organisations/:organisationId/domains` | org:`organisation.manage` | — | `CustomDomain[]` |
| POST | `/organisations/:organisationId/domains` | org:`organisation.manage` | `{ domain }`; return DNS record | `CustomDomain` |
| POST | `/organisations/:organisationId/domains/:domainId/verify` | org:`organisation.manage` | `{}`; check DNS | `CustomDomain` |
| GET | `/organisations/:organisationId/localisation` | org:`organisation.manage` | — | `LocalisationSettings` |
| PATCH | `/organisations/:organisationId/localisation` | org:`organisation.manage` | `Partial<LocalisationSettings>` | `LocalisationSettings` |
| GET | `/organisations/:organisationId/api-keys` | org:`organisation.manage` | — | `ApiKey[]` |
| POST | `/organisations/:organisationId/api-keys` | org:`organisation.manage` | `{ name, scopes }`; return secret once | `ApiKey & { secret }` |
| DELETE | `/organisations/:organisationId/api-keys/:keyId` | org:`organisation.manage` | revoke | `ApiKey` |
| GET | `/organisations/:organisationId/audit` | org:`organisation.manage` or `organisation.view` | — | `AuditLog[]` |

### 6.4 Event core and lifecycle

| Method | Path | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/events/:eventId` | event:`event.view`, `event.manage`, `checkin.manage`, or `checkin.scan` | organiser event detail | `EventDetail` |
| POST | `/events/:eventId/publish` | event:`event.manage` or `event.publish` | `{}`; validate page/registration readiness | `EventDetail` |
| POST | `/events/:eventId/cancel` | event:`event.manage` or `event.publish` | `{}`; cancel + notify; refund policy | `EventDetail` |
| GET | `/events/:eventId/settings` | event:`event.manage` | — | `EventSettings` |
| PATCH | `/events/:eventId/settings` | event:`event.manage` | `Partial<EventSettings>` | `EventSettings` |
| GET | `/events/:eventId/website` | event:`event.manage` | — | `EventWebsiteConfig` |
| PATCH | `/events/:eventId/website` | event:`event.manage` | `EventWebsiteConfig` | `EventWebsiteConfig` |
| GET | `/events/:eventId/registration-form` | event:`event.manage` | — | `RegistrationForm` |
| PATCH | `/events/:eventId/registration-form` | event:`event.manage` | `{ fields, consentLabel }` | `RegistrationForm` |

### 6.5 Attendees and registrations

| Method | Path | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/events/:eventId/attendees` | event:`attendee.view`, `checkin.manage`, or `checkin.scan` | `search?`, `status?`, `checkInStatus?` (`CHECKED_IN`/`NOT_CHECKED_IN`), `category?`, `limit` | `Paginated<Attendee>` |
| GET | `/events/:eventId/attendees/:registrationId` | event:`attendee.view`, `checkin.manage`, or `checkin.scan` | — | `Attendee` |
| POST | `/events/:eventId/attendees/:registrationId/notes` | event:`attendee.note` or `attendee.view` | `{ body }` | `Attendee` |
| POST | `/events/:eventId/attendees/bulk` | event:`registration.manage` or `event.manage`, Idem | `{ registrationIds: string[], action: "approve" \| "reject" \| "cancel" }` | `{ results: { registrationId, success, message }[] }` |
| POST | `/events/:eventId/attendees/export` | event:`attendee.export` or `event.manage`, Idem | `{}` | `{ id, status, rowCount, downloadUrl }` |
| POST | `/events/:eventId/registrations/:registrationId/approve` | event:`registration.manage` or `event.manage`, Idem | `{}`; issue ticket | `{ id }` |
| POST | `/events/:eventId/registrations/:registrationId/reject` | event:`registration.manage` or `event.manage`, Idem | `{}`; notify | `{ id }` |

### 6.6 Tickets, orders, discounts

| Method | Path | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/events/:eventId/ticket-types` | event:`ticket.view` or `event.manage` | — | `TicketType[]` |
| POST | `/events/:eventId/ticket-types` | event:`event.manage` | `Partial<TicketType>` | `TicketType` |
| PATCH | `/events/:eventId/ticket-types/:ticketTypeId` | event:`event.manage` | `{ isActive }` (extendable) | `TicketType` |
| GET | `/events/:eventId/tickets` | event:`ticket.view` or `event.manage` | — | `Ticket[]` |
| POST | `/events/:eventId/tickets/:ticketId/revoke` | event:`ticket.revoke` or `event.manage` | `{}`; audit; notify | `Ticket` |
| POST | `/events/:eventId/tickets/:ticketId/reissue` | event:`ticket.reissue` or `event.manage` | `{}`; new QR token, old invalid | `Ticket` |
| GET | `/events/:eventId/orders` | event:`ticket.view` or `event.manage` | — | `Order[]` |
| POST | `/events/:eventId/orders/:orderId/refund` | event:`event.manage` | `{}`; provider refund; void tickets | `Order` |
| GET | `/events/:eventId/discounts` | event:`event.manage` | — | `DiscountCode[]` |
| POST | `/events/:eventId/discounts` | event:`event.manage` | `Partial<DiscountCode>` including `assignedName`, `assignedEmail`, `description` | `DiscountCode` |
| POST | `/events/:eventId/discounts/volunteers` | event:`event.manage` | `{}`; creates one assigned code per volunteer with an email | `{ created: DiscountCode[], skipped: number }` |

### 6.7 Waitlist and check-in

| Method | Path | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/events/:eventId/waitlist` | event:`registration.manage` or `event.manage` | — | `WaitlistEntry[]` |
| POST | `/events/:eventId/waitlist/:entryId/promote` | event:`registration.manage` or `event.manage`, Idem | `{}`; create registration/ticket, send offer | `WaitlistEntry` |
| GET | `/events/:eventId/checkins/summary` | event:`checkin.manage` or `checkin.scan` | poll every 15s | `CheckInSummary` |
| POST | `/events/:eventId/checkins` | event:`checkin.scan` or `checkin.manage`, Idem | `{ token, accessPoint }` | `CheckInResult` |
| POST | `/events/:eventId/checkins/manual` | event:`checkin.manage` or `checkin.scan`, Idem | `{ registrationId }` | `CheckInResult` |
| GET | `/events/:eventId/checkin-manifest` | event:`checkin.manage` or `event.manage` | offline manifest | `OfflineCheckInManifest` |

`CheckInResult.result` is one of:

```text
SUCCESS
ALREADY_CHECKED_IN
INVALID_TICKET
CANCELLED_TICKET
REVOKED_TICKET
WRONG_EVENT
NOT_YET_VALID
```

Invalid scans normally return HTTP 200 with a result code, because the scanner UI needs to display the reason. Reserve 4xx for auth/validation failures.

### 6.8 Analytics

| Method | Path | Auth | Response |
|---|---|---|---|
| GET | `/events/:eventId/analytics/summary` | event:`analytics.view` | `AnalyticsSummary` |

`series` is weekly registration/check-in points. `remaining = capacity - confirmed/active registrations`.

### 6.9 Programme

| Method | Path | Auth | Request | Response |
|---|---|---|---|---|
| POST | `/events/:eventId/agenda` | event:`event.manage` or `agenda.manage` | `{ title, description, startAt, endAt, track, room }` | `{ id }` / `AgendaSession` |
| PATCH | `/events/:eventId/agenda/:sessionId` | event:`event.manage` or `agenda.manage` | `{ title?, description?, startAt?, endAt?, track?, room? }`; used by drag/drop movement, track changes, and start/end resize | `AgendaSession` |
| GET | `/events/:eventId/speaker-form` | event:`event.manage` or `speaker.manage` | — | `SpeakerFormConfig` |
| PATCH | `/events/:eventId/speaker-form` | event:`event.manage` or `speaker.manage` | `{ enabled?, headline?, description?, deadline?, tracks? }` | `SpeakerFormConfig` |
| GET | `/events/:eventId/speaker-applications` | event:`event.manage` or `speaker.manage` | — | `SpeakerApplication[]` |
| POST | `/events/:eventId/speaker-applications/:applicationId/approve\|invite\|decline` | event:`event.manage` or `speaker.manage` | approve creates the line-up speaker; invite sends the invite | `SpeakerApplication` |
| GET | `/events/:eventId/sponsor-form` | event:`event.manage` | — | `SponsorFormConfig` |
| PATCH | `/events/:eventId/sponsor-form` | event:`event.manage` | `{ enabled?, headline?, description?, deadline? }` | `SponsorFormConfig` |
| GET | `/events/:eventId/sponsor-applications` | event:`event.manage` | — | `SponsorApplication[]` |
| POST | `/events/:eventId/sponsor-applications/:applicationId/approve\|invite\|decline` | event:`event.manage` | approve creates the sponsor; invite sends the invite | `SponsorApplication` |
| GET | `/events/:eventId/registry` | event:`event.manage`, `analytics.view`, or `registration.view` | payments + promo ledger | `RegistrySummary` |
| POST | `/events/:eventId/speakers` | event:`event.manage` or `speaker.manage` | `{ name, role, company, bio }` | `SpeakerSummary` |
| GET | `/events/:eventId/workshops` | event:`event.manage` or `agenda.manage` | — | `Workshop[]` |
| POST | `/events/:eventId/workshops` | event:`event.manage` or `agenda.manage` | `Partial<Workshop>` | `Workshop` |
| GET | `/events/:eventId/session-registrations` | event:`event.manage` or `agenda.manage` | — | `SessionRegistration[]` |
| POST | `/events/:eventId/workshops/:workshopId/register` | event:`event.manage` or `agenda.manage`, Idem | `{ workshopId, registrationId, attendeeName }` | `SessionRegistration` |
| PATCH | `/events/:eventId/session-registrations/:sessionRegistrationId` | event:`event.manage` or `agenda.manage` | `{ status }` | `SessionRegistration` |

Workshop reservation must be atomic and enforce capacity. Marking attended updates the session registration and may not change event check-in status unless product decides so.

### 6.10 Sponsors

Sponsorship applications are deliberately tier-free: the public form collects goals, budget, and contact details, and the organiser confirms terms directly. `SponsorTier` remains available for existing sponsor records and reporting, but no application flow requires it.

| Method | Path | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/events/:eventId/sponsor-tiers` | event:`event.manage` | sorted by `displayOrder` | `SponsorTier[]` |
| POST | `/events/:eventId/sponsor-tiers` | event:`event.manage` | `Partial<SponsorTier>` | `SponsorTier` |
| GET | `/events/:eventId/sponsors` | event:`event.manage` | — | `Sponsor[]` |
| POST | `/events/:eventId/sponsors` | event:`event.manage` | `Partial<Sponsor>` | `Sponsor` |
| GET | `/events/:eventId/sponsors/analytics` | event:`event.manage` | — | `SponsorAnalytics[]` |

### 6.11 Volunteers

| Method | Path | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/events/:eventId/volunteers` | event:`event.manage` | computed task counts | `Volunteer[]` |
| POST | `/events/:eventId/volunteers` | event:`event.manage` | `Partial<Volunteer>` | `Volunteer` |
| PATCH | `/events/:eventId/volunteers/:volunteerId` | event:`event.manage` | `{ role?, status?, shiftId?, name?, email?, phone? }` | `Volunteer` |
| GET | `/events/:eventId/volunteer-shifts` | event:`event.manage` | `assignedCount` computed | `VolunteerShift[]` |
| POST | `/events/:eventId/volunteer-shifts` | event:`event.manage` | `Partial<VolunteerShift>` | `VolunteerShift` |
| GET | `/events/:eventId/volunteer-tasks` | event:`event.manage` | — | `VolunteerTask[]` |
| POST | `/events/:eventId/volunteer-tasks` | event:`event.manage` | `{ title, assignedTo?, dueAt? }` | `VolunteerTask` |
| PATCH | `/events/:eventId/volunteer-tasks/:taskId` | event:`event.manage` | `{ title?, assignedTo?, status?, dueAt? }` | `VolunteerTask` |

Volunteer detail modal contract:

- `assignedTo` is the volunteer's display name in the current API; persist a foreign key (`assignedVolunteerId`) and serialize the name as `assignedTo` for compatibility.
- `tasksDone`/`tasksTotal` and `assignedCount` should be derived from tasks/volunteers, not hand-maintained.
- Changing a volunteer's `shiftId` must update the old and new shift counts transactionally.
- Unassigning a task uses `assignedTo: ""` from the current client.

### 6.12 Communications, certificates, badges

| Method | Path | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/events/:eventId/communications` | event:`event.manage` or `communication.send` | — | `Communication[]` |
| POST | `/events/:eventId/communications` | event:`communication.send` or `event.manage`, Idem | `Partial<Communication>` | `Communication` |
| GET | `/events/:eventId/certificate-templates` | event:`event.manage` or `certificate.issue` | — | `CertificateTemplate[]` |
| GET | `/events/:eventId/certificates` | event:`event.manage` or `certificate.issue` | — | `Certificate[]` |
| POST | `/events/:eventId/certificates/:certificateId/revoke` | event:`certificate.issue` or `event.manage` | `{}` | `Certificate` |
| GET | `/events/:eventId/certificate-jobs` | event:`certificate.issue` or `event.manage` | — | `CertificateIssueJob[]` |
| POST | `/events/:eventId/certificates/generate` | event:`certificate.issue` or `event.manage`, Idem | `{ templateId, audience }` | `CertificateIssueJob` |
| GET | `/events/:eventId/badge-jobs` | event:`event.manage` or `checkin.manage` | — | `BadgePrintJob[]` |
| POST | `/events/:eventId/badge-jobs` | event:`event.manage` or `checkin.manage` | `{ printer, total }` | `BadgePrintJob` |

### 6.13 Organisation and event access helpers

| Method | Path | Auth | Response |
|---|---|---|---|
| GET | `/me/events` | user | `EventAccess[]` (same as access context events) |

### 6.14 Core response shapes

`AccessContext` — drives every sidebar, guard, and action:

```json
{
  "user": {
    "id": "usr_ada",
    "name": "Ada Lovelace",
    "email": "organiser@lomoqo.dev",
    "avatarColor": "#0A0A0A",
    "isGuest": false
  },
  "organisations": [
    {
      "id": "org_lomoqo",
      "name": "LOMOQO Community",
      "slug": "lomoqo-community",
      "ownerUserId": "usr_ada",
      "logoColor": "#0A0A0A",
      "roleLabels": ["Organisation Owner"],
      "capabilities": ["organisation.view", "event.manage", "checkin.scan"],
      "memberCount": 5,
      "eventCount": 6,
      "description": "A community for builders, designers, and operators."
    }
  ],
  "events": [
    {
      "id": "evt_techfest_2027",
      "organisationId": "org_lomoqo",
      "name": "TechFest 2027",
      "slug": "techfest-2027",
      "startsAt": "2027-02-12T09:00:00+05:30",
      "endsAt": "2027-02-13T18:00:00+05:30",
      "status": "PUBLISHED",
      "capabilities": ["event.view", "event.manage", "checkin.scan"],
      "roles": [{ "id": "role_0", "name": "Organisation Owner" }]
    }
  ],
  "generatedAt": "2026-12-01T10:00:00.000Z"
}
```

`RegistrationResult`:

```json
{
  "registration": {
    "id": "reg_...",
    "eventId": "evt_techfest_2027",
    "event": { "id": "evt_techfest_2027", "name": "TechFest 2027", "slug": "techfest-2027" },
    "status": "CONFIRMED",
    "participantCategory": "Student",
    "answers": { "name": "Dev Patel", "email": "dev@example.com" },
    "createdAt": "2026-12-01T10:00:00.000Z",
    "ticketId": "tkt_...",
    "holderName": "Dev Patel",
    "holderEmail": "dev@example.com",
    "promoCode": "SPEAKER10"
  },
  "ticket": {
    "id": "tkt_...",
    "ticketNumber": "TF-0001",
    "eventId": "evt_techfest_2027",
    "registrationId": "reg_...",
    "status": "ACTIVE",
    "qrToken": "LOMOQO-TECHFEST-...",
    "holderName": "Dev Patel",
    "ticketType": "Student",
    "issuedAt": "2026-12-01T10:00:00.000Z"
  }
}
```

`CheckInResult`:

```json
{
  "result": "SUCCESS",
  "message": "Checked in. You are good to go.",
  "attendeeName": "Dev Patel",
  "ticketType": "Student",
  "ticketId": "tkt_...",
  "checkInId": "chk_...",
  "checkedInAt": "2027-02-12T09:42:00.000Z"
}
```

`CheckInSummary`:

```json
{
  "eventId": "evt_techfest_2027",
  "checkedIn": 6,
  "total": 23,
  "capacity": 500,
  "recent": [
    {
      "id": "chk_...",
      "name": "Dev Patel",
      "ticketType": "Student",
      "checkedInAt": "2027-02-12T09:42:00.000Z",
      "accessPoint": "Main Gate"
    }
  ]
}
```

`SpeakerFormConfig` / `SpeakerApplication`:

```json
{
  "eventId": "evt_techfest_2027",
  "enabled": true,
  "headline": "Take the stage at TechFest 2027.",
  "description": "We are looking for practical talks and honest post-mortems.",
  "deadline": "2027-02-10T18:29:00.000Z",
  "tracks": ["Main stage", "Design", "AI", "Community"]
}
```

```json
{
  "id": "spkapp_...",
  "eventId": "evt_techfest_2027",
  "name": "Leah Thomas",
  "email": "leah@example.com",
  "phone": "+91 98765 43210",
  "company": "Northstar Labs",
  "role": "Staff engineer",
  "topic": "Designing for the long, slow failure",
  "format": "Talk",
  "bio": "Leah builds design systems that survive real teams.",
  "website": "https://example.com",
  "linkedin": "https://linkedin.com/in/leah",
  "status": "SUBMITTED",
  "speakerId": null,
  "createdAt": "2026-11-28T10:00:00.000Z",
  "reviewedAt": null
}
```

`SponsorFormConfig` / `SponsorApplication`:

```json
{
  "eventId": "evt_techfest_2027",
  "enabled": true,
  "headline": "Back the room at TechFest 2027.",
  "description": "Tell us what your team is building and how you would like to show up.",
  "deadline": "2027-02-10T18:29:00.000Z"
}
```

```json
{
  "id": "sponapp_...",
  "eventId": "evt_techfest_2027",
  "company": "Canvas & Co.",
  "contactName": "Nina Shah",
  "email": "nina@canvas.example.com",
  "phone": "+91 98765 43210",
  "website": "https://canvas.example.com",
  "description": "We want to run a hands-on workshop for frontend teams.",
  "budget": "₹1–2 lakh",
  "status": "SUBMITTED",
  "sponsorId": null,
  "createdAt": "2026-11-29T10:00:00.000Z",
  "reviewedAt": null
}
```

`RegistrySummary`:

```json
{
  "registrations": 24,
  "checkedIn": 6,
  "paid": 0,
  "free": 24,
  "pendingPayments": 0,
  "refunded": 0,
  "revenueMinor": 0,
  "currency": "INR",
  "promoRedemptions": 3,
  "promoCodes": [
    {
      "id": "disc_...",
      "code": "SPEAKER10",
      "type": "PERCENT",
      "value": 10,
      "assignedName": "Speaker community",
      "assignedEmail": null,
      "usedCount": 3,
      "maxUses": 100,
      "expiresAt": "2027-02-10T18:29:00.000Z",
      "status": "ACTIVE"
    }
  ],
  "rows": [
    {
      "registrationId": "reg_...",
      "name": "Dev Patel",
      "email": "dev@example.com",
      "ticketNumber": "TF-0001",
      "category": "Student",
      "paymentStatus": "PAID",
      "amountMinor": 49900,
      "currency": "INR",
      "promoCode": "SPEAKER10",
      "registeredAt": "2026-11-02T10:00:00.000Z",
      "checkInStatus": "NOT_CHECKED_IN"
    }
  ]
}
```

`Attendee`:

```json
{
  "registrationId": "reg_techfest_2027_001",
  "name": "Dev Patel",
  "email": "attendee@lomoqo.dev",
  "phone": "+91 98765 43210",
  "institution": "LOMOQO",
  "jobTitle": "Student",
  "category": "Student",
  "registrationStatus": "CONFIRMED",
  "paymentStatus": "FREE",
  "checkInStatus": "NOT_CHECKED_IN",
  "registeredAt": "2026-11-02T10:00:00.000Z",
  "ticketNumber": "TF-0001",
  "ticketId": "tkt_...",
  "answers": { "name": "Dev Patel", "email": "attendee@lomoqo.dev" },
  "notes": [
    {
      "id": "note_...",
      "body": "Needs a quiet room.",
      "author": "Ada Lovelace",
      "createdAt": "2027-02-12T09:50:00.000Z"
    }
  ]
}
```

---

## 7. Data model

Use the reference Prisma schema in `docs/backend/schema.prisma`. Important rules:

- every organisation-owned row carries `organisationId`
- every event row carries `eventId`; derive `organisationId` through `event`
- store money in integer minor units
- store all timestamps in UTC; keep `timezone` separately
- use database transactions for registration → ticket → order/payment → counter updates
- derive counters such as `registeredCount`, `assignedCount`, `tasksTotal`, `tasksDone`, `registeredCount` on workshops
- unique constraints:
  - `users.email`
  - `events.slug`
  - `tickets.ticketNumber`
  - `tickets.qrTokenHash`
  - `registrations(event_id, lower(holder_email))` where status != cancelled (partial unique index)
  - `waitlist_entries(event_id, lower(email))` for active entries
  - `session_registrations(workshop_id, registration_id)`
  - `discount_codes(event_id, code)`
  - one `SpeakerForm` and one `SponsorForm` per event (`event_id` is the primary key)
  - speaker/sponsor application review transitions are idempotent; an approved application may create at most one line-up record
- QR tokens: generate 128+ bits of entropy; store a hash (and an encrypted copy only if the owner must retrieve the token). Never use sequential ticket numbers as scan secrets.
- audit logs are append-only; never expose them for mutation
- soft-delete only where product requires it; prefer status fields for events/registrations

Core relationship summary:

```text
User 1─* OrganisationMember *─1 Organisation
Organisation 1─* Event
Event 1─* Registration 1─0..1 Ticket
Event 1─* TicketType
Order 1─* OrderItem
Order 1─0..1 Payment
Event 1─* WaitlistEntry
Ticket 1─* CheckIn
Registration 1─* AttendeeNote
Event 1─1 SpeakerForm 1─* SpeakerApplication
Event 1─* Speaker / AgendaSession / Workshop
Workshop 1─* SessionRegistration
Event 1─1 SponsorForm 1─* SponsorApplication
Event 1─* SponsorTier / Sponsor
Event 1─* VolunteerShift / Volunteer / VolunteerTask
Event 1─* CertificateTemplate / CertificateIssueJob / Certificate
Event 1─* Communication / BadgePrintJob / RegistrationForm / EventWebsiteConfig / EventSettings
Organisation 1─* EventTemplate / CustomDomain / LocalisationSettings / ApiKey / AuditLog
```

---

## 8. Core workflows and invariants

### 8.1 Event lifecycle

```text
DRAFT → PUBLISHED/REGISTRATION_OPEN → SOLD_OUT → ONGOING → COMPLETED
                                      ↘ CANCELLED
```

- Draft events are invisible to the public.
- Publishing validates name, dates, venue, capacity, and at least one active ticket type or free registration.
- Cancelling notifies confirmed attendees and invalidates tickets; refunds are a separate job.
- `registeredCount` counts non-cancelled registrations, not tickets scanned.

### 8.2 Capacity

Use a transaction and row-level lock or a capacity ledger:

```sql
SELECT capacity, registered_count FROM events WHERE id = $1 FOR UPDATE;
```

Reject when `registered_count >= capacity`. Increment only on confirmed registration; release on cancellation/rejection. Never compute capacity from a cached page value.

### 8.3 Ticket issuing

- Create one ticket per confirmed registration.
- `ticketNumber` is human-readable and may be sequential per event.
- `qrToken` is a random secret; return it to the ticket owner and the scanner only.
- Reissue rotates the QR secret and invalidates the old token.
- Revoke blocks check-in and is audited.

### 8.4 Waitlist

- Join creates a `WAITING` entry with a stable position.
- When a seat opens, a scheduler sends an `OFFERED` entry with `offerExpiresAt`.
- Promotion creates a registration/ticket and sets `PROMOTED`.
- Expired offers release the seat and move to `EXPIRED`.
- The current web app exposes manual promote only; expiry and offer delivery are worker jobs.

### 8.5 Check-in

1. Resolve ticket by token hash/encrypted token.
2. Reject wrong event, revoked, cancelled, used, or closed check-in.
3. Create a `CheckIn` row with `staffUserId`, `accessPoint`, `checkedInAt`, `method` (`SCAN`/`MANUAL`/`OFFLINE`).
4. Set ticket `USED`, registration `ATTENDED`.
5. Return `CheckInResult`; duplicate scans return `ALREADY_CHECKED_IN` idempotently.
6. Update/notify the live summary; polling must reflect new data within 15 seconds.

### 8.6 Offline

`GET /checkin-manifest` should eventually return:

```json
{
  "eventId": "evt_...",
  "version": "2027-02-12.1",
  "generatedAt": "...",
  "expiresAt": "...",
  "status": "READY",
  "tickets": [
    {
      "ticketId": "tkt_...",
      "ticketNumber": "TF-0001",
      "qrTokenHash": "...",
      "holderName": "Dev Patel",
      "ticketType": "Student",
      "status": "ACTIVE"
    }
  ],
  "signature": "<server signature>"
}
```

The current web UI displays only counts and downloads JSON; the mobile scanner needs the full signed manifest. Add `POST /events/:eventId/checkins/offline-batch` when implementing offline sync, with client-generated check-in IDs and idempotency so reconnects cannot double-check.

### 8.7 Payments

The current web app has ticket types/orders/refunds but no checkout UI. When paid checkout ships:

- create an `Order` in `PENDING`
- create a provider payment intent
- confirm only through a signed provider webhook
- issue tickets inside the webhook transaction
- refunds are asynchronous; `Order.status = REFUNDED`, `Payment.status = REFUNDED`
- never trust a client-reported payment success

Provider webhook endpoint (not part of the frontend contract):

```text
POST /webhooks/payments/:provider
```

Verify signatures and store the raw event ID for replay protection.

### 8.8 Email and notifications

On each of these events, enqueue an email/push job and create an in-app notification:

- registration received / confirmed / pending approval
- approval / rejection
- ticket issued / reissued / revoked
- waitlist joined / offered / promoted / expired
- event published / changed / cancelled
- certificate issued
- communication sent
- check-in receipt (optional)

Use a queue with retries and a dead-letter state. Do not send email inside the HTTP request transaction.

### 8.9 Certificates

- `POST /certificates/generate` creates a `QUEUED` job.
- Worker renders a signed PDF per recipient, uploads to object storage, creates `Certificate` rows with a verification token.
- `GET /public/certificates/verify/:token` returns the public certificate projection.
- Revoke invalidates verification; do not delete the record.
- Current web UI has no download action; add a signed `downloadUrl`/`fileUrl` to the certificate response when PDF generation exists.

### 8.10 CSV export and badge printing

- CSV export is a job: `POST /attendees/export` → `202`/`200` job object with `downloadUrl`.
- Store the CSV in object storage with a short-lived signed URL.
- Badge jobs are queued to a printer adapter; expose `QUEUED/PRINTING/COMPLETED/FAILED` and counts.

### 8.11 Speaker and sponsor applications

- The public form endpoints return the event's form config; the demo creates an open default if none exists. Submissions return `409` when the form is closed or past its deadline.
- Submissions are deduplicated by `(event_id, lower(email))` while an application is `SUBMITTED`/`APPROVED`/`INVITED`; a repeat submission returns `409 DUPLICATE_APPLICATION`.
- `approve` creates the `Speaker`/`Sponsor` row and links it from the application in one transaction. Repeating `approve` is idempotent and returns the existing row.
- `invite` is only valid from `APPROVED`; it queues the invite email and sets `INVITED`.
- `decline` preserves the application for audit; it never deletes the row.
- Only approved/confirmed sponsor records are exposed by `GET /public/events/:slug/sponsors`.

### 8.12 Registry and promo codes

- `GET /events/:eventId/registry` is a read-only projection. Derive paid/free/pending/refunded counts from registrations and payments; never store them as independent counters.
- Revenue counts only captured payments, excluding refunds. `amountMinor` on a row is the net amount paid.
- A registration that used a promo code stores `promoCode` on the registration and increments `DiscountCode.usedCount` in the same transaction.
- Promo validation order: code exists for event → `ACTIVE` → not expired → `usedCount < maxUses` → assigned email matches the registrant.
- Assigned codes are emailed to `assignedEmail`; the email job is queued after the code row commits.
- `POST /discounts/volunteers` creates one single-use 100% code per volunteer with an email, skips volunteers who already have one, and returns `{ created, skipped }`.

---

## 9. Background jobs

| Job | Trigger | Notes |
|---|---|---|
| email/push dispatch | queue | retries with backoff |
| certificate generation | API request | PDF + storage + database rows |
| CSV export | API request | signed URL, expiry |
| badge printing | API request | printer integration |
| waitlist offer expiry | cron | release seat, notify next |
| speaker/sponsor invites | API request | send invite email, update application status |
| promo-code delivery | API request | email an assigned code after commit |
| event reminders | cron | before event |
| event status transitions | cron | ongoing/completed |
| domain verification | API/cron | DNS TXT check, TLS provisioning |
| payment reconciliation | cron | provider state vs order |
| idempotency cleanup | cron | TTL 24h |
| refresh-token cleanup | cron | expired/revoked |
| audit retention | cron | policy-based |
| offline manifest refresh | on publish/check-in open | version + signature |

---

## 10. Security and operations

- Enforce authorisation server-side on every route; never rely on hidden sidebar items.
- Validate all request bodies with a schema (Zod/class-validator) and return 422 field errors.
- Rate limits:
  - login/register/OTP: 10/min/IP
  - public registration/waitlist: 10/min/IP/event
  - check-in: 120/min/staff/event
  - general authenticated API: 300/min/user
- Use constant-time comparisons for tokens and provider signatures.
- Store refresh tokens, API keys, QR secrets, and certificate verification tokens hashed where possible.
- CORS allowlist: `https://lomoqo.com`, `https://www.lomoqo.com`, the Vercel preview domain, localhost in development.
- Redact tokens, passwords, payment data, and PII from logs.
- Audit all destructive/privileged actions: publish/cancel, approve/reject, ticket revoke/reissue, refund, certificate revoke, member changes, API key changes, domain changes.
- Health endpoints: `GET /health/live`, `GET /health/ready`.
- Metrics: request latency, error rate, queue depth, check-in throughput, payment webhook failures.
- Provide a staging seed script with the same seeded records the frontend expects (demo organiser/attendee, TechFest 2027, etc.).

---

## 11. Environment variables

```text
NODE_ENV
PORT
API_BASE_URL=https://api.lomoqo.dev/api/v1
WEB_ORIGINS=https://lomoqo.com,https://www.lomoqo.com,http://localhost:5173
DATABASE_URL
REDIS_URL
JWT_ACCESS_SECRET
JWT_REFRESH_SECRET
REFRESH_TOKEN_TTL_DAYS=30
S3_ENDPOINT
S3_REGION
S3_BUCKET
S3_ACCESS_KEY_ID
S3_SECRET_ACCESS_KEY
S3_PUBLIC_BASE_URL
EMAIL_PROVIDER
EMAIL_API_KEY
EMAIL_FROM
PUSH_PROVIDER
PUSH_API_KEY
RAZORPAY_KEY_ID
RAZORPAY_KEY_SECRET
RAZORPAY_WEBHOOK_SECRET
STRIPE_SECRET_KEY
STRIPE_WEBHOOK_SECRET
CERTIFICATE_SIGNING_KEY
OFFLINE_MANIFEST_SIGNING_KEY
SENTRY_DSN
```

Never expose any of these to the Vite client. The web bundle only gets `VITE_API_URL` and public feature flags.

---

## 12. Frontend integration notes

The current web app is wired to an in-browser mock transport at `web/src/api/client.ts`. To use this backend:

1. Replace the mock branch with the real `fetch` transport.
2. Set `VITE_API_URL` to the API base (`…/api/v1`).
3. Keep the existing method/path bodies from `src/modules/**/api.ts`.
4. Keep `Authorization: Bearer`, `Idempotency-Key`, and `X-Request-Id`.
5. Keep raw resources and `{items,total,nextCursor}` list shapes; the frontend is not wrapped in a `data` envelope.
6. Keep 422 `fieldErrors` for forms.
7. Keep the `AccessContext` shape; it drives the sidebar, guards, and action visibility.
8. Add a health check / configuration endpoint for deployment smoke tests.

### 12.1 Staging seed

Port the current demo seed from `src/shared/api/mock/db.ts` into a staging seed script so the web app keeps its demo IDs and links working:

- Users: `usr_ada` (`organiser@lomoqo.dev` / `demo`), `usr_dev` (`attendee@lomoqo.dev` / `demo`)
- Organisation: `org_lomoqo` (`lomoqo-community`)
- Event: `evt_techfest_2027` (`techfest-2027`, TechFest 2027)
- Additional events: Design Systems Live, AI Builders Night, Campus Hack 2027, Founder Roundtable, Indie Music Evening
- Demo check-in tokens: `LOMOQO-TECHFEST-DEV-001`, `LOMOQO-DESIGN-DEV-001`
- Seeded attendee/ticket IDs used by the attendee demo: `tkt_techfest_2027_001`, `tkt_design_live_002`

Production should generate opaque IDs; the UI must not depend on the demo prefixes.

### 12.2 Smoke-test sequence

```bash
API=https://api.staging.lomoqo.dev/api/v1

# public config + discovery
curl "$API/config"
curl "$API/public/events?search=TechFest"

# sign in
curl -X POST "$API/auth/login" \
  -H 'Content-Type: application/json' \
  -d '{"email":"organiser@lomoqo.dev","password":"demo"}'

# authenticated access context
curl "$API/me/access-context" \
  -H "Authorization: Bearer $ACCESS_TOKEN"

# public registration (guest or user token; Idempotency-Key required)
curl -X POST "$API/public/events/techfest-2027/registrations" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"answers":{"name":"Dev Patel","email":"dev@example.com","phone":"+919876543210","jobTitle":"Student"}}'

# public speaker + sponsor applications
curl "$API/public/events/techfest-2027/speaker-form"
curl -X POST "$API/public/events/techfest-2027/speaker-applications" \
  -H 'Content-Type: application/json' \
  -d '{"name":"Nina Shah","email":"nina@example.com","topic":"Designing tools people keep using","format":"Talk"}'
curl -X POST "$API/public/events/techfest-2027/sponsor-applications" \
  -H 'Content-Type: application/json' \
  -d '{"company":"Orbit Works","contactName":"Sam Lee","email":"sam@orbit.example.com","budget":"1-2 lakh"}'

# registry + promo codes
curl "$API/events/evt_techfest_2027/registry" -H "Authorization: Bearer $ACCESS_TOKEN"
curl -X POST "$API/events/evt_techfest_2027/discounts" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"assignedName":"Dev Patel","assignedEmail":"dev@example.com","type":"PERCENT","value":10,"maxUses":1}'

# ticket wallet
curl "$API/me/tickets" -H "Authorization: Bearer $ACCESS_TOKEN"

# check-in
curl -X POST "$API/events/evt_techfest_2027/checkins" \
  -H "Authorization: Bearer $STAFF_TOKEN" \
  -H 'Content-Type: application/json' \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"token":"LOMOQO-TECHFEST-...","accessPoint":"Main Gate"}'
```

For attendance/check-in tests, seed at least one active ticket whose token you control.

---

## 13. Known gaps to close in the backend

These are not in the current mock and need explicit product/backend decisions:

- Paid checkout UI and provider selection (current app mocks paid orders as already paid)
- Email verification and password reset (auth UI does not expose them yet)
- Real PDF certificate rendering and download URLs
- Real printer/badge integration
- Camera QR scanning remains mobile-only; web staff flow uses token entry
- Offline scan queue/sync contract for the mobile scanner
- Waitlist offer expiry and automatic next-in-line promotion
- Member role changes and removal (current UI shows roles, not full editing)
- Selected-attendee email/assign-category actions (current bulk is approve/reject/cancel/export)
- Real custom-domain TLS provisioning
- API-key authentication for third-party integrations (only management UI exists today)
- GDPR/PII export and deletion workflow

---

## 14. Acceptance criteria

- Auth, guest, refresh, logout, and claim flows match `AuthResponse`.
- `GET /me/access-context` returns the exact organisation/event capabilities used by the UI.
- Public discovery, event detail, registration, waitlist, workshop reservation, and certificate verification work without an account.
- Registration is idempotent and capacity-safe under concurrent requests.
- Tickets issue once, revoke/reissue invalidate old QR tokens, and check-in is idempotent.
- Attendee list filters/pagination match the frontend query parameters.
- Every endpoint in the catalog has validation, authorization, and error handling.
- Every privileged mutation writes an audit row.
- Email/push, exports, certificates, and badge jobs run asynchronously and expose status.
- Speaker and sponsor forms are event-scoped, publicly readable when open, and accept duplicate-safe submissions.
- Approving a speaker/sponsor application creates exactly one line-up/partner record; inviting sends an email.
- Agenda drag/drop persists `startAt`, `endAt`, and `track`, and the public board is read-only.
- Registry totals are derived from registrations/payments, promo codes validate atomically, and assigned codes are emailed.
- A staging seed produces the demo records used by the current web app.

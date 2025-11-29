# CORE_DOMAIN.md

This doc defines the **core domain model** for Dialem.

It is the source of truth for:

- What entities exist in our system.
- How they relate to each other.
- What fields they have.

All code (core-api, voice-gateway, dashboard, adapters) must follow this model.

---

## 1. Purpose

The core domain answers:

- What is a Tenant, Property, Call, Action, User?
- How do we represent Knowledge, Actions, and Data in a consistent way?
- How do we store this in Postgres and surface it through APIs?

It is implemented in two places:

- TypeScript types: `packages/domain/src/types.ts`
- Prisma schema: `apps/core-api/prisma/schema.prisma`

**Rule:**  
Do not invent new shapes in individual services. Import these types or mirror them closely.

---

## 2. Position in the Architecture

High-level components:

- `apps/core-api` – business logic + persistence
- `apps/voice-gateway` – telephony + ElevenLabs integration
- `apps/dashboard-web` – UI
- `packages/adapters-*` – email/SMS/PMS/CRM integrations

The **core domain** sits in the middle:

- `packages/domain` defines shared TypeScript types/enums.
- `apps/core-api` stores them in Postgres via Prisma.
- Other apps import types from `packages/domain` and exchange data using these shapes.

If a concept is not in the core domain, treat it as experimental until it is modeled here.

---

## 3. Entities and Relationships

### 3.1 Tenancy and Properties

#### Tenant

Represents a customer organization (management company / owner).

- One `Tenant` → many `Property`
- Used for multi-tenant isolation, user scoping, billing.

Core fields:

- `id`
- `name`
- `createdAt`
- `updatedAt`

#### Property

Represents a single apartment community.

- Belongs to one `Tenant`.
- Key unit of:
  - Agent configuration
  - Routing (phone numbers)
  - Analytics (calls/actions)

Core fields:

- `tenantId`
- `name`
- `slug` (optional, unique)
- Address: `addressLine1`, `addressLine2?`, `city`, `state`, `postalCode`, `timezone`
- Descriptive info:
  - `description?`
  - `officeHoursJson` (JSON: per-day open/close)
  - `petPolicy?`
  - `parkingPolicy?`
- Conversion links:
  - `applicationUrl?`
  - `websiteUrl?`
- Routing emails:
  - `tourEmail?`
  - `maintenanceEmail?`
- Agent flags:
  - `isAgentEnabled` (global switch)
  - `allowScheduleTour`
  - `allowSendApplication`
  - `allowCreateTicket`
- Timestamps: `createdAt`, `updatedAt`

Relations:

- Has many `PhoneNumber`
- Has many `UnitType`
- Has many `Call`
- Has many `Action`

#### PhoneNumber

Represents a phone number attached to a property.

- Used by `voice-gateway` to resolve which property a call belongs to.
- Also used for transfers (front desk, maintenance, emergency).

Core fields:

- `propertyId`
- `type` – enum `PhoneNumberType`:
  - `MAIN`
  - `FRONT_DESK`
  - `MAINTENANCE`
  - `EMERGENCY`
  - `OTHER`
- `e164Number` – canonical format (`+15551234567`), unique
- `isActive`
- Timestamps: `createdAt`, `updatedAt`

#### UnitType

Represents a unit type (not real-time availability, just structure + base pricing).

Core fields:

- `propertyId`
- `name` – e.g. “One Bedroom”
- `code?` – internal code if needed
- `bedrooms` – integer (0 = studio)
- `bathrooms` – float (e.g. `1.5`)
- `sqft?`
- `baseRent?` – decimal, monthly
- `isActive`
- Timestamps: `createdAt`, `updatedAt`

---

### 3.2 Calls, Recordings, Transcripts, Actions

These entities power the **Data** pillar (dashboard, analytics, insights).

#### Call

Represents a single phone call.

Core fields:

- `tenantId`
- `propertyId`
- `externalCallId?` – ID from telephony provider (Twilio, SIP, etc.)
- `direction` – enum `CallDirection`:
  - `INBOUND`
  - `OUTBOUND` (future)
- `status` – enum `CallStatus`:
  - `IN_PROGRESS`
  - `COMPLETED`
  - `FAILED`
- Phone numbers:
  - `fromNumber?` – caller
  - `toNumber?` – dialed number
- Timing:
  - `startedAt`
  - `endedAt?`
- `outcome?` – short text (e.g. `tour_requested`, `info_only`, `no_answer`)
- Timestamps: `createdAt`, `updatedAt`

Relations:

- One `Call` → zero or one `CallRecording`
- One `Call` → zero or one `CallTranscript`
- One `Call` → many `Action`

#### CallRecording

Metadata for audio recording of the call.

Core fields:

- `callId` (unique)
- `provider?` – e.g. `"twilio"`
- `recordingUrl`
- `durationSeconds?`
- Timestamps: `createdAt`, `updatedAt`

#### CallTranscript

Full transcript + derived metadata for a call.

Core fields:

- `callId` (unique)
- `text` – full transcript
- `summary?`
- `primaryIntent?` – e.g. `"schedule_tour"`, `"maintenance"`, `"info"`
- `sentiment?` – e.g. `"positive"`, `"neutral"`, `"negative"`
- `language?` – e.g. `"en"`
- `tags` – JSON object, e.g. `{ "topics": ["parking", "pets"] }`
- Timestamps: `createdAt`, `updatedAt`

#### Action

Represents any “thing we did” for the caller during a call.

Examples:

- Scheduling a tour
- Sending an application link
- Creating a maintenance ticket
- Returning a transfer number

Core fields:

- `callId`
- `propertyId`
- `type` – enum `ActionType`:
  - `CHECK_AVAILABILITY`
  - `SCHEDULE_TOUR`
  - `SEND_APPLICATION`
  - `CREATE_TICKET`
  - `TRANSFER_TO_HUMAN`
  - `TRANSFER_TO_MAINTENANCE`
- `status` – enum `ActionStatus`:
  - `PENDING`
  - `SUCCESS`
  - `FAILED`
- `payload` – JSON input from ElevenLabs tool call (normalized)
- `result?` – JSON output (e.g. email ID, booking info, transfer number)
- `errorMessage?`
- Timestamps: `createdAt`, `updatedAt`

Relations:

- Belongs to a `Call` and a `Property`.

Actions are the backbone of downstream analytics and debugging (what actually happened, not just what was said).

---

### 3.3 Users (Dashboard)

#### User

Represents a property manager / staff user who logs into the dashboard.

Core fields:

- `tenantId`
- `email` (unique)
- `name?`
- `role` – enum `UserRole`:
  - `OWNER` – full control, including billing
  - `ADMIN` – manage properties, users, agent config
  - `MANAGER` – manage config + view analytics
  - `VIEWER` – read-only access
- `isActive`
- Timestamps: `createdAt`, `updatedAt`

Relations:

- Belongs to a `Tenant`.

Auth/identity provider details (OAuth, passwords, SSO) are layered on top of this model.

---

## 4. Implementation Mapping

### 4.1 TypeScript (`packages/domain`)

- All domain types/enums live in `packages/domain/src/types.ts`.
- Services (`core-api`, `voice-gateway`, `dashboard-web`) should:
  - Import these types.
  - Derive DTOs from them (e.g. API response shapes) rather than redefining.

If a new domain concept is needed (e.g. BillingAccount, NotificationSettings), add it here first.

### 4.2 Prisma (`apps/core-api/prisma/schema.prisma`)

- The Prisma schema mirrors the domain entities:
  - `Tenant`, `Property`, `PhoneNumber`, `UnitType`
  - `Call`, `CallRecording`, `CallTranscript`, `Action`
  - `User`
  - Enums: `PhoneNumberType`, `CallStatus`, `CallDirection`, `ActionType`, `ActionStatus`, `UserRole`
- `core-api` uses Prisma client to implement repositories/services based on this schema.

If you change the domain types, update Prisma schema accordingly and run migrations.

---

## 5. Rules for Using the Core Domain (Cursor + Humans)

- Do not create new domain enums/entities in feature modules without adding them here.
- Do not add random fields to API responses that do not exist in the domain model.
- If you need a new field:
  - Add it to:
    - `packages/domain` types
    - `schema.prisma`
  - Run migration
  - Then use it in code.

The goal is **one shared mental model** of Dialem across all services and tools. If the core domain is clean, everything built on top will be easier to reason about, test, and evolve.

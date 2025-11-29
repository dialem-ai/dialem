# Dialem Architecture

This document is the high-level source of truth for how Dialem is structured.  
It is written for humans and AI tools (Cursor, Claude) that work on this repo.

---

## 1. Purpose & Scope

Dialem provides 24/7 voice agents for residential real estate (apartments) that:

- Answer calls on existing property phone numbers.
- Use an AI agent (via ElevenLabs) to talk to callers.
- Perform useful actions (tours, applications, maintenance, transfers).
- Store calls, transcripts, and actions for analytics and insights.

Out of scope for this document (for now):

- Customer-facing dashboard UI.
- Detailed PMS integrations (Yardi/Propexo).
- Full infra/SRE runbooks.

We assume a single monorepo with at least:

- `apps/voice-gateway/` – telephony + ElevenLabs integration.
- `apps/core-api/` – main backend (knowledge, actions, calls, data).
- `packages/domain/` – shared types.
- `packages/adapters-*` – email/SMS/PMS adapters.

---

## 2. System Overview

### 2.1 Product Pillars

Dialem is built around three pillars:

- **Knowledge**  
  Structured property data:
  - Hours, address, directions.
  - Pet policy, parking rules.
  - Unit types and base pricing (static at first).
  - Application links.
  - Escalation numbers (front desk, maintenance, emergency).

- **Actions**  
  Things the agent can do during a call:
  - Schedule tours.
  - Send application links via email/SMS.
  - Create maintenance tickets.
  - Transfer calls to humans (front desk / maintenance).
  - Provide static “check availability” info.

- **Data**  
  Data we store for the property and for Dialem:
  - Call metadata.
  - Call recordings (URLs).
  - Transcripts, summaries, simple tags.
  - Basis for analytics and insights.

### 2.2 High-Level Flow

At a high level, the system looks like this:

Caller → Telephony provider (SIP/Twilio-like) → **Voice Gateway** → **ElevenLabs Agent Runtime**  
ElevenLabs tools → **Core API** → DB, email/SMS, (future) PMS/CRM.

Important boundary:

- **ElevenLabs** handles:
  - Real-time audio (STT/TTS).
  - LLM / conversation logic.
  - Tool-calling.
- **Dialem** handles:
  - Property configuration and knowledge.
  - Tool implementations (actions).
  - Call records, transcripts, and analytics.
  - Integrations (email/SMS/PMS/CRM).

We **do not** build our own LLM/STT/TTS or agent loop.

---

## 3. Components

### 3.1 ElevenLabs Agent Runtime (External)

This is an external managed service (not in our repo) that:

- Receives audio from the caller (via Voice Gateway).
- Converts speech ↔ text.
- Runs the conversational agent using an LLM.
- Calls tools (HTTP endpoints we expose) when it needs to:
  - Schedule a tour.
  - Send an application.
  - Create a ticket.
  - Fetch property context (if we expose it as a tool).
- Streams synthesized speech back to the caller.

We treat ElevenLabs as a black box that:

- Sends/receives audio to/from Voice Gateway.
- Sends HTTP requests to Core API tool endpoints.

### 3.2 Voice Gateway (`apps/voice-gateway`)

The Voice Gateway is a thin service that sits between the phone network and ElevenLabs.

Responsibilities:

- Handle inbound SIP/Twilio webhooks from the telephony provider.
- Map incoming phone number → property ID (via Core API).
- Establish and manage ElevenLabs call sessions.
- Stream audio between telephony provider and ElevenLabs.
- Manage call lifecycle events:
  - On call start: tell Core API to create a `Call` record.
  - On call end: tell Core API to update call status and recording info.
- Handle call transfers:
  - Receive target numbers from Core API (front desk, maintenance, emergency).
  - Ask telephony provider to perform the transfer.

Non-responsibilities:

- No business logic about pricing, availability, tours, or maintenance rules.
- No LLM logic, no STT/TTS, no PMS/CRM calls.

### 3.3 Core API (`apps/core-api`)

The Core API is the main backend service. It is stateless and backed by a relational database (e.g. Postgres).

Responsibilities:

1. **Tenant / Property / Phone Mapping**
   - Manage tenants (customers) and their properties.
   - Store property configuration:
     - Address, hours, pet policy, parking policy.
     - Application URL(s).
     - Phone numbers for main line, maintenance, emergency.
   - Map dialed phone numbers to the correct property.

2. **Knowledge Service**
   - Store structured property context in DB.
   - Build a context blob for each property:
     - Basic info + policies + unit types + base pricing.
   - Expose endpoints like:
     - `GET /properties/:id/context` (for internal use and/or as an ElevenLabs tool).
   - This service **does not** run an LLM; it only returns structured data.

3. **Action Framework**
   - Define an `ActionType` enum, e.g.:
     - `CHECK_AVAILABILITY`
     - `SCHEDULE_TOUR`
     - `SEND_APPLICATION`
     - `CREATE_TICKET`
     - `TRANSFER_TO_HUMAN`
     - `TRANSFER_TO_MAINTENANCE`
   - For each action type, provide an `ActionHandler` that:
     - Validates input.
     - Performs side effects (send email/SMS, return transfer number, etc.).
     - Logs an `Action` record in the DB.

   v0 implementations (no PMS yet):

   - `CHECK_AVAILABILITY`
     - Reads static unit data and returns high-level availability/price info.
   - `SCHEDULE_TOUR`
     - Sends a tour request email to the property’s configured inbox.
   - `SEND_APPLICATION`
     - Looks up the application URL from property config.
     - Sends email/SMS to the caller with the link.
   - `CREATE_TICKET`
     - Sends a structured maintenance email to the property’s maintenance inbox.
   - `TRANSFER_TO_HUMAN` / `TRANSFER_TO_MAINTENANCE`
     - Return the correct phone number to the Voice Gateway.

4. **Calls & Transcripts**
   - Maintain `Call` records:
     - propertyId, tenantId, callerNumber, start/end timestamps, status, outcome.
   - Maintain `CallRecording` records:
     - callId, recordingUrl, duration.
   - Maintain `CallTranscript` records:
     - callId, full text, summary, primary intent, tags (JSON).
   - Provide endpoints for Voice Gateway (or background jobs):
     - Create/update calls.
     - Store recording info.
     - Store transcripts and derived fields.

5. **Integrations Layer (Adapters)**
   - **Email adapter**:
     - Send tour requests, maintenance tickets, application links.
   - **SMS adapter** (optional v0):
     - Send application links / confirmations as SMS.
   - **PMS adapter (design only now)**:
     - `PmsAdapter` interface with methods like:
       - `getAvailability`
       - `createWorkOrder`
     - Current implementation: `NoPmsAdapter`:
       - Uses static data and emails instead of real PMS APIs.
     - Future: `YardiAdapter` / `PropexoAdapter` implementing same interface.
   - **CRM adapter (future)**:
     - For logging calls and leads into CRM systems.

---

## 4. Data Model Overview

Conceptual entities (implemented in DB and shared `packages/domain` types):

- **Tenant**
  - `id`, `name`
  - Has many `Property`.

- **Property**
  - `id`, `tenantId`, `name`, `address`, `officeHours`, `petPolicy`, `parkingPolicy`, `applicationUrl`, etc.
  - Has many `PhoneNumber`, `UnitType`, `Call`.

- **PhoneNumber**
  - `id`, `propertyId`, `number`, `type` (main/frontdesk/maintenance/emergency).

- **UnitType**
  - `id`, `propertyId`, `name`, `beds`, `baths`, `sqft`, `baseRent`.

- **Call**
  - `id`, `propertyId`, `tenantId`, `callerNumber`, `startedAt`, `endedAt`, `status`, `outcome`.
  - Has zero/one `CallRecording`.
  - Has zero/one `CallTranscript`.
  - Has many `Action`.

- **CallRecording**
  - `id`, `callId`, `recordingUrl`, `durationSeconds`.

- **CallTranscript**
  - `id`, `callId`, `text`, `summary`, `primaryIntent`, `tags` (JSON).

- **Action**
  - `id`, `callId`, `propertyId`, `type` (`ActionType`), `payload` (JSON), `result` (JSON), `status`, `createdAt`.

---

## 5. Key Flows

### 5.1 Inbound Call

1. Caller dials a property’s existing phone number.
2. Telephony provider forwards call to Voice Gateway (SIP/webhook).
3. Voice Gateway:
   - Resolves property via Core API.
   - Creates a `Call` in Core API (status: `in_progress`).
   - Starts an ElevenLabs agent session and streams audio.
4. ElevenLabs agent talks with the caller:
   - Uses its prompt/knowledge (possibly calling `GET /properties/:id/context` as a tool).
   - When it needs to do work, it calls an action tool (HTTP) on Core API.
5. Core API executes the action handler, logs an `Action`, and returns a structured result.
6. ElevenLabs uses the result to continue the conversation.
7. When the call ends:
   - Telephony provider finalizes recording.
   - Voice Gateway updates the `Call` status in Core API.
   - Recording URL is sent to Core API.
   - Transcript is generated (by ElevenLabs or another ASR) and sent to Core API.
8. Core API stores `CallRecording` + `CallTranscript`.

### 5.2 Schedule Tour (v0, email-based)

1. Caller asks for a tour.
2. ElevenLabs agent gathers date/time preferences and contact info.
3. Agent calls the `SCHEDULE_TOUR` tool with these details.
4. Core API:
   - Validates payload.
   - Uses property config to find tour inbox email.
   - Sends a standardized tour request email.
   - Logs an `Action` record.
5. Core API returns success to ElevenLabs.
6. ElevenLabs confirms to the caller that the property will follow up.

### 5.3 Maintenance Ticket (v0, email-based)

1. Caller reports a maintenance issue.
2. ElevenLabs agent collects unit number, description, urgency, and contact info.
3. Agent calls the `CREATE_TICKET` tool.
4. Core API:
   - Validates payload.
   - Uses property config to find maintenance inbox email.
   - Sends a structured maintenance email.
   - Logs an `Action` record.
5. ElevenLabs informs the caller that the request was sent to maintenance.

### 5.4 Emergency Escalation + Transfer

1. ElevenLabs agent detects an emergency (based on prompt logic).
2. Agent:
   - Advises caller to hang up and dial 911 for life-threatening issues.
   - Calls an emergency escalation tool:
     - Core API returns the property’s emergency number.
3. Voice Gateway:
   - Transfers the call to that emergency contact via telephony provider.

---

## 6. External Dependencies

- **Telephony Provider (SIP/Twilio-like)**
  - Inbound call routing and call control.
  - Recording and webhooks.

- **ElevenLabs**
  - Real-time voice + agent runtime (LLM, STT/TTS, tool-calling).

- **Email Provider**
  - Sending tour requests, maintenance tickets, and application links.

- **SMS Provider (optional v0)**
  - Sending application links / confirmations via SMS.

- **Database**
  - Postgres (or similar) for all entities in the data model.

---

## 7. Implementation Notes (Current Plan)

- Language: TypeScript.
- HTTP servers: Node.js + Express/Fastify.
- DB access: Prisma or Drizzle (relational, strongly typed).
- Services are stateless; all persistent state is in the DB or external stores.
- Both `voice-gateway` and `core-api` should be horizontally scalable.

---

## 8. Roadmap & Non-Goals (Now vs Later)

Implemented / designed now:

- Inbound call handling, call lifecycle, recording metadata.
- Property/tenant/phone mapping and knowledge storage.
- Email-based actions: schedule tour, send application, create maintenance ticket.
- Call + transcript storage and basic tagging.
- PMS adapter interface (`PmsAdapter`) with `NoPmsAdapter`.

Future (not yet implemented):

- Real PMS integrations (Yardi/Propexo) via adapter implementations.
- CRM integrations for logging calls and leads.
- Customer-facing dashboard for calls, transcripts, and analytics.
- Advanced insights (semantic search, sentiment analysis, insight chatbot).
- Outbound calling and follow-up sequences (rent reminders, lead re-engagement).

All future work should align with these component boundaries and data model, rather than introducing new “agent brains” or duplicating ElevenLabs functionality.

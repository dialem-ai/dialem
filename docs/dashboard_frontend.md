# dashboard_frontend.md

This doc describes the **customer-facing dashboard** for Dialem.  
Goal: give property managers a simple way to (1) control the agent and (2) learn from calls.

The dashboard is organized into five main sections:

1. Home
2. Conversations
3. Agent Configuration
4. Insights & Analytics
5. Settings & Admin

Assume:
- Data comes from `core-api` (calls, transcripts, actions, property config, users, billing).
- Dashboard is a web app (e.g. React/Next) talking to `core-api` via REST/JSON.

---

## 1. Home (Overview)

**Purpose:** Fast answer to “Is the agent working and is it helping?”

**Key elements:**

- **Time range selector**
  - Default: last 7 days. Options: today, last 7/30 days, custom.

- **KPIs**
  - Total calls.
  - Calls handled by agent vs forwarded to humans.
  - Tours scheduled.
  - Applications sent.
  - Maintenance tickets created.
  - (Optional) Calls answered outside office hours.

- **Highlights / Alerts**
  - List of recent “problem” calls:
    - Calls flagged as “poor quality” or “needs review”.
    - Emergency calls detected in the period.
  - Simple “system status” snippet:
    - Agent status (on/off) per property.
    - Basic health info (e.g. backend reachable).

Data sources:
- Aggregated stats from `core-api` (calls + actions).
- Flags from transcripts/QA logic.

---

## 2. Conversations

**Purpose:** Let users review individual calls (what actually happened).

### 2.1 Call List

- Filters:
  - Date range.
  - Property.
  - Intent/type (tour, maintenance, info, other).
  - Outcome (success/failure/needs follow-up).

- Columns (per row):
  - Call timestamp.
  - Property name.
  - Caller number (masked if needed).
  - Duration.
  - Primary intent (tour/maintenance/info/etc).
  - Outcome (e.g. “tour requested”, “ticket created”, “info only”).
  - Quick action: “Open details”.

### 2.2 Call Detail View

For a selected call, show:

- Basic info:
  - Call time, duration.
  - Property, caller number (if allowed).
  - Outcome and intent tags.

- **Playback & transcript:**
  - Audio player for recording.
  - Full transcript (scrollable).
  - Optional: highlight text as audio plays.

- **Actions taken:**
  - List of actions during the call:
    - Tour scheduled (with requested time).
    - Application link sent (channel: email/SMS).
    - Maintenance ticket created (issue summary).
  - Status (success / error).

- **Flags / notes (future):**
  - Sentiment or “needs review” tag.
  - Internal notes (optional).

Data sources:
- `Call`, `CallRecording`, `CallTranscript`, `Action` entities from `core-api`.

---

## 3. Agent Configuration

**Purpose:** Give properties control over what the agent knows and can do, without editing prompts.

Configuration is mostly **per property**. UI should allow switching between properties (e.g. dropdown).

### 3.1 Property Basics

Fields:
- Name.
- Address.
- Short description (for agent context).
- Office hours (week schedule).
- Website URL.
- Application link URL.

### 3.2 Policies & Info (Knowledge)

Fields:
- Pet policy (free-text).
- Parking rules (free-text).
- Amenities highlights (short bullet list or text).
- Current specials / promos.
- Optional FAQs (question + answer pairs).

These fields map directly to the property context the agent uses.

### 3.3 Routing & Escalation

Fields:
- Main phone number (read-only if managed by telephony/SIP).
- Front desk number.
- Maintenance number.
- Emergency number.
- Routing toggles (simple switches):
  - “Forward all emergency calls to emergency number.”
  - “Forward calls during office hours to front desk if agent is off.”

### 3.4 Agent Behavior

Simple controls (no prompt editing):

- Feature toggles:
  - “Allow agent to schedule tours.”
  - “Allow agent to send application links.”
  - “Allow agent to create maintenance tickets.”
- Agent status:
  - On / Off per property (off → calls go to legacy flow/humans/voicemail).

Data sources:
- Property config, phone config, and feature flags in `core-api`.

---

## 4. Insights & Analytics

**Purpose:** Show trends and surface insights, not just raw logs.

### 4.1 Trends

Charts/metrics:

- Call volume over time (by day/week), filterable by property.
- Breakdown by intent:
  - % tours, % maintenance, % info, % other.
- Calls by time of day:
  - Show peaks and after-hours load.

### 4.2 Performance Metrics

- Tour conversion:
  - % of lead-oriented calls that resulted in a tour scheduled.
- Application follow-through (future when data available).
- Maintenance:
  - Number of tickets created.
  - Optional: repeat callers for same unit/issue.

### 4.3 Topics & Pain Points

- Top topics from transcripts:
  - e.g. parking, pets, occupancy limits, specific unit types.
- Potential “missed opportunities”:
  - E.g. calls asking about triple-occupancy rooms when they’re always unavailable.
- Simple search box:
  - Search transcripts by keyword (basic search v1, semantic search later).

### 4.4 Insights Chatbot (future)

- Text box where managers can ask:
  - “What are people asking about most in the last 30 days?”
  - “How many calls were about triple occupancy rooms in the last 6 months?”
- Backend uses transcripts + analytics to answer.

Data sources:
- Aggregated stats and transcript-derived tags from `core-api`.

---

## 5. Settings & Admin

**Purpose:** Manage people, usage, and global settings.

### 5.1 Team Management

- List of users for the tenant.
- Invite user by email.
- Roles:
  - Admin – full access to config and billing.
  - Manager – manage agent config and view analytics, no billing.
  - Viewer – read-only access to conversations and analytics.
- Ability to disable users.

### 5.2 Billing & Usage

- Current plan info.
- Usage summary:
  - Calls and minutes per period.
  - Number of properties enabled.
- Invoices:
  - List of past invoices with amount and date.
- Payment info (if handled inside app).

### 5.3 Notifications & Data Policies

- Notification settings:
  - Email/SMS alerts for:
    - Emergency calls.
    - High error / failed-call rate.
    - Call quality issues (if implemented).
- Data retention:
  - Simple options for how long to keep:
    - Call recordings.
    - Transcripts.
  - Example presets: 6 / 12 / 24 months.

Data sources:
- User accounts, roles, billing/usage endpoints, settings stored in `core-api` or billing provider.

---

## Summary

The dashboard should:

- **Home:** Show if the agent is working and delivering value.
- **Conversations:** Let managers audit individual calls (replay + transcript).
- **Agent Configuration:** Let them change what the agent knows and can do without touching prompts.
- **Insights & Analytics:** Show trends and surface actionable insights from call data.
- **Settings & Admin:** Control users, billing, notifications, and retention.

All frontend implementation should rely on `core-api` for data and configuration, and should not duplicate backend logic.

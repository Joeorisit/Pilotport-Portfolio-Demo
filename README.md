# PilotPort

**Digital dispatch platform for bar pilot associations**

---

## Overview

PilotPort is a web-based dispatch management system built for bar pilot associations. It replaces manual coordination workflows with a structured, real-time platform that connects vessel agents and captains, dispatchers, and licensed bar pilots throughout the full lifecycle of a pilotage job.

Agents and captains submit vessel ETAs and service requests. Dispatchers review incoming jobs, confirm required services, assign on-call pilots, and manage delays or cancellations. Pilots receive job assignments, accept or decline, and log job completions. Admins manage user accounts and maintain the pilot roster and on-call schedule.

The platform is designed for the specific operational rhythms of a bar pilots association — advance notice windows, service confirmations, on-call rotations, and a clear chain of custody for each job from initial ETA to completion.

---

## User Roles

| Role | Description |
|------|-------------|
| **Requestor** (Captains / Agents) | Submits vessel ETAs and service requests. Can revise ETAs with appropriate advance notice. Receives status updates as jobs progress through dispatch. |
| **Dispatcher** | Reviews incoming job requests, confirms or overrides required services (dock, tugs, line handlers), assigns pilots, and manages the on-call schedule. Handles delays and cancellations. |
| **Pilot** | Receives job assignments, accepts or declines, marks jobs as dispatched and complete. Views personal job history and logs. |
| **Admin** | Manages user accounts, sends email invites, maintains pilot roster, and has full visibility across all jobs and schedules. |

---

## Key Features

### ETA Submission & Revision
- Requestors submit vessel ETAs through a structured form
- Advance notice rules enforced on ETA revisions to protect dispatch planning
- Requestors can view the full status history of their submitted jobs

### Services Confirmation
- Default services (dock, tugs, line handlers) configured per job type
- Dispatchers can confirm or override services on a per-job basis before assignment

### Pilot Assignment & On-Call Scheduling
- Dispatchers maintain a pilot on-call schedule
- Pilots are assigned to jobs from the on-call roster
- Dispatchers can add notes to job assignments

### Payment Flow
- Job records structured for payment integration
- Stripe integration ready (coming soon)

### Pilot Job Workflow
Jobs move through a defined status progression:

```
Submitted → Confirmed → Accepted → Dispatched → Completed
                     ↓
                  Declined (reassignment required)
                     ↓
             Cancelled / Delayed (with notifications)
```

### Cancel & Delay Management
- Dispatchers can mark jobs as cancelled or delayed
- Status changes trigger in-app and email notifications to relevant parties

### Pilot Logs & CSV Export
- Pilots and admins can view full job history
- Logs exportable to CSV for record-keeping and billing

### Email Invites
- Admins invite new users via email using Resend (routed through Supabase SMTP)
- Invite links route new users through a role-appropriate onboarding flow

### Real-Time Updates
- Supabase Realtime subscriptions keep job status, assignments, and schedules live across all connected sessions without manual refresh

### Dark Mode
- Full dark mode support across the entire application

### SMS Notifications
- Twilio integration ready for SMS alerts to pilots and requestors (coming soon)

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| **Backend** | Supabase (Postgres, Auth, Edge Functions, Realtime) |
| **Email** | Resend via Supabase SMTP |
| **Deployment** | Vercel |
| **Payments** | Stripe *(coming soon)* |
| **SMS** | Twilio *(coming soon)* |
| **Calendar** | Google Calendar *(coming soon)* |

---

## Local Development

### Prerequisites

- Node.js 18+
- npm

### Setup

```bash
# Clone the repository
git clone <repo-url>
cd pilotport

# Install dependencies
npm install

# Create environment file
cp .env.example .env.local
```

Edit `.env.local` and add your Supabase project credentials:

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
```

### Run the development server

```bash
npm run dev
```

The app will be available at `http://localhost:8080`.

---

## Database Migrations

All migrations are in `supabase/migrations/`. Run them **in order** using the Supabase SQL Editor in your project dashboard, or via the Supabase CLI.

| File | Description |
|------|-------------|
| `20260218000000_initial_schema.sql` | Creates all core tables: jobs, profiles, services, and Row Level Security policies |
| `20260218000001_demo_seed.sql` | Seeds demo user accounts and sample job data for each role |
| `20260219000000_services_confirmed_overrides.sql` | Adds per-job service confirmation override fields (dock, tugs, line handlers) |
| `20260220000000_on_call_schedules.sql` | Creates the pilot on-call schedule table and associated policies |
| `20260220000001_realtime.sql` | Enables Supabase Realtime on jobs, schedules, and related tables |
| `20260220000002_add_accepted_status.sql` | Adds `accepted` as a valid job status in the dispatch workflow |
| `20260220000003_pilot_rls_update.sql` | Updates Row Level Security policies to refine pilot data access |
| `20260220000004_add_cancelled_delayed_status.sql` | Adds `cancelled` and `delayed` statuses with dispatcher note support |
| `20260220000005_add_dispatcher_note.sql` | Adds a dispatcher note field to job records |

---

## Deployment

### Frontend — Vercel

The frontend deploys automatically on every push to `main` via Vercel's GitHub integration.

Add the following environment variables in the Vercel project dashboard under **Settings → Environment Variables**:

```
VITE_SUPABASE_URL
VITE_SUPABASE_ANON_KEY
```

### Supabase Edge Functions

Deploy the invite function with:

```bash
npx supabase functions deploy invite-user --no-verify-jwt
```

Additional environment variables required in the Supabase Edge Functions dashboard:

```
RESEND_API_KEY
SUPABASE_SERVICE_ROLE_KEY
```

---

## Demo Access

Demo accounts are available for all four roles — Requestor, Dispatcher, Pilot, and Admin. All demo accounts use the password `demo1234`.

---

## Roadmap

- [ ] Stripe payment processing for pilotage fees
- [ ] Twilio SMS notifications for pilots and requestors
- [ ] Google Calendar sync for on-call schedules
- [ ] Custom domain
- [ ] Mobile app (future)

---

*PilotPort is a portfolio project demonstrating a full-stack dispatch management platform for bar pilot associations.*

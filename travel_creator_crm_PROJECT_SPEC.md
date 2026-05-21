# Creator-First Travel CRM + Booking Funnel
<!--
Purpose:
This markdown file is meant to be dropped into Cursor so an AI coding agent can build the app end-to-end.

How to use in Cursor:
1. Put this file at the root of your repo as `PROJECT_SPEC.md`.
2. Ask Cursor to implement the project section by section.
3. Build the MVP first. Do not start with every integration.
4. Use the "Manual Build Notes" and "Debug Notes" when AI-generated code breaks.

Important product philosophy:
This is NOT a generic CRM.
This is a creator-first, guide-first operating system for solo travel influencers, retreat hosts, mountain guides, surf coaches, and experience-based creators who sell trips directly to their audience.

Core business idea:
Take people from social media attention -> lead capture -> nurture -> trip inquiry -> booking -> payment -> customer relationship.

The goal is to help creators own the customer relationship instead of depending entirely on DMs, marketplaces, or third-party tour platforms.
-->

---

## 1. Product Summary

Build a web application that helps travel influencers, adventure guides, and solo operators manage:

- leads from Instagram, TikTok, YouTube, WhatsApp, and email
- landing pages for trips / retreats / experiences
- inquiries and bookings
- customer communication
- payments and deposits
- follow-ups and repeat trip marketing

This product should feel like a mix of:

- lightweight CRM
- booking funnel builder
- payments dashboard
- communication inbox
- social lead capture tool

### Positioning

**For:** solo guides, travel influencers, retreat hosts, niche travel operators, adventure creators

**Not for:** large enterprise travel agencies, corporate TMCs, complicated OTA inventory management

### Why it matters

Right now many creators use a messy stack:
- Instagram DMs
- WhatsApp
- Google Sheets
- Calendly
- Stripe links
- email threads
- Typeform or Google Forms
- random notes

This app replaces that fragmented flow with one connected system.

---

## 2. MVP Outcome

The MVP should let a creator:

1. create a profile and organization
2. create one or more trips / experiences
3. publish a landing page for each trip
4. capture leads from forms and social links
5. manage leads in a CRM pipeline
6. send or log follow-up messages
7. accept deposits or full payments
8. convert leads into bookings
9. manage participant status
10. see revenue, lead source, and conversion metrics

### MVP Success Criteria

The MVP is successful if a solo guide can:
- send an Instagram bio link to a trip page
- receive inquiries from that page
- track each inquiry in a pipeline
- collect a deposit
- confirm the booking
- manually message the traveler
- see all of it inside one dashboard

---

## 3. Recommended Tech Stack

<!--
Keep the first version boring and reliable.
Avoid premature complexity.
Do NOT start with microservices.
Do NOT overbuild event-driven architecture until the core funnel works.
-->

### Frontend
- Next.js (App Router)
- TypeScript
- Tailwind CSS
- shadcn/ui

### Backend
- Next.js server actions and route handlers OR a separate Node API if needed later
- TypeScript
- Prisma ORM

### Database
- PostgreSQL (Supabase Postgres or Neon)

### Auth
- Supabase Auth or Clerk
- Email/password + magic links
- Later: Google sign-in

### File Storage
- Supabase Storage or S3-compatible storage

### Payments
- Stripe
- Support deposit payments and full payments
- Later: subscriptions for creator billing

### Messaging / Communication
- Resend or Postmark for email
- Twilio or WhatsApp Business API provider for WhatsApp
- Later: inbox sync integrations

### Scheduling / Jobs
- Upstash Redis + QStash or a cron scheduler
- Needed for reminders, abandoned inquiry follow-ups, payment reminders

### Hosting
- Preferred: deploy first on a simple platform like Vercel for stability
- Later: adapt for **Subversail** deployment if you prefer that platform
- Keep infrastructure platform-agnostic

### Analytics
- PostHog
- Track lead sources, conversion funnels, booking conversion

---

## 4. Suggested Product Modules

### Module A: Authentication + Organization Setup
Users can:
- sign up
- create a creator profile
- create a brand / guide business
- set payout / payment details
- define business type

### Module B: CRM
Users can:
- view leads
- filter by trip, status, source, date
- update status
- assign notes
- log communication

Pipeline stages:
- new lead
- contacted
- qualified
- deposit pending
- booked
- completed
- lost / inactive

### Module C: Trip / Experience Builder
Users can create:
- trip title
- location
- dates
- price
- deposit amount
- capacity
- itinerary summary
- images
- FAQ
- included / excluded items
- guide notes

### Module D: Public Landing Pages
Each trip gets a public page with:
- images
- overview
- dates
- pricing
- FAQs
- inquiry form
- booking CTA
- deposit CTA
- WhatsApp CTA

### Module E: Inquiry + Booking Flow
Public visitors can:
- submit inquiry form
- request more info
- reserve a spot
- pay deposit
- receive confirmation email

### Module F: Communication Log
Track:
- emails sent
- WhatsApp messages sent
- manual notes
- social source
- follow-up tasks

### Module G: Revenue Dashboard
Show:
- total leads
- qualified leads
- bookings
- deposits collected
- revenue by trip
- conversion by source

---

## 5. Core User Types

### 1. Creator / Guide
Primary user.
They manage trips, leads, and bookings.

### 2. Team Member (later)
An assistant or coordinator.

### 3. Traveler / Customer
The end customer who visits the landing page and books.

---

## 6. Core User Stories

### Creator Stories
- As a guide, I want to create a trip page quickly so I can sell directly from social media.
- As a guide, I want to collect inquiries in one place so I stop losing leads in DMs.
- As a guide, I want to see who paid a deposit so I can confirm bookings faster.
- As a guide, I want follow-up reminders so warm leads do not go cold.
- As a guide, I want to know which channel drives bookings so I can focus my marketing.

### Traveler Stories
- As a traveler, I want to see trip details clearly before I book.
- As a traveler, I want to ask questions without a confusing process.
- As a traveler, I want to reserve a spot with a deposit.
- As a traveler, I want confirmation and next steps immediately after paying.

---

## 7. Information Architecture

### Authenticated App
- Dashboard
- Leads
- Pipeline
- Trips
- Landing Pages
- Bookings
- Payments
- Contacts
- Communication
- Analytics
- Settings
- Integrations

### Public Pages
- Home / marketing site
- creator public profile
- trip landing page
- booking page
- inquiry form
- thank-you / confirmation page

---

## 8. Database Schema (Initial Draft)

<!--
This schema is intentionally practical, not perfect.
You can normalize further later.
Build for working software first.
-->

### `users`
- id
- email
- full_name
- avatar_url
- created_at
- updated_at

### `organizations`
- id
- owner_user_id
- name
- slug
- business_type
- bio
- logo_url
- website
- default_currency
- created_at
- updated_at

### `organization_members`
- id
- organization_id
- user_id
- role
- created_at

### `trips`
- id
- organization_id
- slug
- title
- short_description
- full_description
- location_name
- country
- start_date
- end_date
- capacity
- price_total
- deposit_amount
- currency
- status (`draft`, `published`, `sold_out`, `archived`)
- featured_image_url
- created_at
- updated_at

### `trip_faqs`
- id
- trip_id
- question
- answer
- sort_order

### `trip_media`
- id
- trip_id
- media_url
- alt_text
- sort_order

### `contacts`
- id
- organization_id
- first_name
- last_name
- email
- phone
- instagram_handle
- whatsapp_number
- country
- notes
- created_at
- updated_at

### `leads`
- id
- organization_id
- contact_id
- trip_id nullable
- source (`instagram`, `tiktok`, `youtube`, `website`, `whatsapp`, `email`, `manual`, `other`)
- status (`new`, `contacted`, `qualified`, `deposit_pending`, `booked`, `completed`, `lost`)
- score nullable
- interest_level nullable
- last_contacted_at nullable
- next_follow_up_at nullable
- utm_source nullable
- utm_medium nullable
- utm_campaign nullable
- referrer_url nullable
- created_at
- updated_at

### `lead_notes`
- id
- lead_id
- author_user_id
- body
- created_at

### `communications`
- id
- organization_id
- contact_id nullable
- lead_id nullable
- booking_id nullable
- channel (`email`, `whatsapp`, `sms`, `manual_note`, `social_dm`, `system`)
- direction (`inbound`, `outbound`, `internal`)
- subject nullable
- body
- external_message_id nullable
- sent_at nullable
- delivered_at nullable
- created_at

### `bookings`
- id
- organization_id
- trip_id
- contact_id
- lead_id nullable
- booking_status (`pending`, `deposit_paid`, `confirmed`, `cancelled`, `completed`, `refunded`)
- quantity default 1
- total_amount
- deposit_amount
- balance_due_amount
- currency
- booked_at nullable
- confirmed_at nullable
- cancelled_at nullable
- created_at
- updated_at

### `payments`
- id
- organization_id
- booking_id
- stripe_payment_intent_id nullable
- stripe_checkout_session_id nullable
- amount
- currency
- payment_type (`deposit`, `balance`, `full`, `refund`)
- payment_status (`pending`, `succeeded`, `failed`, `refunded`)
- paid_at nullable
- created_at
- updated_at

### `landing_pages`
- id
- organization_id
- trip_id nullable
- slug
- title
- headline
- subheadline
- body_json
- primary_cta_text
- secondary_cta_text nullable
- is_published
- created_at
- updated_at

### `form_submissions`
- id
- organization_id
- landing_page_id nullable
- trip_id nullable
- contact_id nullable
- form_type (`inquiry`, `waitlist`, `booking_interest`, `general_contact`)
- payload_json
- created_at

### `integrations`
- id
- organization_id
- provider (`stripe`, `instagram`, `whatsapp`, `resend`, `posthog`, `mailchimp`, `google_calendar`)
- status (`connected`, `error`, `disconnected`, `pending`)
- config_json
- created_at
- updated_at

### `tasks`
- id
- organization_id
- lead_id nullable
- booking_id nullable
- assigned_user_id nullable
- title
- description nullable
- due_at nullable
- status (`open`, `done`, `cancelled`)
- created_at
- updated_at

---

## 9. Main Product Flows

## Flow 1: Social Media to Lead Capture

1. creator posts content on Instagram / TikTok / YouTube
2. content links to trip landing page
3. visitor arrives with UTM params
4. visitor submits inquiry form
5. app creates or updates contact
6. app creates a lead
7. app assigns pipeline status = `new`
8. app sends confirmation email
9. app shows thank-you page
10. creator sees lead in CRM dashboard

### Important
Capture all source metadata:
- utm_source
- utm_medium
- utm_campaign
- first referrer
- landing page slug
- trip slug

This is critical for later attribution.

---

## Flow 2: Lead to Booking

1. creator reviews new lead
2. creator adds note or sends response
3. creator marks lead as qualified
4. creator sends booking link or deposit link
5. customer pays deposit through Stripe
6. webhook confirms payment
7. booking record is created or updated
8. lead status becomes `booked` or `deposit_pending` depending on logic
9. customer gets booking confirmation
10. creator sees payment status in dashboard

---

## Flow 3: Trip Management

1. creator creates trip
2. uploads images
3. writes itinerary, pricing, FAQs
4. publishes trip page
5. shares link in bio and content
6. leads/bookings flow into the trip dashboard
7. creator tracks capacity and revenue

---

## 10. MVP Feature List

### Required for v1
- auth
- organization creation
- trip CRUD
- public trip pages
- inquiry form
- contacts table
- lead pipeline
- booking records
- Stripe deposit checkout
- Stripe webhook handling
- email confirmations
- dashboard metrics
- basic settings
- UTM tracking

### Nice to Have for v1.1
- Kanban pipeline board
- follow-up reminders
- task management
- simple communication log
- custom landing page sections
- waitlist flow
- coupon codes

### Later Features
- WhatsApp messaging integration
- social DM automation
- email sequences
- calendar sync
- contract / waiver storage
- traveler portal
- recurring retreats
- affiliate tracking
- creator storefront
- marketplace syndication
- multi-guide teams
- mobile app

---

## 11. Integrations Strategy

<!--
Do not implement every integration in week one.
Start with the fewest external dependencies possible.
The most important integrations for the MVP are Stripe + email + analytics.
-->

### Phase 1 Integrations
1. Stripe
2. Email provider
3. Analytics provider

### Phase 2 Integrations
1. WhatsApp Business API
2. Google Calendar
3. Mailchimp / ConvertKit
4. Zapier / webhooks

### Phase 3 Integrations
1. Instagram lead capture helpers
2. TikTok attribution helpers
3. social DM keyword automations
4. embedded checkout / chat widgets

---

## 12. WhatsApp Integration Notes

<!--
WhatsApp can be tricky.
Do not promise full inbox sync in the MVP unless you know the API limitations and approval process.
The first version can support:
- click-to-WhatsApp buttons
- storing WhatsApp number
- logging outbound message templates
- optional provider-based send support
-->

### MVP-safe approach
- add WhatsApp CTA buttons on trip pages
- prefill a message like:
  "Hi, I'm interested in the Patagonia Trek in October."
- store WhatsApp number on contact records
- optionally log when the CTA is clicked

### Later advanced approach
- use Twilio or Meta WhatsApp Business API
- send template follow-up messages
- log delivery status
- sync inbound messages if supported

---

## 13. Finance / Payments Notes

### MVP payment requirements
- support deposit payments
- support full payments
- show payment history
- mark booking status from Stripe webhook result

### Payment edge cases
- deposit paid but webhook delayed
- user closes browser after payment
- duplicate webhook events
- refunds
- currency mismatch
- overbooking after payment

### Rules
- Stripe webhooks must be idempotent
- never trust client-only payment success
- always confirm payment server-side
- always verify trip capacity before confirming final booking

---

## 14. Social Media Funnel Notes

This app should support direct creator funnels.

### Recommended funnel structure
**Top of funnel**
- Instagram Reels
- TikTok
- YouTube shorts / long-form
- email newsletter
- WhatsApp community
- stories with direct CTA

**Middle of funnel**
- landing page
- inquiry form
- waitlist
- trip interest form
- social proof
- FAQs
- itinerary highlights

**Bottom of funnel**
- booking CTA
- deposit checkout
- urgency
- limited capacity display
- confirmation email and follow-up

### UTM examples
- `utm_source=instagram`
- `utm_medium=bio`
- `utm_campaign=patagonia_october`
- `utm_content=reel_03`

---

## 15. UX Requirements

The app should feel:
- modern
- clear
- creator-friendly
- not corporate
- visually aspirational but operationally simple

### Design references
The design should take inspiration from:
- modern SaaS dashboards
- travel booking visuals
- creator tools
- Notion-level clarity
- Stripe-level simplicity

### Dashboard principles
- fast loading
- no clutter
- strong empty states
- clear CTAs
- table + board views for leads
- great mobile experience for creators on the go

---

## 16. Security + Compliance

### Security
- use row-level access control if on Supabase
- every query must be scoped to organization_id
- never expose secret keys in frontend
- validate all form inputs server-side
- verify Stripe webhooks using signatures

### Privacy
- users store personal contact info
- create a privacy policy page
- store only needed data
- allow deletion / anonymization later

### Compliance notes
- if messaging internationally, be careful with consent
- if handling traveler data, do not over-collect
- if scaling later, review tax, invoicing, and regional compliance

---

## 17. Suggested File / Folder Structure

```txt
/app
  /(marketing)
    /page.tsx
    /pricing/page.tsx
  /(public)
    /t/[tripSlug]/page.tsx
    /book/[tripSlug]/page.tsx
    /thank-you/page.tsx
  /(dashboard)
    /dashboard/page.tsx
    /leads/page.tsx
    /leads/[leadId]/page.tsx
    /trips/page.tsx
    /trips/new/page.tsx
    /trips/[tripId]/page.tsx
    /bookings/page.tsx
    /contacts/page.tsx
    /analytics/page.tsx
    /settings/page.tsx
    /integrations/page.tsx
  /api
    /stripe/webhook/route.ts
    /inquiry/route.ts
    /booking/route.ts

/components
  /ui
  /dashboard
  /forms
  /trips
  /leads
  /bookings
  /analytics

/lib
  /auth
  /db
  /stripe
  /email
  /analytics
  /validators
  /utils

/prisma
  schema.prisma

/types
  index.ts
```

---

## 18. API / Backend Endpoints

### Public
- `POST /api/inquiry`
- `POST /api/booking`
- `POST /api/stripe/webhook`

### Internal / protected
- `GET /api/leads`
- `PATCH /api/leads/:id`
- `POST /api/trips`
- `PATCH /api/trips/:id`
- `GET /api/bookings`
- `GET /api/analytics/overview`

---

## 19. Manual Build Plan

<!--
This section is for you when AI code fails and you need to reason through implementation manually.
Read this sequentially.
-->

### Step 1: Initialize app
- create Next.js app with TypeScript
- install Tailwind
- install shadcn/ui
- set up ESLint and Prettier
- connect repo to Git

### Step 2: Set up database
- create Postgres database
- install Prisma
- define schema
- run migration
- seed test data

### Step 3: Set up auth
- choose Supabase Auth or Clerk
- create login + signup + session handling
- create protected dashboard routes
- create organization onboarding flow

### Step 4: Build trips CRUD
- create trips table
- create trip create/edit forms
- create trip list view
- create public trip landing page

### Step 5: Build inquiry form
- public form on trip page
- server-side validation with Zod
- create contact
- create lead
- store UTM params
- show success page

### Step 6: Build CRM views
- leads table
- filters
- lead detail page
- status update actions
- note logging

### Step 7: Build bookings
- create booking records
- connect leads to bookings
- track booking status

### Step 8: Add Stripe
- create checkout session
- support deposit or full payment
- store Stripe IDs
- handle webhook updates
- test webhook locally

### Step 9: Add emails
- send inquiry confirmation
- send booking confirmation
- optionally send creator notification

### Step 10: Add analytics
- dashboard summary cards
- leads by source
- bookings by trip
- revenue totals

### Step 11: Polish
- permissions
- error states
- empty states
- responsive UI
- audit logs

---

## 20. Build Order for Cursor

When using Cursor, tell it to do the project in this order:

1. scaffold app and dependencies
2. define Prisma schema
3. implement auth and protected dashboard shell
4. implement trips CRUD
5. implement public trip page
6. implement inquiry capture
7. implement CRM lead views
8. implement bookings
9. integrate Stripe checkout + webhook
10. integrate email notifications
11. implement analytics dashboard
12. refactor for reliability and tests

### Good prompt to give Cursor
"Read `PROJECT_SPEC.md`. Implement the app incrementally. Start with database schema, auth, dashboard shell, and trips CRUD. Do not skip types, validation, or error handling. Leave detailed comments in critical files."

---

## 21. Debugging Guide

## A. If auth is broken
Check:
- environment variables are loaded
- callback URLs are correct
- middleware protects dashboard routes correctly
- cookies / sessions work in production
- organization onboarding runs after signup

### Common auth bugs
- login succeeds but session not persisted
- middleware loop redirects forever
- user exists but organization record not created

### Fix strategy
- log session object server-side
- verify redirect URIs
- verify cookie domain and secure settings
- add onboarding guard

---

## B. If the inquiry form is broken
Check:
- form validation schema
- server action or API route parsing
- contact create logic
- duplicate contact handling
- trip ID is valid
- UTM params are being passed correctly

### Common inquiry bugs
- form submits but no lead created
- contact duplicates every time
- trip not found
- invalid email crashes backend

### Fix strategy
- validate with Zod
- upsert contact by email or phone
- wrap DB writes in transaction where appropriate
- log raw request payload during debugging

---

## C. If Stripe is broken
Check:
- publishable vs secret key usage
- webhook secret
- local webhook forwarding
- success/cancel URLs
- payment intent metadata
- checkout session metadata
- idempotency handling

### Common Stripe bugs
- payment succeeds but booking not updated
- webhook fires twice
- status stays pending
- deposit amount mismatch
- booking created twice

### Fix strategy
- put booking/lead identifiers in Stripe metadata
- verify webhook signature
- store processed event IDs
- make webhook handler idempotent
- do not finalize booking from client redirect only

---

## D. If CRM pipeline updates are broken
Check:
- lead ID in route params
- organization scoping
- optimistic UI mismatch
- enum values match DB
- PATCH handler returns updated object

### Common bugs
- status changes visually but not in DB
- changes save for wrong org
- board view and list view disagree

### Fix strategy
- fetch fresh data after mutation
- always scope query by organization_id
- centralize allowed lead statuses in one shared enum/type

---

## E. If emails are not sending
Check:
- provider API key
- sender domain verified
- template rendering
- transactional send errors
- spam or sandbox restrictions

### Common bugs
- creator gets email but traveler does not
- emails fail silently
- HTML template renders broken variables

### Fix strategy
- log provider response IDs
- test with plain text first
- verify sender identity
- inspect provider dashboard for rejects

---

## F. If production deployment is broken
Check:
- environment variables set in host platform
- DB connection string
- webhook endpoint reachable publicly
- image host domains configured
- build output settings
- server runtime compatibility

### Common deployment bugs
- works locally, fails in production
- Stripe webhooks fail because wrong URL
- auth callback mismatch
- server-only env var missing

### Fix strategy
- compare local and prod env files carefully
- test every external integration in deployed environment
- add health checks and server logs

---

## 22. Environment Variables

```env
DATABASE_URL=
DIRECT_URL=

NEXT_PUBLIC_APP_URL=
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

STRIPE_SECRET_KEY=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_WEBHOOK_SECRET=

RESEND_API_KEY=
EMAIL_FROM=

POSTHOG_KEY=
NEXT_PUBLIC_POSTHOG_KEY=
NEXT_PUBLIC_POSTHOG_HOST=

TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_WHATSAPP_NUMBER=
```

---

## 23. Validation Rules

### Inquiry form
- first name required
- last name optional in MVP
- email required or phone required
- trip ID required
- consent checkbox optional now, recommended later
- message optional

### Trip form
- title required
- start date required
- end date required
- price must be >= 0
- deposit must be >= 0 and <= total price
- capacity must be > 0
- slug unique per organization

---

## 24. Analytics Requirements

The dashboard should answer:
- how many leads arrived this week?
- which channel brings the most leads?
- which trip converts best?
- how many deposits were paid?
- how much revenue has been collected?
- how many leads are stuck without follow-up?

### Suggested dashboard widgets
- total leads
- leads by source
- bookings by trip
- revenue by month
- pipeline counts
- follow-up overdue count

---

## 25. Product Constraints

### Things to avoid in MVP
- building a full OTA
- airline / hotel inventory
- dynamic pricing engine
- super advanced automation builder
- deeply embedded social media inbox sync
- enterprise permissions complexity

### Keep the MVP focused on:
- direct audience ownership
- lead capture
- CRM clarity
- simple booking flow
- payment confirmation
- operational simplicity

---

## 26. Future Expansion Paths

### Path A: Mountain Guides
Add:
- waivers
- gear checklists
- fitness requirements
- permit tracking
- route-specific info
- weather and safety notes

### Path B: Retreat Hosts
Add:
- room selection
- payment plans
- wellness forms
- group broadcast messages
- itinerary builder

### Path C: Travel Influencers
Add:
- creator storefront
- waitlists
- limited edition drops
- affiliate links
- ambassador referrals
- DM keyword capture

---

## 27. Recommended First Release Strategy

Target a narrow beachhead.

### Best niche to start with
Pick one:
- mountain guides
- retreat hosts
- surf / adventure coaches
- travel influencers running paid group trips

### Recommendation
Start with:
**travel influencers and solo guides selling 1-to-many group trips**

Why:
- easiest narrative
- strongest need for audience ownership
- highest pain from messy DMs
- less operational complexity than full agency software

---

## 28. Non-Functional Requirements

- clean TypeScript types
- reusable UI components
- mobile-responsive
- decent accessibility
- idempotent payment handling
- server-side validation
- logs for critical workflows
- audit trail for status changes later

---

## 29. Suggested Testing Strategy

### Unit tests
- validators
- utility functions
- booking state logic
- payment status transitions

### Integration tests
- inquiry submission creates contact + lead
- Stripe webhook updates booking
- auth-protected route access
- trip publishing flow

### Manual QA checklist
- create trip
- publish trip
- submit inquiry
- view lead in dashboard
- create payment session
- pay deposit in Stripe test mode
- confirm booking status updates
- receive confirmation email

---

## 30. Acceptance Criteria for MVP

The product is MVP-ready when:

- a creator can sign up
- a creator can create and publish a trip
- a public user can submit an inquiry
- that inquiry creates a contact + lead
- the creator can update the lead in CRM
- the traveler can pay a deposit
- the booking updates automatically after payment
- confirmation emails are sent
- the creator can see basic analytics

---

## 31. Final Build Instruction for Cursor

Use this exact instruction:

> Build a production-minded MVP for a creator-first travel CRM and booking funnel using Next.js, TypeScript, Tailwind, shadcn/ui, Prisma, PostgreSQL, Stripe, and a transactional email provider. Follow this spec exactly. Start with the data model, auth, protected dashboard shell, trips CRUD, public trip pages, inquiry capture, CRM lead management, bookings, Stripe deposit flow, and analytics. Keep the architecture clean and simple. Add detailed comments in critical logic, especially auth, payments, webhooks, and lead creation.

---

## 32. My recommendation on implementation approach

Build this in 3 passes:

### Pass 1: working skeleton
Get the app running end-to-end with minimal styling.

### Pass 2: operational correctness
Fix auth, Stripe, lead states, and edge cases.

### Pass 3: polish + integrations
Improve UX, add email templates, analytics, WhatsApp buttons, and landing page polish.

---

## 33. Notes for manual human review

If Cursor generates code that looks impressive but fragile, inspect these first:
- DB schema relations
- auth guards
- form validation
- webhook idempotency
- org scoping
- status transition logic
- environment variable usage
- server/client boundary mistakes

If something feels flaky, simplify it.
This product wins by being reliable, not clever.

---

## 34. One-line mission

**Help travel creators and guides own their audience, convert social attention into bookings, and run their business without drowning in DMs, spreadsheets, and disconnected tools.**

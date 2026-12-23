# Pathak Dental Hospital — Full-Stack Web Platform

Production-ready multispeciality dental hospital website, appointment scheduling backend, and role-based administration dashboard built with **Next.js (App Router), React, TypeScript, Tailwind CSS**, and **PostgreSQL**.

## Localhost Quick Start

1. Configure environment variables in `.env.local` (copy from `.env.example`):
   - Leave `DATABASE_URL` empty to run an embedded persistent **PostgreSQL** instance locally via `@electric-sql/pglite` at `./data/pgdata`.
   - Or set `DATABASE_URL=postgresql://...` to connect to external PostgreSQL / Supabase Postgres.
2. Run database migrations and demo seed:
   ```bash
   npm run db:migrate
   npm run db:seed
   ```
3. Start on `http://localhost:3000`:
   ```bash
   npm run dev
   ```
4. Run production build or automated tests:
   ```bash
   npm test
   npm run build
   npm start
   ```

## Demo Admin Login Accounts (Development Only)

All seeded accounts share the password configured in `SEED_ADMIN_PASSWORD` inside `.env.local` (default local dev value in `.env.example` — change immediately before any non-local deployment):

| Role | Email | Scope |
| :--- | :--- | :--- |
| Super Admin | `superadmin@pathakdental.demo` | Full access, users, settings, backups |
| Hospital Admin | `hospitaladmin@pathakdental.demo` | Operations & CMS across all branches |
| Branch Manager | `branchmanager@pathakdental.demo` | Scoped to Central Flagship branch |
| Receptionist | `receptionist@pathakdental.demo` | Appointments & Enquiries for Central branch |
| Content Manager | `content@pathakdental.demo` | Treatments, Blog, Testimonials, FAQs (no patient PHI) |

## Integrations Activation

* **Email Notifications:** Set `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`, and `HOSPITAL_NOTIFY_EMAIL` in `.env.local`. When unset, notifications log safely to `notification_logs` via the outbox interface.
* **WhatsApp:** `NEXT_PUBLIC_WHATSAPP_NUMBER` powers Click-to-WhatsApp across public pages and mobile quick actions. Set `WHATSAPP_API_TOKEN` & `WHATSAPP_PHONE_NUMBER_ID` for Cloud API alerts.
* **Google Maps:** Branch Google Maps links work out of the box; set `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` for embedded interactive maps.

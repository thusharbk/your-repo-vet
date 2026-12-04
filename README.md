# VetBridge — Veteran Career Platform

VetBridge is a web platform that helps military veterans move into civilian careers. It connects three groups in one place: **veterans** looking for work, **employers** who want to hire them, and **recruiters** who place veterans with client companies. The product copy is aimed at Indian Army veterans.

> **Status: early stage.** The interface for all three roles is in place and Supabase authentication works. Dashboards and listings currently show sample data and are being connected to the database. See the [Roadmap](#roadmap).

---

## Features

### For veterans
- Dashboard with profile completion, applications, and recommended jobs
- Job search with filters for location, job type, experience level, minimum salary and veteran preference
- Skill assessment with a results page that gives category scores and strengths
- Mentor directory and an explanation of how mentorship works
- Career resources, in tabs for guides, online courses, templates, events and tools
- Profile editor covering service details (branch, rank, years of service, clearance), skills, certifications, languages and salary expectations

### For employers
- Employer landing page and dashboard
- Post-a-job form covering basics, description, skills, military background preferences, benefits and application settings
- Veteran search

### For recruiters
- Dashboard showing monthly performance, active client companies and quick actions
- Veteran search

---

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | [Next.js 15](https://nextjs.org) (App Router) and React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS 3, [shadcn/ui](https://ui.shadcn.com) and Radix UI primitives |
| Icons and charts | lucide-react, Recharts |
| Forms and validation | react-hook-form, Zod |
| Backend and auth | [Supabase](https://supabase.com) (Postgres and Auth) via `@supabase/ssr` |
| Package manager | pnpm |
| Hosting | Vercel |

---

## Getting started

### Prerequisites
- Node.js 18.18 or later (required by Next.js 15)
- [pnpm](https://pnpm.io) (`npm install -g pnpm`)
- A [Supabase](https://supabase.com) project

### 1. Install dependencies

```bash
pnpm install
```

### 2. Configure environment variables

Create a `.env.local` file in the project root:

```bash
NEXT_PUBLIC_SUPABASE_URL=https://<your-project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<your-supabase-anon-key>
```

Both values are in the Supabase dashboard under **Project Settings → API**. `.env*` files are git-ignored, so don't commit them.

### 3. Set up the database

This repository does **not** include SQL migrations, so you need to create the schema in your Supabase project yourself. The code expects these tables:

| Table | Purpose |
| --- | --- |
| `users` | One row per auth user. Holds `role` (`veteran`, `employer` or `recruiter`), name, phone, avatar and status flags. `id` matches the Supabase auth user id. |
| `veteran_profiles` | Service history, skills, certifications, location and preferences, salary range, resume and links. |
| `employer_profiles` | Company name, logo, headquarters, `is_veteran_friendly`, benefits. |
| `recruiter_profiles` | Agency name, specialization, placement count, earnings, targets, commission rate. |
| `jobs` | Job postings, linked to an employer through `employer_id`. |
| `applications` | A veteran's application to a job, including cover letter, resume URL, `match_score` and `status`. |

The code also calls a Postgres function, `increment_applications_count(job_id)`, which is used when a veteran applies for a job.

Column definitions for `users`, `veteran_profiles`, `jobs` and `applications` are in [`lib/supabase/types.ts`](lib/supabase/types.ts). Use that file as the reference for your tables. The employer and recruiter tables aren't typed there yet, so infer their columns from [`app/api/auth/register/route.ts`](app/api/auth/register/route.ts) and [`app/api/profile/route.ts`](app/api/profile/route.ts). Enable Row Level Security on every table and write policies that match your access rules.

For local development, you can turn off email confirmation under **Authentication → Providers → Email** in Supabase, so new accounts can sign in immediately.

### 4. Run the app

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

### Other scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | Start the development server |
| `pnpm build` | Create a production build |
| `pnpm start` | Serve the production build |
| `pnpm lint` | Run Next.js linting |

---

## Project structure

```
app/
├── page.tsx                  # Landing page ("Choose your path")
├── login/  register/         # Shared sign-in and sign-up
├── profile/                  # Profile editor
├── opportunities/            # Job search (veterans)
├── mentors/                  # Mentor directory
├── skill-assessment/         # Assessment and results
├── resources/                # Career guides, courses, templates, events, tools
├── veteran/                  # Veteran login and dashboard
├── employer/  employers/     # Employer login, dashboard, post-job, search-veterans
├── recruiter/ recruiters/    # Recruiter login, dashboard, search-veterans
└── api/
    ├── auth/login            # POST  - sign in
    ├── auth/register         # POST  - sign up and create role profile
    ├── profile               # GET, PUT - current user's profile
    ├── jobs                  # GET (filterable), POST (employers only)
    └── applications          # GET, POST (veterans only)

components/
├── ui/                       # shadcn/ui components
└── auth/AuthProvider.tsx     # React auth context

lib/
├── supabase/                 # Browser and server clients, database types
├── auth.ts                   # getUser, requireAuth, requireRole helpers
├── hooks/useAuth.ts          # Client-side auth hook
└── utils.ts

middleware.ts                 # Route protection and role-based redirects
```

---

## How authentication and roles work

1. **Sign-up** creates a Supabase Auth user, then a row in `users` with the chosen role, and a matching role profile row (`veteran_profiles`, `employer_profiles` or `recruiter_profiles`).
2. **Sign-in** uses Supabase email and password auth. If the `users` row is missing, one is created. After sign-in the user is sent to the dashboard for their role:
   - `veteran` → `/veteran/dashboard`
   - `employer` → `/employer/dashboard`
   - `recruiter` → `/recruiter/dashboard`
3. **Middleware** (`middleware.ts`) redirects signed-out visitors away from `/profile`, `/veteran/dashboard`, `/employer/dashboard` and `/recruiter/dashboard`. It also sends already-signed-in users from `/login` and `/register` to their dashboard.
4. **API routes** check the signed-in user and their role. Only employers can create jobs, and only veterans can apply.

---

## API reference

All routes return JSON, and errors use the shape `{ "error": "message" }`.

| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | None | Body: `email`, `password`, `role`, `firstName`, `lastName`, `phone?`, `location?`. |
| `POST` | `/api/auth/login` | None | Body: `email`, `password`. Returns the user's id, email, role and name. |
| `GET` | `/api/profile` | Signed in | Returns the user with their role-specific profile. |
| `PUT` | `/api/profile` | Signed in | Body: `{ basicInfo?, roleSpecificData? }`. |
| `GET` | `/api/jobs` | None | Active jobs. Query params: `location`, `job_type`, `experience_level`, `salary_min`, `veteran_preference`. |
| `POST` | `/api/jobs` | Employer | Creates a job owned by the signed-in employer. |
| `GET` | `/api/applications` | Signed in | Applications for the signed-in veteran. Optional `status` filter. |
| `POST` | `/api/applications` | Veteran | Body: `jobId`, `coverLetter?`, `resumeUrl?`. Rejects duplicate applications. |

---

## Roadmap

- Connect the dashboards, job listings, mentor list and veteran search to live Supabase data through the API routes.
- Replace the placeholder application match score, currently a random value between 70 and 100, with a real matching calculation.
- Merge the duplicate `employer/` and `employers/` routes, and the `recruiter/` and `recruiters/` routes, and extend route protection to cover them.
- Add the missing pages that are linked from the site, such as About, Contact, employer registration and recruiter clients.
- Add database migrations and automated tests.
- Pin the Supabase packages to specific versions, and turn TypeScript and lint checks back on for builds (`next.config.mjs`).

---

## Deployment

The app deploys to Vercel:

1. Import the repository in Vercel.
2. Add `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` under **Settings → Environment Variables**.
3. Deploy. Vercel builds the latest commit automatically.
